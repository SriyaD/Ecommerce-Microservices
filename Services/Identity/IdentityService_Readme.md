# Identity Service

## 1. The one-line pitch

> "The Identity Service is the microservice that owns **authentication** in my e-commerce app: user registration, login and issuing **JWT tokens**. It's an **ASP.NET Core 9 Web API** built on **ASP.NET Core Identity** with **Entity Framework Core** over **SQL Server**. Other services and the Ocelot gateway trust the tokens it signs, so it's the single source of truth for 'who is this user?'."


---

## 2. Where it sits in the overall system

```
Angular Client
     │  POST /identity/api/auth/login  { email, password }
     ▼
Ocelot API Gateway        (port 8010)
     │  routes /identity/api/auth/... → Identity
     ▼
Identity API (.NET 9)     /api/auth/register, /api/auth/login   (port 8005)
     │
     ▼
SQL Server (identitydb container, port 1434 → 1433)
   └── AspNetUsers, AspNetRoles, AspNetUserClaims, … (standard Identity tables)

     ▲  the JWT it returns is then sent on every protected call:
     │
Client ──Authorization: Bearer <token>──► Gateway ──► Basket /Checkout, …
```

- **The client never calls Identity directly.** It calls the gateway, and `ocelot.json` maps the upstream `/identity/api/auth/{everything}` to the downstream `/api/auth/{everything}` on port **8005**.
- Each microservice has **its own database** (database-per-service): Identity uses its own SQL Server instance (`identitydb`), separate from Ordering's `orderdb`.
- **The token is the whole point.** Identity signs a JWT, and both the **gateway** and any service that enables JWT auth validate it using the **same key, issuer and audience** (shared through `appsettings.json` / environment variables). No service has to call Identity to check a token — the signature proves it's genuine.

**Why a separate Identity service?**
> "Authentication is a cross-cutting concern every service needs but none should own. Isolating it means one place to manage users, one signing key, and stateless verification everywhere else: a service just checks the signature, it never phones home to Identity."

---

## 3. The folder structure (the layers)

| Folder | What it is | Plain-English role |
|---|---|---|
| `Models/` | `ApplicationUser` | The user entity, extending the built-in `IdentityUser` |
| `Data/` | `AppIdentityDbContext` | The **EF Core context** that maps Identity tables to SQL Server |
| `DTOs/` | `RegisterDto`, `LoginDto` | The shape of data **coming into** the register/login endpoints |
| `Controllers/` | `AuthController` | The **front door**: register, login, and JWT generation |
| `Migrations/` | EF Core migration files | The **versioned database schema** (the `AspNet*` tables) |
| `Program.cs` | Startup | Wires up Identity, EF Core, JWT authentication, Serilog |

---

## 4. Life of a request (the two flows that matter)

### Register — `POST /api/auth/register`
```
1. AuthController.Register(RegisterDto)
       │  builds an ApplicationUser from the DTO (UserName = Email)
       ▼
2. _userManager.CreateAsync(user, dto.Password)
       │  ASP.NET Core Identity hashes the password and validates it
       ▼
3. EF Core INSERTs into AspNetUsers
       ▼
4. Succeeded? → 200 "Registration Successful"   |   else → 400 with the error list
```

### Login — `POST /api/auth/login`
```
1. AuthController.Login(LoginDto)
       │
       ▼
2. _userManager.FindByEmailAsync(dto.Email)
       │  then CheckPasswordAsync(user, dto.Password)
       ▼
3. Wrong email OR wrong password → 401 Unauthorized   (same response for both)
       ▼
4. GenerateToken(user): build claims → sign with HMAC-SHA256 → write JWT
       ▼
5. 200 OK  { "token": "eyJhbGciOi..." }
```

How to say it:
> "`UserManager<ApplicationUser>` is the Identity API that does the heavy lifting — hashing passwords, enforcing the password policy, reading and writing users. My controller is thin: it takes a DTO, calls `UserManager`, and on login hand-builds a JWT with the user's claims and signs it with a symmetric key."

---

## 5. The design pieces, one at a time

### a) ASP.NET Core Identity
`Program.cs` registers the whole Identity system:
```csharp
builder.Services.AddIdentity<ApplicationUser, IdentityRole>()
    .AddEntityFrameworkStores<AppIdentityDbContext>()
    .AddDefaultTokenProviders();
```
- `AddIdentity` brings in `UserManager`, `SignInManager`, `RoleManager`, password hashing and validation.
- `AddEntityFrameworkStores` tells Identity to persist everything through `AppIdentityDbContext` (and therefore SQL Server).
- `AddDefaultTokenProviders` enables tokens for things like password reset and email confirmation (not used yet, but wired up).

> "I didn't write password hashing or a users table by hand. Identity gives me a battle-tested implementation: salted PBKDF2 hashing, a configurable password policy, and the `AspNet*` schema."

### b) `ApplicationUser` — extending the built-in user
```csharp
public class ApplicationUser : IdentityUser
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```
> "`IdentityUser` already has Id, UserName, Email, PasswordHash and more. I only added the two fields my app needs. That's the recommended way to extend Identity rather than rolling your own user table."

### c) `AppIdentityDbContext`
```csharp
public class AppIdentityDbContext : IdentityDbContext<ApplicationUser>
{
    public AppIdentityDbContext(DbContextOptions<AppIdentityDbContext> options) : base(options) { }
}
```
- Inheriting `IdentityDbContext<ApplicationUser>` means EF Core already knows about every Identity table — users, roles, claims, logins, tokens.
- The schema is created by the **migration** in `Migrations/`, applied with `dotnet ef database update` (or via the Package Manager Console).

### d) JWT generation (the token itself)
```csharp
var claims = new[]
{
    new Claim(JwtRegisteredClaimNames.Sub, user.Email),
    new Claim(ClaimTypes.Name, user.UserName),
    new Claim("uid", user.Id)
};
var key   = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]));
var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

var token = new JwtSecurityToken(
    issuer:   _config["Jwt:Issuer"],
    audience: _config["Jwt:Audience"],
    claims:   claims,
    expires:  DateTime.UtcNow.AddMinutes(Convert.ToDouble(_config["Jwt:DurationInMinutes"])),
    signingCredentials: creds);
```
- **Claims** are the facts baked into the token: the subject (email), the name, and a custom `uid` (the user's Id).
- **HMAC-SHA256** is a *symmetric* signature: the same secret key both signs and verifies. That's why the gateway and services must share `Jwt:Key`.
- **Expiry** is read from config (`DurationInMinutes = 60`), so a stolen token stops working after an hour.

> "The token is self-contained: it carries the user's identity and is signed. Anyone with the shared key can verify it hasn't been tampered with, without a database lookup. That's what makes auth stateless across all my microservices."

### e) Dependency Injection
The controller gets `UserManager<ApplicationUser>`, `IConfiguration` (to read the JWT settings) and `ILogger<AuthController>` — all injected by the container configured in `Program.cs`.

---

## 6. How the token is trusted elsewhere (the other half of the story)

Identity **issues** tokens; the **gateway** and services **validate** them. Both sides share the same settings.

**Identity** (`Program.cs`) and the **Ocelot gateway** (`ApiGateway/Program.cs`) both configure:
```csharp
TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = true,  ValidIssuer   = jwt["Issuer"],    // "ecommerce.identity"
    ValidateAudience = true, ValidAudience = jwt["Audience"],  // "ecommerce.clients"
    ValidateLifetime = true,
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt["Key"]))
};
```
In `ocelot.json`, a protected route opts in with:
```json
"AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
```
Today only **`POST /Basket/Checkout`** is marked that way — so checkout requires a valid login, while browsing the catalog does not.

> "The signing key, issuer and audience are the contract. Identity sets them when it signs; the gateway checks them when a request arrives with `Authorization: Bearer <token>`. If any check fails — wrong signature, wrong issuer, expired — the gateway returns 401 before the request ever reaches a downstream service."

---

## 7. The API endpoints

Base route: `api/auth` (reached through the gateway as `/identity/api/auth/...`).

| Method | Route | Body | What it does | Returns |
|---|---|---|---|---|
| POST | `register` | `RegisterDto` (FirstName, LastName, Email, Password) | Creates a new user | `200 "Registration Successful"` or `400` with Identity errors |
| POST | `login` | `LoginDto` (Email, Password) | Verifies credentials, issues a JWT | `200 { token }` or `401` |

---

## 8. Configuration, logging and Docker

- **Config:** `appsettings.json` holds the SQL Server connection string (`Server=localhost,1434;Database=IdentityDb;...`) and the `Jwt` section (Key, Issuer, Audience, DurationInMinutes). In Docker, `docker-compose.override.yml` overrides these with environment variables such as `ConnectionStrings__IdentityConnection=Server=identitydb,1433;...` and `Jwt__Key=...`. The `__` maps to the `:` nesting in JSON, and `identitydb` is the container name resolved by Docker's network.
- **Ports:** locally SQL Server is exposed on **1434** (so it doesn't clash with Ordering's `orderdb` on 1433); inside the container it's the usual 1433. The API runs on **8005**.
- **Logging:** **Serilog** via the shared `Common.Logging` project, shipping to **Elasticsearch** (`ElasticConfiguration:Uri`). A **`CorrelationIdMiddleware`** tags each request with an ID so a single user action can be traced across services in Kibana.
- **Swagger** is enabled in Development for interactive testing.
- **Dockerfile:** a **multi-stage build** — the SDK image builds and publishes, the final image carries only the ASP.NET runtime plus the compiled DLLs, runs as a non-root user, and exposes port 8080.
- **Database volume:** `identitydb-data` is a named volume, so registered users survive container restarts.

---

## 9. "What would you improve?" (interviewers almost always ask)

1. **Secrets are committed in `appsettings.json`.** The `Jwt:Key`, the SQL `sa` password and the connection string are all in source control. *Fix:* use user-secrets in dev and a secret store (Key Vault / env vars) in prod, and rotate the key.
2. **No refresh tokens.** The access token lasts 60 minutes and there's no way to renew without logging in again, nor any way to revoke it early. *Fix:* add refresh tokens with server-side storage/rotation.
3. **No roles are ever assigned.** `IdentityRole` is registered and the gateway could do role-based auth, but registration never puts a user in a role, so `[Authorize(Roles="Admin")]` would match nobody. Admin-only catalog writes can't be enforced yet.
4. **`_config["Jwt:Key"]` can be null.** With nullable reference types on, reading the key and feeding it to `Encoding.UTF8.GetBytes` assumes it's present; a missing config value throws at runtime. *Fix:* validate JWT settings at startup (options pattern + `ValidateOnStart`).
5. **Migrations aren't applied automatically.** Unlike Catalog's startup seeder, there's no `db.Database.Migrate()` on boot, so a fresh container has no schema until someone runs the EF migration. *Fix:* apply migrations at startup (guarded for concurrency) or in a deploy step.
6. **No input validation.** `RegisterDto`/`LoginDto` have no `[Required]` or `[EmailAddress]` attributes, so a null/garbage email reaches `UserManager`. *Fix:* add data-annotation or FluentValidation checks.
7. **Register leaks the raw Identity error list.** `return BadRequest(result.Errors)` exposes internal error codes. *Fix:* map to a clean, user-friendly error shape.
8. **`UserName = Email`.** Username and email are the same value, which is fine but means the `ClaimTypes.Name` and `Sub` claims are effectively identical. Worth a conscious decision rather than a side effect.
9. **`RequireHttpsMetadata = false`.** Convenient for local Docker, but it must be `true` (with real TLS) in production.
10. **No email confirmation or lockout tuning.** `AddDefaultTokenProviders` is wired up but email confirmation isn't used, and the default lockout policy isn't configured. *Fix:* require confirmed emails and tune lockout for brute-force protection.
11. **No logout / token blacklist.** Because JWTs are stateless, "logout" is client-side only; a leaked token stays valid until it expires. Pair with short-lived access tokens + refresh tokens (see #2).

---

## 10. A 60-second version to memorize

> "Identity is an ASP.NET Core 9 microservice that handles authentication. It's built on ASP.NET Core Identity over EF Core and SQL Server, so password hashing, the users table and the password policy come for free — I just extended `IdentityUser` with FirstName and LastName. It exposes register and login: register uses `UserManager.CreateAsync`, and login verifies the password then hand-builds a JWT, signing it with a symmetric HMAC-SHA256 key and embedding the user's email, name and id as claims, with a 60-minute expiry. The token is the contract: the Ocelot gateway and any service share the same key, issuer and audience, so they verify the signature locally without ever calling Identity back — auth is stateless everywhere. Right now only the Basket checkout route is protected. It runs in Docker with its own SQL Server, logs through Serilog to Elasticsearch with correlation IDs, and has Swagger in dev. If I kept working on it, I'd move secrets out of config, add refresh tokens and revocation, actually assign roles, validate JWT settings and DTOs at startup, and auto-apply migrations on boot."

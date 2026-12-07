# E-Commerce Microservices - Guide

A speaking guide for explaining this project in an interview. It's organized the way a conversation usually goes: a short pitch first, then architecture, then the flows, then patterns, then the questions you'll likely be asked.

> **Deeper per-service notes:** each service has its own interview-style README under `Services/<Name>/…_Readme.md` (Catalog, Basket, Discount, Ordering, Payment, Identity). Use this guide for the whole-system story; use those for drill-downs.

---

## 1. The 30-second elevator pitch

> "It's an e-commerce backend built as **seven .NET 9 microservices** with an **Angular 20** frontend. Each service owns its own database, the frontend only ever talks to an **Ocelot API gateway**, and the services talk to each other two ways: **gRPC** for fast synchronous calls and **RabbitMQ** for asynchronous, event-driven flows. The headline flow is checkout: a user checks out, and the order is created and paid for **asynchronously** through a choreography-based saga, made reliable with the **Transactional Outbox pattern**. Everything runs in Docker, and all services log to **Elasticsearch** with a shared correlation ID so I can trace one request across the whole system in Kibana."

If they want one sentence: *"A polyglot, event-driven .NET microservices store with an API gateway, a saga-based checkout, and centralized logging — all containerized."*

---

## 2. Why microservices here (be ready for "why not a monolith?")

> "I split it by **business capability** — catalog, basket, ordering, payment, identity, discounts. Each one can be developed, deployed and scaled independently, and each owns its own data. The payoff shows up in two places: the **catalog** is read-heavy and can scale on its own, and **payment** is slow and failure-prone, so running it asynchronously keeps it from blocking checkout. The cost is operational complexity — more moving parts, eventual consistency, distributed tracing — which is exactly why there's a gateway, a message bus and centralized logging."

**Database-per-service / polyglot persistence** is the point to land:

| Service | Store | Why that store |
|---|---|---|
| Catalog | MongoDB | Document-shaped, read-heavy, flexible schema |
| Basket | Redis | Ephemeral cart, needs fast key/value read-write |
| Discount | PostgreSQL (Dapper) | Simple relational lookup, micro-ORM is enough |
| Ordering | SQL Server (EF Core) | System of record — needs ACID transactions |
| Identity | SQL Server (EF Core) | ASP.NET Identity's relational schema |
| Payment | *(none)* | Stateless event processor |

> "No service reaches into another's database. If they need each other's data, they call an API or react to an event. That's what keeps them independently deployable."

---

## 3. Architecture — the whiteboard diagram

Draw this. It's the backbone of the whole conversation.

```
                      Angular Frontend (4200)
                                │  (only ever calls the gateway)
                                ▼
                     Ocelot API Gateway (8010)
                       • routing  • JWT validation  • CORS  • correlation id
                                │
   ┌──────────┬──────────┬──────┴─────┬──────────┬──────────┐
   ▼          ▼          ▼            ▼          ▼          ▼
 Catalog    Basket    Ordering     Payment    Identity   Discount
 (8000)     (8001)     (8003)       (8004)     (8005)   (8002, gRPC)
   │          │ ↕gRPC     │            │          │          │
 Mongo      Redis     SQL Server    (no DB)   SQL Server  Postgres
                                       │
            RabbitMQ  ◄──────────────── async event bus (MassTransit)
                                       │
            Elasticsearch + Kibana ◄── every service's logs (Serilog)
```

Talking points while you draw it:
- **Gateway is the only public door.** "The browser never knows a service exists. It calls the gateway, which routes to the right downstream service and enforces auth."
- **Two arrows, two styles.** "Solid gRPC arrow from Basket to Discount is synchronous. The RabbitMQ bus underneath is asynchronous — that's where checkout, ordering and payment live."
- **Logging is horizontal.** "Everything flows into Elasticsearch, tagged with a correlation id."

---

## 4. The two communication styles (a favorite interview topic)

> "I deliberately used **both** styles because they solve different problems."

**Synchronous — gRPC (Basket → Discount):**
> "When a user adds an item, Basket needs the coupon price **right now** to store the discounted price. That's a request/response need, and it happens often, so I used gRPC — a binary protocol over HTTP/2, much faster than JSON for internal calls. The `.proto` file is the contract both sides compile from."

**Asynchronous — RabbitMQ + MassTransit (checkout chain):**
> "Checkout, order creation and payment are connected by **events**, not blocking calls. The user shouldn't wait for payment to finish. Basket publishes a checkout event and returns immediately; everything after that happens in the background. MassTransit is the abstraction over RabbitMQ — it handles serialization, retries and consumer wiring."

The one-liner to remember: **"gRPC when the caller needs an answer now; messaging when it doesn't."**

---

## 5. The star flow — checkout, end to end

This is the story the whole project is built around. Know it cold.

```
1. User clicks Checkout (Angular)
        │  POST /Basket/Checkout  (JWT attached)
        ▼
2. Gateway validates the JWT, forwards to Basket
        ▼
3. Basket: reads cart from Redis → maps to BasketCheckoutEvent
          → publishes it to RabbitMQ (basketcheckout-queue)
          → deletes the cart → returns immediately   ◄── user is done waiting here
        ▼
4. Ordering (BasketOrderingConsumer): 
          → saves Order with Status = Pending (SQL Server)
          → writes an OutboxMessage row (the OrderCreatedEvent as JSON)
        ▼
5. Ordering (OutboxMessageDispatcher, every 5s):
          → reads unpublished outbox rows → publishes OrderCreatedEvent
          → marks them processed
        ▼
6. Payment (OrderCreatedConsumer):
          → simulates the charge (1s)
          → TotalPrice > 0 ? PaymentCompletedEvent : PaymentFailedEvent
        ▼
7. Ordering (PaymentCompleted/FailedConsumer):
          → sets Order.Status = Paid  (or Failed)
```

How to narrate it:
> "The key idea is that checkout is **asynchronous and eventually consistent**. The user gets an instant response at step 3 — the order is Pending. Then the system works through it: Ordering creates the order, tells Payment via the outbox, Payment replies with success or failure, and Ordering moves the order to Paid or Failed. No service calls another directly — they react to events. That's a **choreography-based saga**."

---

## 6. The three patterns that make this flow work

### a) CQRS with MediatR

> "Controllers and consumers are thin. They build a **command** or **query** and send it through MediatR, which routes it to exactly one handler that holds the business logic. Reads and writes are separate classes. The nice side effect in Ordering is that an order created from a **REST call** and one created from a **RabbitMQ message** go through the *same* handler, validation and logging — the consumer just maps the event to the same command."

### b) Transactional Outbox (the reliability story)

> "After saving an order, I need to tell Payment. The naive way is: save to the DB, then publish to RabbitMQ. But those are two systems with no shared transaction — if the publish fails after the commit, the order is stuck Pending forever; if I publish first and the DB fails, Payment charges for an order that doesn't exist. That's the **dual-write problem**.
>
> The outbox solves it: instead of publishing directly, I write the event as a **row in the same database** as the order. A background dispatcher polls that table every five seconds and publishes unsent rows to RabbitMQ. If the broker is down, the row just waits. The event can be **delayed but never lost** — at-least-once delivery."

Honest follow-up to volunteer (shows maturity):
> "In the current code the order and the outbox row are two separate `SaveChanges` calls, so they're not strictly atomic yet — the clean fix is one transaction or a Unit of Work. And because delivery is at-least-once, consumers should be **idempotent**."

### c) Saga — choreography, not orchestration

> "The order lifecycle — Pending → Paid or Failed — spans Ordering and Payment. There's **no central orchestrator**; each service reacts to the previous event and emits the next. That's **choreography**. Setting an order to Failed is the saga's **compensating action** — you can't roll back a distributed transaction, so you record the failure and let the business react."

If asked *orchestration vs choreography*: "Orchestration has one coordinator telling each step what to do — easier to see the whole flow, but a central point of coupling. Choreography is loosely coupled and simpler to start with, but the logic is spread across services, which is why correlation IDs and good logging matter so much here."

---

## 7. Supporting patterns (quick hits)

- **API Gateway (Ocelot):** single entry point, routing, CORS, and JWT validation at the edge. Public routes (browse catalog) need no token; protected routes (checkout) do.
- **JWT auth (stateless):** Identity signs a token with a symmetric key; the gateway and services validate it with the **same** key, issuer and audience — so no service has to call Identity to check a token. 60-minute expiry.
- **Repository pattern:** data access behind an interface so handlers don't depend on EF Core/Mongo directly (and are easy to unit-test). Ordering uses a **generic** `RepositoryBase<T>`.
- **Resilience (Polly):** Ordering retries DB migration at startup with exponential backoff, because SQL Server in Docker is slow to boot; EF also retries transient SQL errors at runtime.
- **Shared event contracts:** all event classes live in one `EventBus.Messages` project referenced by every publisher/consumer, so a change to an event breaks compilation everywhere it's used — producers and consumers can't drift.

---

## 8. Per-service 20-second talking points

| Service | What to say |
|---|---|
| **Catalog** (8000, Mongo) | "Read-heavy product catalog. CQRS over MongoDB; products embed their brand and type so one read renders a product. Idempotent JSON seeder on startup." |
| **Discount** (8002, Postgres) | "Internal-only **gRPC** coupon service. Dapper, not EF — it's a simple lookup. Called by Basket on every cart change." |
| **Basket** (8001, Redis) | "Carts in Redis for speed. Calls Discount over gRPC to store discounted prices, and publishes the checkout event to RabbitMQ. The connector service." |
| **Ordering** (8003, SQL Server) | "The system of record and the most complex service. EF Core, CQRS + FluentValidation, the **Outbox**, and three event consumers driving the order lifecycle." |
| **Payment** (8004, no DB) | "Stateless event processor. Consumes OrderCreated, simulates the charge, publishes Completed/Failed. Where a real Stripe/Razorpay call would go." |
| **Identity** (8005, SQL Server) | "ASP.NET Core Identity + JWT. Register/login, issues signed tokens the gateway trusts without calling back." |
| **Gateway** (8010, Ocelot) | "Single public entry point: routing, JWT enforcement, CORS, correlation IDs." |

---

## 9. Cross-cutting: observability (how you prove it works)

> "Because the flow is spread across services, tracing is essential. A `CorrelationIdMiddleware` assigns an ID at the gateway and it rides along in the `x-correlation-id` header **and inside every event**. All services log through Serilog to Elasticsearch, so in Kibana I can filter by one correlation ID and watch a single checkout move through Basket, Ordering, Payment and back — across process boundaries and a message queue."

Supporting UIs you can mention: **RabbitMQ management** (15672) to watch queues, **Kibana** (5601) for logs, **Portainer** (9090) for container health.

---

## 10. Likely interview questions — and crisp answers

**Q: How does a service know about another service's data?**
> "It doesn't read its database. It either calls an API/gRPC endpoint, or it reacts to an event that carries the data it needs."

**Q: What happens if RabbitMQ is down during checkout?**
> "The user still succeeds — the order is saved as Pending and the event sits in the outbox table. When RabbitMQ recovers, the dispatcher publishes it. Nothing is lost."

**Q: What if the same message is delivered twice?**
> "Delivery is at-least-once, so duplicates are possible. The right fix is idempotent consumers — e.g. Payment tracking processed order IDs. That's a known improvement area."

**Q: Why is the cart in Redis and not SQL?**
> "Carts are short-lived and change constantly; I don't need relational integrity, I need fast key/value access. Redis fits that, and it keeps cart load off the transactional databases."

**Q: How is checkout secured?**
> "The checkout route requires a JWT. The gateway validates it before the request ever reaches Basket, using the same signing key as Identity — so auth is stateless and enforced at the edge."

**Q: Where's the business transaction boundary?**
> "Within a service it's a database transaction. Across services there is no distributed transaction — it's a saga with eventual consistency and compensation (marking the order Failed)."

**Q: How would you scale this?**
> "Catalog scales horizontally for reads. Ordering can run multiple instances as competing consumers on the queue. The things to harden first are the outbox atomicity, idempotent consumers, and locking so multiple dispatchers don't double-publish."

---

## 11. Honest trade-offs / "what would you improve?"

Volunteering these signals seniority:

1. **Outbox atomicity** — order and outbox row should commit in one transaction (Unit of Work).
2. **Idempotent consumers** — guard against duplicate message delivery.
3. **Correlation ID gap** — it isn't copied onto the command on the main checkout path, so the end-to-end trace can break; small fix.
4. **PCI concern** — card number/CVV currently flow through events and are stored; a real system tokenizes at the edge and never stores the CVV.
5. **Payment is simulated** — the hook for a real provider (Stripe/Razorpay) is there but not implemented.
6. **Global error handling / validation to HTTP mapping** — some exceptions surface as 500s instead of 400/404.
7. **Secrets in config** — JWT key and DB passwords are in appsettings; move to a secret store.

---

## 12. The 60-second version to memorize

> "It's a .NET 9 microservices e-commerce app with an Angular 20 frontend. Seven services — catalog, basket, discount, ordering, payment, identity and an Ocelot gateway — each owning its own database: Mongo for catalog, Redis for the cart, Postgres for discounts, SQL Server for orders and identity. The frontend only talks to the gateway, which handles routing, CORS and JWT validation. Services communicate two ways: gRPC when Basket needs a coupon price synchronously, and RabbitMQ for the asynchronous checkout chain. That chain is the heart of it: the user checks out, Basket publishes an event and returns instantly, Ordering saves a Pending order and — using the Transactional Outbox pattern — reliably publishes an OrderCreated event, Payment processes it and replies with success or failure, and Ordering moves the order to Paid or Failed. That's a choreography-based saga with eventual consistency. Everything runs in Docker and logs to Elasticsearch with a correlation ID so I can trace one checkout across every service in Kibana. If I kept going, I'd make the outbox write fully atomic, make the consumers idempotent, stop storing card data, and plug in a real payment provider."

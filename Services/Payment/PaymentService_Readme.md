# Payment Service

## 1. The one-line pitch

> "The Payment Service is the microservice that **processes payments** in my e-commerce app. It's not a typical request/response API — it's an **event-driven consumer**. It listens on **RabbitMQ** (via **MassTransit**) for an `OrderCreatedEvent`, simulates charging the customer, and publishes back either a `PaymentCompletedEvent` or a `PaymentFailedEvent`. It's an **ASP.NET Core 9** worker with **no database of its own** — it's a pure message handler."


---

## 2. Where it sits in the overall system

```
          (checkout)                      (OrderCreatedEvent)
Basket ───────────────► Ordering ─────────────────────────────┐
                           │  creates the order (status Pending) │
                           │                                     ▼
                           │                           RabbitMQ: ordercreated-queue
                           │                                     │
                           │                                     ▼
                           │                            ┌──────────────────┐
                           │                            │  Payment Service  │
                           │                            │  (this service)   │
                           │                            └──────────────────┘
                           │                                     │ processes payment
                           │         PaymentCompletedEvent  ◄────┤
                           │         PaymentFailedEvent     ◄────┘
                           ▼                               (published to RabbitMQ)
             Ordering's PaymentCompleted/PaymentFailed consumers
                           │
                           ▼
             Order status updated → Paid (or left/failed)
```

- **Payment has no HTTP endpoints that matter.** The client and gateway never call it. It communicates **only through messages** on the bus.
- It sits in the middle of an **event-driven (choreography) saga**: Ordering emits an event, Payment reacts and emits its own, and Ordering reacts again. No central orchestrator tells each step what to do — each service just listens and responds.
- It has **no database** — it's stateless. Everything it needs arrives inside the message.

**Why make payment its own event-driven service?**
> "Payment is slow and can fail — exactly the kind of work you don't want blocking the checkout HTTP call. By doing it asynchronously over a queue, checkout returns immediately with the order marked Pending, and the payment result catches up later. The queue also gives durability and retries: if Payment is down, messages wait for it instead of being lost."

---

## 3. The folder structure (deliberately tiny)

| Folder / file | What it is | Plain-English role |
|---|---|---|
| `Consumers/OrderCreatedConsumer.cs` | The one consumer | The **worker**: reacts to `OrderCreatedEvent`, publishes the result |
| `Program.cs` | Startup | Wires up **MassTransit + RabbitMQ**, Serilog, the consumer |
| `appsettings.json` | Config | The RabbitMQ host address and Elasticsearch URI |
| *(shared)* `EventBus.Messages` | Referenced project | The **event contracts** shared by every service on the bus |

> "There are no controllers, repositories or entities. The whole service is one consumer. That's by design — its only job is to handle one kind of message."

---

## 4. Life of a message (the most important thing to explain)

An order is checked out, Ordering publishes an `OrderCreatedEvent`, and:

```
1. RabbitMQ delivers the message to ordercreated-queue
       │  MassTransit routes it to the registered consumer
       ▼
2. OrderCreatedConsumer.Consume(ConsumeContext<OrderCreatedEvent>)
       │  reads context.Message (the order: Id, TotalPrice, CorrelationId, …)
       ▼
3. Push CorrelationId onto the Serilog log context
       │  so these logs line up with the rest of the request's trail
       ▼
4. Simulate processing:  await Task.Delay(1000)
       ▼
5. Decide the outcome:
       TotalPrice > 0  →  publish PaymentCompletedEvent  (success)
       otherwise       →  publish PaymentFailedEvent     (reason: "zero or negative")
       ▼
6. Ordering's PaymentCompletedConsumer picks up the result
       │  loads the order, sets Status = Paid, saves
       ▼
7. Done — no response is returned to anyone; the chain continues by events
```

How to say it:
> "The consumer implements `IConsumer<OrderCreatedEvent>`. MassTransit calls its `Consume` method whenever a message lands on the queue. I read the order off the message, simulate the charge, and then *publish* a new event describing what happened. I don't return anything — the next service in the saga is listening for my event."

---

## 5. The design pieces, one at a time

### a) MassTransit (the messaging abstraction)
`Program.cs` configures the bus:
```csharp
builder.Services.AddMassTransit(config =>
{
    config.AddConsumer<OrderCreatedConsumer>();
    config.UsingRabbitMq((ctx, cfg) =>
    {
        cfg.Host(builder.Configuration["EventBusSettings:HostAddress"]);
        cfg.ReceiveEndpoint(EventBusConstant.OrderCreatedQueue, c =>
        {
            c.ConfigureConsumer<OrderCreatedConsumer>(ctx);
        });
    });
});
```
- `AddConsumer` registers the handler.
- `UsingRabbitMq` points at the broker (from config).
- `ReceiveEndpoint(OrderCreatedQueue, …)` binds *this* consumer to the **`ordercreated-queue`** queue by name.

> "MassTransit is a layer over RabbitMQ. I think in terms of 'consume this event type' and 'publish that event type', and MassTransit handles exchanges, queues, serialization and acknowledgements underneath."

### b) The consumer
```csharp
public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent>
{
    public async Task Consume(ConsumeContext<OrderCreatedEvent> context) { … }
}
```
- `IConsumer<T>` is the MassTransit contract: "I handle messages of type `T`".
- `ConsumeContext<T>` wraps the message (`context.Message`) plus metadata and the ability to `Publish`/`Respond`.

### c) Publish vs Send (why `Publish`)
```csharp
await _publishEndpoint.Publish(completedEvent);
```
> "I **publish** the result rather than sending it to a specific queue. Publish is 'here's an event, whoever cares can subscribe'. Today only Ordering listens, but tomorrow a notifications service could subscribe to `PaymentCompletedEvent` without me changing a line. That loose coupling is the point of pub/sub."

### d) Shared event contracts (`EventBus.Messages`)
Every message type lives in a **shared project** both the publisher and consumer reference, so they agree on the shape:
- `OrderCreatedEvent` — the order details (Id, UserName, TotalPrice, address, card fields, …).
- `PaymentCompletedEvent` / `PaymentFailedEvent` — the outcomes Payment publishes.
- All inherit `BaseIntegrationEvent`, which carries a **`CorrelationId`** and a `CreationDate`.
- Queue names are constants in `EventBusConstant` (`ordercreated-queue`, `paymentcompleted-queue`, …) so nobody hard-codes strings.

### e) Dependency Injection
The consumer is constructed by MassTransit with `IPublishEndpoint` (to publish results) and `ILogger<OrderCreatedConsumer>` injected.

---

## 6. Correlation IDs (a strong interview point)

```csharp
using (Serilog.Context.LogContext.PushProperty("CorrelationId", message.CorrelationId))
{
    // all logging in here is tagged with the same CorrelationId
}
```
- The `CorrelationId` is set once (in middleware) when the user's request first enters the system and then **rides along inside every event** via `BaseIntegrationEvent`.
- Payment pushes it onto the Serilog `LogContext`, so its log lines carry the same ID as the original checkout.

> "One customer checkout touches Basket, Ordering, Payment and back to Ordering — across process boundaries and a message queue. The correlation ID is the thread that stitches all those logs together in Kibana, so I can follow a single payment end to end."

---

## 7. The outcome logic (what 'processing' actually does)

```csharp
await Task.Delay(1000);              // stand-in for calling a real payment gateway
if (message.TotalPrice > 0)
{
    await _publishEndpoint.Publish(new PaymentCompletedEvent {
        OrderId = message.Id, CorrelationId = message.CorrelationId });
}
else
{
    await _publishEndpoint.Publish(new PaymentFailedEvent {
        OrderId = message.Id, CorrelationId = message.CorrelationId,
        Reason  = "Total price was zero or negative." });
}
```
> "Payment is **simulated**: a one-second delay stands in for a real gateway call, and the rule is simply 'a positive total succeeds'. In a real system this is where I'd call Stripe or a card processor, handle its response, and translate that into the completed/failed event. The saga around it wouldn't change — only this method would."

---

## 8. How the result flows back (closing the saga)

Payment doesn't update any order itself — it just announces the result. **Ordering** is listening:

- `PaymentCompletedConsumer` (in Ordering): loads the order by `OrderId`, sets `Status = Paid`, saves. If the order isn't found it logs a warning and stops.
- `PaymentFailedConsumer` (in Ordering): handles the failure path.

> "This is choreography, not orchestration. Nobody conducts the sequence; each service reacts to the previous event and emits the next. The upside is loose coupling. The downside is the flow is spread across services, so you lean on correlation IDs and logging to see the whole picture."

---

## 9. Configuration, logging and Docker

- **Config:** `appsettings.json` sets `EventBusSettings:HostAddress` to `amqp://guest:guest@localhost:5672` for local runs. In Docker, `docker-compose.override.yml` overrides it with `EventBusSettings__HostAddress=amqp://guest:guest@rabbitmq:5672/`, where `rabbitmq` is the container name. The `__` maps to the `:` nesting in JSON.
- **No connection string, no volume** — Payment stores nothing, so there's no database and nothing to persist.
- **Logging:** **Serilog** via the shared `Common.Logging` project, shipping to **Elasticsearch** (`ElasticConfiguration:Uri`), with a **`CorrelationIdMiddleware`** registered.
- **Swagger / OpenAPI** are enabled in Development, though the service has no meaningful HTTP surface — it's there for consistency with the other services.
- **Dockerfile:** a **multi-stage build** — SDK image builds and publishes, the final image carries only the ASP.NET runtime plus the DLLs, runs as a non-root user, and exposes port 8080 (mapped to **8004** on the host).
- **RabbitMQ** runs as the `rabbitmq:3-management-alpine` container, with the management UI on port **15672** (great for watching queues and messages during a demo).

---

## 10. "What would you improve?" (interviewers almost always ask)

1. **Payment is simulated.** `Task.Delay(1000)` and "TotalPrice > 0 = success" are placeholders. The real work — calling a payment provider and mapping its response — isn't there yet.
2. **The result events drop data.** `PaymentCompletedEvent` has `UserName` and `TotalPrice` fields, but the consumer only sets `OrderId` and `CorrelationId`, so those fields arrive empty at Ordering. *Fix:* copy them from the incoming message.
3. **No idempotency.** If RabbitMQ redelivers the same `OrderCreatedEvent` (which it can — delivery is at-least-once), the payment is processed twice. *Fix:* track processed order/message IDs (an inbox) and skip duplicates.
4. **No retry / error-handling policy.** There's no explicit MassTransit retry, redelivery or dead-letter configuration, so a transient failure falls back to defaults. *Fix:* configure `UseMessageRetry` and a dead-letter strategy for poison messages.
5. **No record of payments.** Because the service is stateless, there's no audit trail of what was charged. A real payment service usually needs a ledger, even if the saga is event-driven.
6. **Sensitive card data on the bus.** `OrderCreatedEvent` carries `CardNumber`, `Cvv`, etc. in plain text through the queue. That's a PCI red flag. *Fix:* tokenize at the edge and never put raw card data on the bus.
7. **`app.UseAuthorization()` with no authentication.** It's a copy-paste leftover from the API template; the service has no protected endpoints, so it's dead middleware.
8. **The failure test is weak.** Only a non-positive total "fails". Real failures (declined card, timeout, fraud) need to be modeled and surfaced as distinct reasons.
9. **No health checks or metrics.** For a background consumer, a health endpoint and queue-depth metrics would make it observable in production.

---

## 11. A 60-second version to memorize

> "Payment is an ASP.NET Core 9 microservice, but it's really an event-driven worker, not an API. It uses MassTransit over RabbitMQ to consume `OrderCreatedEvent` off the `ordercreated-queue`. When an order comes in, it simulates charging the customer — a one-second delay standing in for a real gateway — and then publishes either a `PaymentCompletedEvent` or a `PaymentFailedEvent`. Ordering is subscribed to those and updates the order's status to Paid. That makes this the middle step of a choreography-based saga: each service reacts to the previous event and emits the next, with no central orchestrator. It has no database — it's stateless, everything it needs is in the message — and it carries a correlation ID through every event so I can trace one checkout across all the services in Kibana. It runs in Docker alongside RabbitMQ and logs through Serilog to Elasticsearch. If I kept working on it, I'd integrate a real payment provider, make the consumer idempotent, add retries and dead-lettering, stop putting raw card data on the bus, and persist a payment record for auditing."

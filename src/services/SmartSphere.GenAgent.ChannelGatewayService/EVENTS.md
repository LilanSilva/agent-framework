# SmartSphere.GenAgent.ChannelGatewayService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration

| Setting | Value |
|---|---|
| Topic | `gateway-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `transcript-worker-sub` | TranscriptWorker | `EventType IN ('RequestReceived')` |
| `analytics-sub` | Analytics Pipeline (future) | `EventType IN ('RequestReceived', 'RequestRejected')` |
| `admin-portal-sub` | AdminPortal | `EventType IN ('RequestRejected')` WHERE `Reason = 'QuotaExceeded'` |

---

## Events Published

| Event | Published When | Subscribers |
|---|---|---|
| `RequestReceived` | Valid request successfully processed through the pipeline | TranscriptWorker, Analytics |
| `RequestRejected` | Request rejected for any reason (invalid tenant, quota exceeded, rate limited) | AdminPortal (for alerts), Analytics |

---

## Event Contracts (C# Records)

All events extend `IntegrationEvent` from `Platform.Messaging`.

```csharp
// Base event — defined in SmartSphere.GenAgent.Platform.Messaging
public abstract record IntegrationEvent
{
    public Guid EventId { get; init; } = Guid.NewGuid();
    public DateTimeOffset Timestamp { get; init; } = DateTimeOffset.UtcNow;
    public string CorrelationId { get; init; } = string.Empty;
    public string Source { get; init; } = string.Empty;
}
```

### RequestReceivedEvent

```csharp
public record RequestReceivedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string Channel { get; init; } = string.Empty;        // "twilio-voice", "twilio-sms", "whatsapp", "webchat"
    public string SenderIdentifier { get; init; } = string.Empty; // masked phone/user ID
    public string SessionId { get; init; } = string.Empty;
    public string AgentId { get; init; } = string.Empty;
    public int EstimatedInputTokens { get; init; }
    public decimal EstimatedCost { get; init; }
    public long ProcessingTimeMs { get; init; }                  // total gateway processing time
}
```

### RequestRejectedEvent

```csharp
public record RequestRejectedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string Channel { get; init; } = string.Empty;
    public string SenderIdentifier { get; init; } = string.Empty;
    public string Reason { get; init; } = string.Empty;         // "InvalidTenant", "QuotaExceeded", "RateLimited", "InvalidPayload"
    public string Details { get; init; } = string.Empty;        // human-readable detail
    public decimal? CurrentUsage { get; init; }                  // populated for QuotaExceeded
    public decimal? MonthlyLimit { get; init; }                  // populated for QuotaExceeded
}
```

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `RequestReceived`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name (used for subscription filters) |
| Custom Property: `Source` | `ChannelGatewayService` |
| Custom Property: `TenantId` | Tenant GUID (for partition routing) |
| Custom Property: `Channel` | Channel type (for filtering) |
| Custom Property: `Reason` | Rejection reason (only on `RequestRejected`) |

---

## Publishing Strategy

Since ChannelGatewayService has **no database**, it cannot use the transactional outbox pattern. Instead, events are published directly to Service Bus with retry logic.

```csharp
public class DirectEventPublisher : IEventPublisher
{
    private readonly ServiceBusSender _sender;
    private readonly ILogger<DirectEventPublisher> _logger;

    public async Task PublishAsync<TEvent>(TEvent @event, CancellationToken ct = default)
        where TEvent : IntegrationEvent
    {
        var message = new ServiceBusMessage(JsonSerializer.SerializeToUtf8Bytes(@event))
        {
            ContentType = "application/json",
            Subject = typeof(TEvent).Name,
            CorrelationId = @event.CorrelationId,
            MessageId = @event.EventId.ToString()
        };

        message.ApplicationProperties["EventType"] = typeof(TEvent).Name;
        message.ApplicationProperties["Source"] = "ChannelGatewayService";

        try
        {
            await _sender.SendMessageAsync(message, ct);
        }
        catch (Exception ex)
        {
            // Events are best-effort for analytics — log and continue
            _logger.LogWarning(ex, "Failed to publish {EventType} for CorrelationId={CorrelationId}",
                typeof(TEvent).Name, @event.CorrelationId);
        }
    }
}
```

### Important: Fire-and-Forget Semantics

Gateway events are **analytics and audit events**, not critical business events. If Service Bus is temporarily unavailable:
- The request is **still processed** normally.
- The event is **lost** (no outbox fallback).
- A warning is logged for operational monitoring.

This is an intentional trade-off: gateway throughput and latency are prioritized over event delivery guarantees.

# SmartSphere.GenAgent.TenantService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration

| Setting | Value |
|---|---|
| Topic | `tenant-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `agent-catalog-sub` | AgentCatalogService | `EventType IN ('TenantCreated', 'TenantUpdated', 'TenantDeactivated')` |
| `skill-registry-sub` | SkillRegistryService | `EventType IN ('TenantCreated', 'TenantUpdated', 'TenantDeactivated')` |
| `knowledge-sub` | KnowledgeService | `EventType IN ('TenantCreated', 'TenantUpdated', 'TenantDeactivated')` |
| `channel-gateway-sub` | ChannelGatewayService | `EventType IN ('TenantUpdated', 'TenantDeactivated', 'QuotaChanged', 'QuotaExceeded')` |
| `admin-portal-sub` | AdminPortal | `EventType IN ('QuotaThresholdReached', 'QuotaExceeded')` |

---

## Events Published

| Event | Published When | Subscribers |
|---|---|---|
| `TenantCreated` | New tenant created | AgentCatalogService, SkillRegistryService, KnowledgeService |
| `TenantUpdated` | Tenant details/settings changed | All admin services, ChannelGatewayService |
| `TenantDeactivated` | Tenant soft-deleted or suspended | ChannelGatewayService, AgentRuntimeService |
| `QuotaChanged` | Quota limits updated | ChannelGatewayService |
| `QuotaThresholdReached` | Usage hits 80%/90% of limit | AdminPortal (notification) |
| `QuotaExceeded` | Usage exceeds limit | ChannelGatewayService (blocks requests), Email notification to billing contact |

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

### TenantCreatedEvent

```csharp
public record TenantCreatedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string TenantName { get; init; } = string.Empty;
    public string Slug { get; init; } = string.Empty;
    public string Tier { get; init; } = string.Empty;
    public string CreatedBy { get; init; } = string.Empty;
}
```

### TenantUpdatedEvent

```csharp
public record TenantUpdatedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string TenantName { get; init; } = string.Empty;
    public string Tier { get; init; } = string.Empty;
    public bool IsActive { get; init; }
    public string UpdatedBy { get; init; } = string.Empty;
}
```

### TenantDeactivatedEvent

```csharp
public record TenantDeactivatedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string Reason { get; init; } = string.Empty;
    public string DeactivatedBy { get; init; } = string.Empty;
}
```

### QuotaChangedEvent

```csharp
public record QuotaChangedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public decimal NewMonthlyLimit { get; init; }
    public decimal PreviousMonthlyLimit { get; init; }
    public string ChangedBy { get; init; } = string.Empty;
}
```

### QuotaThresholdReachedEvent

```csharp
public record QuotaThresholdReachedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public decimal CurrentUsage { get; init; }
    public decimal MonthlyLimit { get; init; }
    public int ThresholdPercent { get; init; }
}
```

### QuotaExceededEvent

```csharp
public record QuotaExceededEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public decimal CurrentUsage { get; init; }
    public decimal MonthlyLimit { get; init; }
    public List<string> BillingContactEmails { get; init; } = [];
}
```

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `TenantCreated`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name (used for subscription filters) |
| Custom Property: `Source` | `TenantService` |
| Custom Property: `TenantId` | Tenant GUID (for partition routing) |

---

## Outbox Pattern Implementation

Events are never published directly. They are written to the `OutboxMessages` table inside the same database transaction as the domain change, then a background worker publishes them.

```
Command Handler
  └── Begin Transaction
        ├── Save entity changes
        ├── Write event to OutboxMessages table
        └── Commit Transaction

OutboxPublisherWorker (BackgroundService)
  └── Every 5 seconds:
        ├── Query unprocessed OutboxMessages (ORDER BY CreatedAt, LIMIT 50)
        ├── Publish to Service Bus
        ├── Mark as ProcessedAt = now
        └── On failure: increment RetryCount, log error, exponential backoff
```

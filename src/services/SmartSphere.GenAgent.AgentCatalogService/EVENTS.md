# SmartSphere.GenAgent.AgentCatalogService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration — Published Events

| Setting | Value |
|---|---|
| Topic | `agent-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `agent-runtime-sub` | AgentRuntimeService | `EventType IN ('AgentCreated', 'AgentUpdated', 'AgentPublished', 'AgentArchived', 'AgentSkillsChanged')` |
| `channel-gateway-sub` | ChannelGatewayService | `EventType IN ('AgentPublished', 'AgentArchived')` |

---

## Service Bus Configuration — Subscribed Events

| Source Topic | Subscription Name | Filter | Handler |
|---|---|---|---|
| `tenant-events` | `agent-catalog-sub` | `EventType = 'TenantDeactivated'` | `TenantDeactivatedEventHandler` |

---

## Events Published

| Event | Published When | Subscribers |
|---|---|---|
| `AgentCreated` | New agent created (Draft status) | AgentRuntimeService |
| `AgentUpdated` | Agent details (name, prompt, model) updated | AgentRuntimeService (cache invalidation) |
| `AgentPublished` | Agent version published (Draft → Published) | AgentRuntimeService (cache invalidation), ChannelGatewayService (agent availability) |
| `AgentArchived` | Agent archived (soft-deleted) | AgentRuntimeService (cache invalidation), ChannelGatewayService (remove from availability) |
| `AgentSkillsChanged` | Skills added/removed/reordered on an agent | AgentRuntimeService (cache invalidation) |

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

### AgentCreatedEvent

```csharp
public record AgentCreatedEvent : IntegrationEvent
{
    public Guid AgentId { get; init; }
    public Guid TenantId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public string ModelName { get; init; } = string.Empty;
    public string Status { get; init; } = "Draft";
    public string CreatedBy { get; init; } = string.Empty;
}
```

### AgentUpdatedEvent

```csharp
public record AgentUpdatedEvent : IntegrationEvent
{
    public Guid AgentId { get; init; }
    public Guid TenantId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public string ModelName { get; init; } = string.Empty;
    public double Temperature { get; init; }
    public int MaxTokens { get; init; }
    public string Status { get; init; } = string.Empty;
    public string UpdatedBy { get; init; } = string.Empty;
}
```

### AgentPublishedEvent

```csharp
public record AgentPublishedEvent : IntegrationEvent
{
    public Guid AgentId { get; init; }
    public Guid TenantId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public int VersionNumber { get; init; }
    public string ModelName { get; init; } = string.Empty;
    public List<Guid> SkillIds { get; init; } = [];
    public string PublishedBy { get; init; } = string.Empty;
}
```

### AgentArchivedEvent

```csharp
public record AgentArchivedEvent : IntegrationEvent
{
    public Guid AgentId { get; init; }
    public Guid TenantId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public string ArchivedBy { get; init; } = string.Empty;
    public string Reason { get; init; } = string.Empty;
}
```

### AgentSkillsChangedEvent

```csharp
public record AgentSkillsChangedEvent : IntegrationEvent
{
    public Guid AgentId { get; init; }
    public Guid TenantId { get; init; }
    public List<AgentSkillRef> CurrentSkills { get; init; } = [];
    public string ChangedBy { get; init; } = string.Empty;
}

public record AgentSkillRef
{
    public Guid SkillId { get; init; }
    public int Priority { get; init; }
}
```

---

## Subscribed Event Contracts

### TenantDeactivatedEvent (from TenantService)

```csharp
// Defined in SmartSphere.GenAgent.TenantService.Contracts
public record TenantDeactivatedEvent : IntegrationEvent
{
    public Guid TenantId { get; init; }
    public string Reason { get; init; } = string.Empty;
    public string DeactivatedBy { get; init; } = string.Empty;
}
```

**Handler behavior:** When `TenantDeactivatedEvent` is received, the handler archives all agents belonging to that tenant by setting `Status = 'Archived'` and `IsPublished = false`. An `AgentArchived` event is published for each archived agent to notify downstream services.

```csharp
public class TenantDeactivatedEventHandler : IMessageHandler<TenantDeactivatedEvent>
{
    public async Task HandleAsync(TenantDeactivatedEvent @event, CancellationToken ct)
    {
        var agents = await _agentRepository.GetActiveByTenantAsync(@event.TenantId, ct);
        foreach (var agent in agents)
        {
            agent.Archive($"Tenant deactivated: {@event.Reason}");
            // Outbox pattern — event written to OutboxMessages in same transaction
        }
        await _unitOfWork.SaveChangesAsync(ct);

        _logger.LogWarning("Tenant {TenantId} deactivated — archived {Count} agents",
            @event.TenantId, agents.Count);
    }
}
```

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `AgentPublished`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name (used for subscription filters) |
| Custom Property: `Source` | `AgentCatalogService` |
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

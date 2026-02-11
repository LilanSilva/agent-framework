# SmartSphere.GenAgent.SkillRegistryService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration — Published Events

| Setting | Value |
|---|---|
| Topic | `skill-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `agent-runtime-sub` | AgentRuntimeService | `EventType IN ('SkillRegistered', 'SkillUpdated', 'SkillDeactivated', 'SkillVersionPublished')` |
| `agent-catalog-sub` | AgentCatalogService | `EventType IN ('SkillDeactivated', 'SkillUpdated')` |

---

## Service Bus Configuration — Subscribed Events

| Source Topic | Subscription Name | Filter | Handler |
|---|---|---|---|
| `tenant-events` | `skill-registry-sub` | `EventType = 'TenantDeactivated'` | `TenantDeactivatedEventHandler` |

---

## Events Published

| Event | Published When | Subscribers |
|---|---|---|
| `SkillRegistered` | New skill created (active status) | AgentRuntimeService |
| `SkillUpdated` | Skill details (name, schema, connection) updated | AgentRuntimeService (cache invalidation), AgentCatalogService (skill availability) |
| `SkillDeactivated` | Skill deactivated (soft-deleted) | AgentRuntimeService (cache invalidation), AgentCatalogService (remove from assignment options) |
| `SkillVersionPublished` | New skill version published | AgentRuntimeService (cache invalidation) |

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

### SkillRegisteredEvent

```csharp
public record SkillRegisteredEvent : IntegrationEvent
{
    public Guid SkillId { get; init; }
    public Guid? TenantId { get; init; }          // null = global skill
    public string SkillName { get; init; } = string.Empty;
    public string SkillType { get; init; } = string.Empty; // API, Function, Composite
    public bool HasApiSchema { get; init; }
    public bool HasConnection { get; init; }
    public string CreatedBy { get; init; } = string.Empty;
}
```

### SkillUpdatedEvent

```csharp
public record SkillUpdatedEvent : IntegrationEvent
{
    public Guid SkillId { get; init; }
    public Guid? TenantId { get; init; }
    public string SkillName { get; init; } = string.Empty;
    public string SkillType { get; init; } = string.Empty;
    public bool IsActive { get; init; }
    public bool SchemaChanged { get; init; }       // true if ApiSchemaJson was modified
    public bool ConnectionChanged { get; init; }   // true if ConnectionSecretName was modified
    public string UpdatedBy { get; init; } = string.Empty;
}
```

### SkillDeactivatedEvent

```csharp
public record SkillDeactivatedEvent : IntegrationEvent
{
    public Guid SkillId { get; init; }
    public Guid? TenantId { get; init; }
    public string SkillName { get; init; } = string.Empty;
    public string Reason { get; init; } = string.Empty;
    public string DeactivatedBy { get; init; } = string.Empty;
}
```

### SkillVersionPublishedEvent

```csharp
public record SkillVersionPublishedEvent : IntegrationEvent
{
    public Guid SkillId { get; init; }
    public Guid? TenantId { get; init; }
    public string SkillName { get; init; } = string.Empty;
    public int VersionNumber { get; init; }
    public bool SchemaChanged { get; init; }
    public bool ConnectionChanged { get; init; }
    public string PublishedBy { get; init; } = string.Empty;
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

**Handler behavior:** When `TenantDeactivatedEvent` is received, the handler deactivates all tenant-scoped skills for that tenant by setting `IsActive = false`. A `SkillDeactivated` event is published for each deactivated skill to notify downstream services. Global skills (`TenantId = NULL`) are **not** affected.

```csharp
public class TenantDeactivatedEventHandler : IMessageHandler<TenantDeactivatedEvent>
{
    public async Task HandleAsync(TenantDeactivatedEvent @event, CancellationToken ct)
    {
        var skills = await _skillRepository.GetActiveTenantScopedAsync(@event.TenantId, ct);
        foreach (var skill in skills)
        {
            skill.Deactivate($"Tenant deactivated: {@event.Reason}");
            // Outbox pattern — event written to OutboxMessages in same transaction
        }
        await _unitOfWork.SaveChangesAsync(ct);

        _logger.LogWarning("Tenant {TenantId} deactivated — deactivated {Count} tenant-scoped skills",
            @event.TenantId, skills.Count);
    }
}
```

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `SkillRegistered`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name (used for subscription filters) |
| Custom Property: `Source` | `SkillRegistryService` |
| Custom Property: `TenantId` | Tenant GUID or `"global"` (for partition routing) |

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

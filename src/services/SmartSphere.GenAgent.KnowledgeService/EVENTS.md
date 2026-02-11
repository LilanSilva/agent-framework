# SmartSphere.GenAgent.KnowledgeService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration

| Setting | Value |
|---|---|
| Topic | `knowledge-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions (Published by KnowledgeService)

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `agent-runtime-sub` | AgentRuntimeService | `EventType IN ('DocumentIndexed', 'DocumentDeleted')` |
| `admin-portal-sub` | AdminPortal | `EventType IN ('DocumentIndexed', 'IndexingFailed', 'DocumentDeleted')` |

### Subscriptions (Consumed by KnowledgeService)

KnowledgeService subscribes to events from other services:

| Source Topic | Subscription Name | Filter | Action |
|---|---|---|---|
| `tenant-events` | `knowledge-tenant-sub` | `EventType IN ('TenantDeactivated')` | Soft-delete all tenant documents, remove blob container, delete AI Search index |

---

## Events Published

| Event | Published When | Subscribers |
|---|---|---|
| `DocumentUploaded` | New document uploaded to Blob Storage | — (internal use, triggers indexing) |
| `DocumentIndexed` | Document successfully chunked, embedded, and indexed | AgentRuntimeService (cache invalidation), AdminPortal (status update) |
| `DocumentDeleted` | Document soft-deleted by admin | AgentRuntimeService (cache invalidation), AdminPortal (status update) |
| `IndexingFailed` | Indexing pipeline failed after max retries | AdminPortal (error notification) |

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

### DocumentUploadedEvent

```csharp
public record DocumentUploadedEvent : IntegrationEvent
{
    public Guid DocumentId { get; init; }
    public Guid TenantId { get; init; }
    public string Title { get; init; } = string.Empty;
    public string FileName { get; init; } = string.Empty;
    public string BlobPath { get; init; } = string.Empty;
    public string ContentType { get; init; } = string.Empty;
    public long FileSizeBytes { get; init; }
    public string UploadedBy { get; init; } = string.Empty;
}
```

### DocumentIndexedEvent

```csharp
public record DocumentIndexedEvent : IntegrationEvent
{
    public Guid DocumentId { get; init; }
    public Guid TenantId { get; init; }
    public string Title { get; init; } = string.Empty;
    public int ChunkCount { get; init; }
    public int TotalTokens { get; init; }
    public string EmbeddingModel { get; init; } = string.Empty;
    public long IndexingDurationMs { get; init; }
}
```

### DocumentDeletedEvent

```csharp
public record DocumentDeletedEvent : IntegrationEvent
{
    public Guid DocumentId { get; init; }
    public Guid TenantId { get; init; }
    public string Title { get; init; } = string.Empty;
    public string DeletedBy { get; init; } = string.Empty;
}
```

### IndexingFailedEvent

```csharp
public record IndexingFailedEvent : IntegrationEvent
{
    public Guid DocumentId { get; init; }
    public Guid TenantId { get; init; }
    public string Title { get; init; } = string.Empty;
    public string ErrorMessage { get; init; } = string.Empty;
    public int RetryCount { get; init; }
    public string FailedStage { get; init; } = string.Empty; // Parsing, Chunking, Embedding, Indexing
}
```

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `DocumentIndexed`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name (used for subscription filters) |
| Custom Property: `Source` | `KnowledgeService` |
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

---

## Consumed Event Handlers

### TenantDeactivatedEvent Handler

When a `TenantDeactivated` event is received from the `tenant-events` topic:

```csharp
public class TenantDeactivatedEventHandler : IEventHandler<TenantDeactivatedEvent>
{
    public async Task HandleAsync(TenantDeactivatedEvent @event, CancellationToken ct)
    {
        // 1. Soft-delete all documents for the tenant
        await _documentRepository.SoftDeleteAllByTenantAsync(@event.TenantId, ct);

        // 2. Delete all document chunks for the tenant
        await _chunkRepository.DeleteAllByTenantAsync(@event.TenantId, ct);

        // 3. Delete the tenant's Azure AI Search index
        await _vectorSearchService.DeleteTenantIndexAsync(@event.TenantId, ct);

        // 4. Delete the tenant's blob container
        await _blobStorageService.DeleteTenantContainerAsync(@event.TenantId, ct);

        Log.Information("Tenant {TenantId} knowledge data cleaned up", @event.TenantId);
    }
}
```

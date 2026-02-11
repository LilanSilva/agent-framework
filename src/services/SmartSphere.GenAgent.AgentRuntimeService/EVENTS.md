# SmartSphere.GenAgent.AgentRuntimeService — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Service Bus Configuration

| Setting | Value |
|---|---|
| Topic | `runtime-events` |
| Message TTL | 7 days |
| Max Delivery Count | 10 |
| Dead-Letter Queue | Enabled |
| Duplicate Detection | Enabled (5 min window) |

### Subscriptions

| Subscription Name | Subscriber | Filter |
|---|---|---|
| `transcript-worker-sub` | TranscriptWorker | `EventType IN ('ConversationStarted', 'MessageProcessed', 'ToolExecuted', 'AgentHandoff', 'ConversationEnded', 'ConversationAbandoned')` |
| `analytics-sub` | Analytics (future) | `EventType IN ('MessageProcessed', 'ConversationEnded')` |

---

## Events Published

| Event | Published When | Key Data |
|---|---|---|
| `ConversationStarted` | New session created for incoming request | TenantId, SessionId, AgentId, Channel, CorrelationId |
| `MessageProcessed` | A user message has been processed and response generated | SessionId, UserMessage (truncated), AssistantMessage (truncated), TokensUsed, Cost, ModelName, Duration |
| `ToolExecuted` | A tool/skill was invoked during processing | SessionId, SkillId, SkillName, InputParams (sanitized), Success, Duration, Cost |
| `AgentHandoff` | Conversation handed off from one agent to another | SessionId, FromAgentId, ToAgentId, Reason |
| `ConversationEnded` | Session explicitly ended by user or agent | SessionId, TotalMessages, TotalCost, TotalDuration, EndReason |
| `ConversationAbandoned` | Session timed out with no user activity | SessionId, LastActivityAt, TotalMessages, TotalCost |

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
    public string Source { get; init; } = "AgentRuntimeService";
}
```

### ConversationStartedEvent

```csharp
public record ConversationStartedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public string Channel { get; init; } = string.Empty; // WebChat, Phone, WhatsApp, SMS
    public string UserId { get; init; } = string.Empty;   // External user identifier
}
```

### MessageProcessedEvent

```csharp
public record MessageProcessedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public int MessageIndex { get; init; }
    public string UserMessagePreview { get; init; } = string.Empty;      // First 200 chars
    public string AssistantMessagePreview { get; init; } = string.Empty;  // First 200 chars
    public int InputTokens { get; init; }
    public int OutputTokens { get; init; }
    public string ModelName { get; init; } = string.Empty;
    public decimal Cost { get; init; }
    public int ToolCallCount { get; init; }
    public long DurationMs { get; init; }
}
```

### ToolExecutedEvent

```csharp
public record ToolExecutedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid SkillId { get; init; }
    public string SkillName { get; init; } = string.Empty;
    public bool Success { get; init; }
    public string? ErrorMessage { get; init; }
    public long DurationMs { get; init; }
    public decimal Cost { get; init; }
}
```

### AgentHandoffEvent

```csharp
public record AgentHandoffEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid FromAgentId { get; init; }
    public string FromAgentName { get; init; } = string.Empty;
    public Guid ToAgentId { get; init; }
    public string ToAgentName { get; init; } = string.Empty;
    public string Reason { get; init; } = string.Empty;
}
```

### ConversationEndedEvent

```csharp
public record ConversationEndedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public int TotalMessages { get; init; }
    public decimal TotalCost { get; init; }
    public long TotalDurationMs { get; init; }
    public string EndReason { get; init; } = string.Empty; // UserEnded, AgentEnded, Timeout, Error
}
```

### ConversationAbandonedEvent

```csharp
public record ConversationAbandonedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public DateTimeOffset LastActivityAt { get; init; }
    public int TotalMessages { get; init; }
    public decimal TotalCost { get; init; }
}
```

---

## Events Subscribed To

AgentRuntimeService also subscribes to events from other services for cache invalidation.

| Source Topic | Event | Action |
|---|---|---|
| `agent-events` | `AgentPublished`, `AgentArchived` | Invalidate cached agent config in Redis |
| `skill-events` | `SkillUpdated`, `SkillDeactivated` | Invalidate cached skill metadata in Redis |
| `tenant-events` | `TenantDeactivated`, `QuotaExceeded` | Mark tenant as blocked in local Redis cache |

---

## Message Envelope (Service Bus Message Properties)

| Property | Value |
|---|---|
| `ContentType` | `application/json` |
| `Subject` | Event type name (e.g., `MessageProcessed`) |
| `CorrelationId` | Platform correlation ID |
| `MessageId` | `EventId` (for duplicate detection) |
| Custom Property: `EventType` | Event type name |
| Custom Property: `Source` | `AgentRuntimeService` |
| Custom Property: `TenantId` | Tenant GUID |
| Custom Property: `SessionId` | Session GUID |

---

## Outbox Pattern

Events are written to the `OutboxMessages` table in the same transaction as session state updates, then published by the `OutboxPublisherWorker` background service.

```
Agent Processing Pipeline
  └── Process user message
        ├── Call LLM
        ├── Execute tools
        ├── Update session in Redis
        ├── Begin DB Transaction
        │     ├── Persist message to ConversationMessages table
        │     ├── Write MessageProcessedEvent to OutboxMessages
        │     └── Commit
        └── Return response

OutboxPublisherWorker (BackgroundService)
  └── Every 3 seconds:
        ├── Query unprocessed OutboxMessages (ORDER BY CreatedAt, LIMIT 100)
        ├── Publish batch to Service Bus
        ├── Mark as ProcessedAt = now
        └── On failure: increment RetryCount, exponential backoff
```

> **Note:** The outbox polling interval is 3 seconds (vs. 5 for admin services) because runtime events are higher volume and time-sensitive for transcript generation.

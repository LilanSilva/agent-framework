# SmartSphere.GenAgent.TranscriptWorker — EVENTS.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 7. Message Queues & Events.

---

## Overview

The TranscriptWorker is a **consumer-only** service. It subscribes to events published by `AgentRuntimeService` and does **not** publish any events of its own.

---

## Service Bus Subscription Configuration

| Setting | Value |
|---|---|
| Topic | `runtime-events` |
| Subscription Name | `transcript-worker-sub` |
| Max Delivery Count | 10 |
| Lock Duration | 5 minutes |
| Auto-Delete on Idle | Never (permanent subscription) |
| Dead-Letter on Expiration | Enabled |
| Requires Session | **Yes** — uses `SessionId` for ordered per-conversation processing |

### Subscription Filter

```sql
EventType IN (
    'ConversationStarted',
    'MessageProcessed',
    'ToolExecuted',
    'AgentHandoff',
    'ConversationEnded',
    'ConversationAbandoned'
)
```

---

## Events Consumed

### ConversationStartedEvent

**Source:** AgentRuntimeService

**Handler action:**
1. Check idempotency (`ProcessedEvents` table).
2. Create a new `Transcripts` record with status `Active`.
3. Mark event as processed.

```csharp
public record ConversationStartedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public string AgentName { get; init; } = string.Empty;
    public string Channel { get; init; } = string.Empty;
    public string UserId { get; init; } = string.Empty;
}
```

---

### MessageProcessedEvent

**Source:** AgentRuntimeService

**Handler action:**
1. Check idempotency.
2. Append a `TranscriptMessages` record to the transcript.
3. Update `Transcripts.MessageCount`, `TotalCost`, `TotalInputTokens`, `TotalOutputTokens`, `LastActivityAt`.
4. Mark event as processed.

```csharp
public record MessageProcessedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public int MessageIndex { get; init; }
    public string UserMessagePreview { get; init; } = string.Empty;
    public string AssistantMessagePreview { get; init; } = string.Empty;
    public int InputTokens { get; init; }
    public int OutputTokens { get; init; }
    public string ModelName { get; init; } = string.Empty;
    public decimal Cost { get; init; }
    public int ToolCallCount { get; init; }
    public long DurationMs { get; init; }
}
```

> **Note:** The `Preview` fields contain only the first 200 characters. The full message content is fetched from AgentRuntimeService's session storage when building the final transcript or generating a summary.

---

### ToolExecutedEvent

**Source:** AgentRuntimeService

**Handler action:**
1. Check idempotency.
2. Insert a `TranscriptToolCalls` record.
3. Update transcript totals.
4. Mark event as processed.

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

---

### AgentHandoffEvent

**Source:** AgentRuntimeService

**Handler action:**
1. Check idempotency.
2. Insert an `AgentHandoffs` record.
3. Update transcript's `AgentId` and `AgentName` to the new agent.
4. Mark event as processed.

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

---

### ConversationEndedEvent

**Source:** AgentRuntimeService

**Handler action:**
1. Check idempotency.
2. Update transcript: `Status = 'Completed'`, `CompletedAt`, `EndReason`, final totals.
3. **Trigger summarization** — queue summary generation (fire-and-forget background task).
4. **Update analytics aggregates** — increment counters for the tenant/agent/period.
5. Mark event as processed.

```csharp
public record ConversationEndedEvent : IntegrationEvent
{
    public Guid SessionId { get; init; }
    public Guid TenantId { get; init; }
    public Guid AgentId { get; init; }
    public int TotalMessages { get; init; }
    public decimal TotalCost { get; init; }
    public long TotalDurationMs { get; init; }
    public string EndReason { get; init; } = string.Empty;
}
```

---

### ConversationAbandonedEvent

**Source:** AgentRuntimeService (or internally via AbandonmentDetectorWorker)

**Handler action:**
1. Check idempotency.
2. Update transcript: `Status = 'Abandoned'`, `CompletedAt = now`, `EndReason = 'Timeout'`.
3. Trigger summarization (same as ConversationEnded).
4. Update analytics aggregates (increment `AbandonedCount`).
5. Mark event as processed.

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

## Event Processing Pipeline

```
Service Bus Message Received
  │
  ├── Deserialize to typed event
  ├── Check idempotency (ProcessedEvents table)
  │     ├── Already processed → Complete message, skip
  │     └── New event → Continue
  ├── Execute handler logic
  │     ├── Success → Mark event processed, Complete message
  │     └── Transient error → Abandon message (Service Bus retries)
  │           └── After max retries → Dead-letter queue
  └── Fatal error → Log, Dead-letter
```

---

## Dead-Letter Queue Monitoring

The `DeadLetterProcessorWorker` background service:
1. Polls the dead-letter queue every 5 minutes.
2. Logs the dead-lettered message details (EventId, EventType, error reason).
3. Optionally retries if the error was transient and the retry window hasn't expired.
4. Sends an alert if dead-letter queue depth exceeds threshold.

# SmartSphere.GenAgent.TranscriptWorker — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the TranscriptWorker. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**TranscriptWorker** is an asynchronous background worker that subscribes to conversation events from `AgentRuntimeService` via Azure Service Bus and persists full conversation transcripts, generates summaries, finalizes abandoned sessions, and produces analytics data.

This is **NOT** an API service — it has no HTTP or gRPC endpoints. It is a .NET Worker Service that runs as a long-lived background process.

### Core Responsibilities

| Capability | Description |
|---|---|
| Event Subscription | Subscribe to `runtime-events` Service Bus topic and process conversation events |
| Transcript Persistence | Assemble and persist complete conversation transcripts from individual message events |
| Summary Generation | Call Azure OpenAI to generate conversation summaries after session ends |
| Session Finalization | Detect and finalize abandoned sessions (no activity for configurable timeout) |
| Analytics Data | Aggregate usage metrics per tenant/agent for reporting |
| Dead-Letter Processing | Monitor and retry dead-letter queue messages |

### Upstream Dependencies

- **AgentRuntimeService** — publishes events this worker consumes
- **Azure OpenAI** — for conversation summarization
- **Azure SQL** — durable storage for transcripts and summaries
- **Redis** — check session state, TTL-based abandonment detection

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.TranscriptWorker/
├── src/
│   ├── TranscriptWorker.Domain/             # Entities, Interfaces, Domain Logic
│   ├── TranscriptWorker.Application/        # Event Handlers, Summarization, DTOs
│   ├── TranscriptWorker.Infrastructure/     # EF Core, Service Bus Processor, OpenAI Client
│   └── TranscriptWorker.Worker/             # Worker entry point, DI, Background Services
├── tests/
│   ├── TranscriptWorker.UnitTests/
│   └── TranscriptWorker.IntegrationTests/
├── Dockerfile
├── deployment.yaml
└── TranscriptWorker.sln
```

### Key Patterns

- **Event-Driven Architecture** — All processing is triggered by Service Bus messages.
- **Idempotent Handlers** — Every event handler is idempotent (safe to replay). Uses `EventId` for deduplication.
- **Saga Pattern (lightweight)** — Transcript assembly tracks conversation state across multiple events to build a complete transcript.
- **Repository Pattern** — Abstracted data access behind `ITranscriptRepository`, `ISummaryRepository`.
- **Strategy Pattern** — Pluggable summarization strategies (LLM-based, extractive, or disabled).
- **Retry with Dead-Letter** — Failed messages are retried with exponential backoff; after max retries, moved to dead-letter queue.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| Host | Worker Service (`Microsoft.Extensions.Hosting`) | 10.0 |
| ORM | Entity Framework Core | 10.0 |
| Database | Azure SQL / SQL Server | 2022 |
| Messaging | Azure.Messaging.ServiceBus | 7.18.x |
| Caching | StackExchange.Redis | 2.8.x |
| AI Client | Azure.AI.OpenAI | 2.1.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Testing | Testcontainers | 4.2.x |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Messaging | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Data | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Security | latest |

---

## 4. Inter-Service Communication

### Communication Map

| Direction | Protocol | Details |
|---|---|---|
| AgentRuntimeService → TranscriptWorker | Azure Service Bus | See [`EVENTS.md`](./EVENTS.md) for subscribed events |
| TranscriptWorker → Azure OpenAI | HTTP (SDK) | For conversation summarization |
| TranscriptWorker → Redis | TCP | Check session state for abandonment detection |
| TranscriptWorker → Azure SQL | TCP | Persist transcripts, summaries, analytics |

### Companion File Reference

| File | Contents |
|---|---|
| [`EVENTS.md`](./EVENTS.md) | Service Bus subscription config, events consumed, handler logic |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Full SQL schema for transcripts, summaries, analytics tables |

### Communication Flow

```
AgentRuntimeService
  └── Publishes events to Service Bus topic: runtime-events
        └── TranscriptWorker subscription: transcript-worker-sub
              ├── ConversationStarted → Create Transcript record
              ├── MessageProcessed → Append TranscriptMessage
              ├── ToolExecuted → Append tool call record
              ├── AgentHandoff → Record handoff in transcript
              ├── ConversationEnded → Finalize transcript + generate summary
              └── ConversationAbandoned → Finalize + flag as abandoned

AbandonmentDetector (BackgroundService)
  └── Every 60 seconds: scan Redis for sessions inactive > 30 min
        └── Publish ConversationAbandoned event → trigger finalization
```

---

## 5. Authentication & Authorization

This worker has no external-facing API. Authentication is only needed for:

- **Azure Service Bus** — Managed Identity or connection string from Key Vault.
- **Azure SQL** — Connection string from Key Vault.
- **Azure OpenAI** — API key from Key Vault or Managed Identity.
- **Redis** — Connection string from Key Vault.

No JWT/OAuth, no API keys, no user-facing auth.

---

## 6. Database Schema

> Full database schema, entity definitions, indexes, and migration strategy are documented in [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md).

### Summary

| Table | Purpose |
|---|---|
| `Transcripts` | One record per conversation session — metadata, status, total cost |
| `TranscriptMessages` | Individual messages within a transcript (user, assistant, tool, system) |
| `ConversationSummaries` | LLM-generated summaries of completed conversations |
| `AnalyticsAggregates` | Pre-computed daily/hourly usage metrics per tenant/agent |

---

## 7. Message Queues & Events

> Full event subscription config and handler logic are documented in [`EVENTS.md`](./EVENTS.md).

### Concurrency & Ordering

- **Max concurrent calls**: 10 (configurable) — multiple events processed in parallel.
- **Session-based ordering**: Events for the same `SessionId` are processed in order using Service Bus sessions. The `SessionId` message property ensures FIFO per conversation.
- **Prefetch count**: 20 — reduces latency for batch processing.

### Retry Policy

```csharp
var processorOptions = new ServiceBusProcessorOptions
{
    MaxConcurrentCalls = 10,
    AutoCompleteMessages = false,  // Manual complete after successful processing
    PrefetchCount = 20,
    MaxAutoLockRenewalDuration = TimeSpan.FromMinutes(10)
};
```

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Rate Limit |
|---|---|---|---|---|
| Azure SQL | Transcript storage | Connection string (Key Vault) | 30s | N/A |
| Redis | Session state lookup | Connection string (Key Vault) | 5s | N/A |
| Azure Service Bus | Event consumption | Managed Identity / Key Vault | N/A | N/A |
| Azure OpenAI | Conversation summarization | API key (Key Vault) | 60s | 100 req/min |
| Azure Key Vault | Secret retrieval | Managed Identity | 10s | 25 req/s |

### Summarization Integration

```csharp
public interface ISummarizationService
{
    /// <summary>
    /// Generate a concise summary of a completed conversation.
    /// Uses GPT-4o-mini for cost efficiency. Max 200 tokens output.
    /// </summary>
    Task<SummaryResult> SummarizeAsync(
        List<TranscriptMessage> messages,
        string agentName,
        CancellationToken cancellationToken);
}

public record SummaryResult(
    string Summary,          // 2-3 sentence summary
    string Intent,           // Detected user intent (e.g., "booking", "cancellation", "inquiry")
    string Sentiment,        // positive, neutral, negative
    bool Resolved,           // Whether the user's issue was resolved
    int InputTokens,
    int OutputTokens,
    decimal Cost);
```

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "ConnectionStrings": {
    "TranscriptDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "RuntimeEventsTopic": "runtime-events",
    "SubscriptionName": "transcript-worker-sub",
    "MaxConcurrentCalls": 10,
    "PrefetchCount": 20
  },
  "Summarization": {
    "Enabled": true,
    "ModelName": "gpt-4o-mini",
    "MaxTokens": 200,
    "Temperature": 0.3
  },
  "AbandonmentDetection": {
    "Enabled": true,
    "InactivityThresholdMinutes": 30,
    "ScanIntervalSeconds": 60
  },
  "Analytics": {
    "AggregationEnabled": true,
    "AggregationIntervalMinutes": 15
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore": "Warning",
      "Azure.Messaging.ServiceBus": "Warning"
    }
  }
}
```

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `AZURE_KEY_VAULT_URI` | Key Vault URI for secrets | Yes |
| `DOTNET_ENVIRONMENT` | Development, Staging, Production | Yes |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | App Insights connection | Yes |

---

## 10. Error Handling & Validation

### Event Processing Errors

```csharp
// Each event handler follows this pattern:
public async Task HandleAsync(MessageProcessedEvent @event, CancellationToken ct)
{
    try
    {
        // 1. Idempotency check — skip if EventId already processed
        if (await _repository.EventAlreadyProcessedAsync(@event.EventId, ct))
        {
            _logger.LogInformation("Duplicate event {EventId} — skipping", @event.EventId);
            return;
        }

        // 2. Process the event
        await _transcriptRepository.AppendMessageAsync(@event.SessionId, /* ... */, ct);

        // 3. Mark event as processed
        await _repository.MarkEventProcessedAsync(@event.EventId, ct);
    }
    catch (TransientException ex)
    {
        // Let Service Bus retry — don't complete the message
        _logger.LogWarning(ex, "Transient error processing event {EventId}", @event.EventId);
        throw;
    }
    catch (Exception ex)
    {
        // Log and dead-letter after max retries
        _logger.LogError(ex, "Fatal error processing event {EventId}", @event.EventId);
        throw;
    }
}
```

### Dead-Letter Handling

A separate `DeadLetterProcessor` background service monitors the dead-letter queue every 5 minutes, logs details, and optionally retries or alerts.

---

## 11. Logging & Monitoring

### Health Checks

```csharp
/// <summary>
/// Registers all TranscriptWorker health checks: SQL Server, Redis, Service Bus, and OpenAI connectivity.
/// Call this once via builder.Services.AddTranscriptWorkerHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddTranscriptWorkerHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("TranscriptDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "runtime-events",
                name: "servicebus",
                tags: ["messaging", "ready"]);

        return services;
    }
}
```

> **Note:** Worker services expose health checks via a lightweight Kestrel HTTP endpoint on a separate port (e.g., `:8081/health/ready`).

### Structured Logging

```csharp
Log.Information("Transcript message appended: Session={SessionId}, Index={MessageIndex}, Cost={Cost}",
    sessionId, messageIndex, cost);
Log.Information("Conversation summarized: Session={SessionId}, Intent={Intent}, Sentiment={Sentiment}",
    sessionId, summary.Intent, summary.Sentiment);
Log.Warning("Abandoned session detected: Session={SessionId}, LastActivity={LastActivity}",
    sessionId, lastActivityAt);
```

### Dashboard Alerts

- Dead-letter queue depth > 50 → Alert
- Event processing lag > 5 minutes → Alert
- Summarization failure rate > 10% → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Throughput Tuning

- **MaxConcurrentCalls = 10**: Allows parallel processing of 10 events. Increase for higher throughput; monitor DB connection pool.
- **PrefetchCount = 20**: Pre-fetches events to reduce round trips to Service Bus.
- **Batch inserts**: When processing bursts, buffer `TranscriptMessage` inserts and flush in batches of 50.

### Session-Based Processing

Service Bus sessions (`SessionId`) ensure events for the same conversation are processed in order while allowing parallelism across different conversations.

### Summarization Optimization

- Summarization uses `gpt-4o-mini` (cheapest model) with `MaxTokens = 200`.
- Summarization is fire-and-forget after transcript finalization — does not block event processing.
- Failed summarizations are retried 3 times with exponential backoff, then logged and skipped.

### Scaling

- Deploy multiple worker instances. Service Bus sessions distribute conversations across instances automatically.
- Each instance claims exclusive sessions, preventing duplicate processing.

---

## 13. Security Best Practices

1. **No secrets in config** — All connection strings from Azure Key Vault.
2. **No PII in logs** — User messages are logged as previews only (first 50 chars). Full content only in the database.
3. **Managed Identity** — Prefer Azure Managed Identity for Service Bus and Key Vault access.
4. **Encryption at rest** — Azure SQL TDE enabled for transcript data.
5. **Event idempotency** — Every handler checks for duplicate `EventId` before processing.
6. **Dead-letter monitoring** — Alert on dead-letter queue growth; never silently drop messages.

---

## 14. Testing Strategy

### Unit Tests (TranscriptWorker.UnitTests)

- Test each event handler in isolation.
- Test idempotency logic (duplicate event detection).
- Test transcript assembly (multiple events → complete transcript).
- Test summarization prompt construction.
- Mock: `ITranscriptRepository`, `ISummarizationService`, `ICacheService`.

```csharp
[Fact]
public async Task HandleMessageProcessed_DuplicateEvent_SkipsProcessing()
{
    var repository = Substitute.For<ITranscriptRepository>();
    repository.EventAlreadyProcessedAsync(Arg.Any<Guid>(), Arg.Any<CancellationToken>()).Returns(true);
    var handler = new MessageProcessedHandler(repository, _logger);

    await handler.HandleAsync(new MessageProcessedEvent { EventId = Guid.NewGuid() }, CancellationToken.None);

    await repository.DidNotReceive().AppendMessageAsync(Arg.Any<Guid>(), Arg.Any<TranscriptMessage>(), Arg.Any<CancellationToken>());
}
```

### Integration Tests (TranscriptWorker.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Test full event → transcript → summary pipeline.
- Test dead-letter handling.
- Test abandonment detection with time simulation.

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Domain | 90% |
| Application (Handlers) | 85% |
| Infrastructure | 70% |

---

## 15. Build & Deployment

### Docker

This service uses a `Dockerfile` at the project root. If you need to modify the container image, build steps, or base image — edit the `Dockerfile` directly.

### Kubernetes / Deployment

All deployment manifests live in `deployment.yaml`. The TranscriptWorker runs as a **Deployment** (not a Job) with `replicas: 2` for high availability.

### CI/CD Pipeline Steps

1. **Build** → `dotnet build`
2. **Test** → `dotnet test`
3. **Code Quality** → SonarQube / CodeQL scan
4. **Docker Build** → Build and push to ACR
5. **Deploy** → Helm chart upgrade to AKS via `deployment.yaml`

---

## 16. Code Standards

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Namespace | `SmartSphere.GenAgent.TranscriptWorker.{Layer}` | `SmartSphere.GenAgent.TranscriptWorker.Domain` |
| Entity | PascalCase, singular | `Transcript`, `TranscriptMessage` |
| Interface | `I` prefix | `ITranscriptRepository` |
| Event Handler | `{EventName}Handler` | `MessageProcessedHandler` |
| Background Service | `{Purpose}Worker` | `AbandonmentDetectorWorker` |

### Project Structure

```
TranscriptWorker.Application/
├── EventHandlers/
│   ├── ConversationStartedHandler.cs
│   ├── MessageProcessedHandler.cs
│   ├── ToolExecutedHandler.cs
│   ├── AgentHandoffHandler.cs
│   ├── ConversationEndedHandler.cs
│   └── ConversationAbandonedHandler.cs
├── Summarization/
│   ├── ISummarizationService.cs
│   └── OpenAISummarizationService.cs
├── Analytics/
│   ├── IAnalyticsAggregator.cs
│   └── UsageAggregator.cs
└── DTOs/
    ├── TranscriptDto.cs
    └── SummaryDto.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| Events not being processed | Subscription filter mismatch or SB connection lost | Verify subscription exists with correct filters; check SB connection |
| Duplicate transcript entries | Idempotency check disabled or EventId collision | Ensure `EventAlreadyProcessedAsync` is called; check for GUID collisions |
| Summaries not generated | OpenAI API key expired or model unavailable | Check Key Vault secret; verify model deployment in Azure OpenAI |
| Dead-letter queue growing | Persistent processing errors | Read DLQ messages for error details; check DB connectivity |
| Session ordering broken | Service Bus sessions not configured | Ensure `RequiresSession = true` on subscription |
| Worker not starting | Missing config or DI registration error | Check logs at startup; verify all required config keys present |
| High memory usage | Large conversation transcripts buffered | Check batch sizes; ensure messages are committed after each batch |

---

## 18. Notes for AI Agents

### When generating code for TranscriptWorker:

1. **Always check idempotency** — Every event handler must check `EventAlreadyProcessedAsync` before doing work.
2. **No HTTP/gRPC endpoints** — This is a Worker Service. Do not add API controllers or gRPC services.
3. **Use `CancellationToken`** — Pass it through every async method. Respect cancellation for graceful shutdown.
4. **Service Bus sessions** — Use `SessionId` property for ordered processing per conversation.
5. **Auto-complete = false** — Always manually complete messages after successful processing. Abandon on transient errors.
6. **Fire-and-forget summarization** — Summarization runs after transcript finalization but does not block event processing.
7. **Batch DB writes** — For high throughput, buffer `TranscriptMessage` inserts and flush in batches.
8. **Log event IDs** — Always include `EventId`, `SessionId`, and `CorrelationId` in log messages.
9. **Soft error handling** — Summarization failures should be logged and skipped, not cause event processing to fail.
10. **No direct Service Bus publishing** — This worker only consumes events. It does not publish to Service Bus.

### Common pitfalls:

- **Do NOT** use `AutoCompleteMessages = true` — You lose the ability to retry on transient errors.
- **Do NOT** store full user messages in logs — Only previews (first 50 chars).
- **Do NOT** block event processing on summarization — Run summarization asynchronously.
- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** forget graceful shutdown — Handle `StoppingToken` in all background services.

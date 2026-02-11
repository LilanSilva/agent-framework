# SmartSphere.GenAgent.Platform.Messaging — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.Messaging package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.Messaging** provides Azure Service Bus abstractions for event-driven communication between microservices in the SmartSphere.GenAgent Multi-Agent Platform. It implements the publish/subscribe pattern with integration events, an outbox pattern for reliable publishing, and dead-letter queue monitoring.

### Core Responsibilities

| Capability | Description |
|---|---|
| Integration Events | Base `IntegrationEvent` record with standard metadata |
| Event Publishing | `IEventPublisher` — publish events to Service Bus topics |
| Event Subscribing | `IEventSubscriber` — subscribe to topics with handlers |
| Outbox Pattern | Reliable event publishing with transactional outbox |
| Message Envelopes | Standardized message properties (Subject, MessageId, CorrelationId) |
| Retry Policies | Configurable exponential backoff retry for message processing |
| Dead-Letter Monitoring | Dead-letter queue handling and alerting |

### Messaging Flow

```
Service A (Publisher)
    │
    ├── Domain Event occurs → MediatR handler
    │       │
    │       ├── [Outbox Pattern] Save event to OutboxMessages table (same transaction as business data)
    │       │       │
    │       │       └── OutboxPublisherWorker picks up unsent messages → publishes to Service Bus
    │       │
    │       └── [Direct Publish] IEventPublisher.PublishAsync(event, topic)
    │               │
    │               └── Azure Service Bus Topic
    │
Service B (Subscriber)
    │
    ├── IEventSubscriber.SubscribeAsync<T>(topic, subscription, handler)
    │       │
    │       ├── Receives message from subscription
    │       ├── Deserializes to T
    │       ├── Executes handler
    │       ├── On success: completes message
    │       ├── On transient failure: retries with exponential backoff
    │       └── On permanent failure: dead-letters message
```

---

## 2. Architecture & Design Patterns

### Integration Event Pattern

Integration events are the contract between microservices. They are immutable records that describe something that happened:

```
IntegrationEvent (base)
    ├── EventId: Guid
    ├── Timestamp: DateTimeOffset
    ├── CorrelationId: string
    └── Source: string (service name)

AgentCreatedEvent : IntegrationEvent
    ├── TenantId: Guid
    ├── AgentId: Guid
    ├── AgentName: string
    └── CreatedBy: string
```

### Outbox Pattern (Reliable Publishing)

The outbox pattern ensures that domain changes and event publishing are atomic. Events are saved to a local database table in the same transaction as business data, then published asynchronously:

```
[Same Database Transaction]
    │
    ├── 1. Save business entity changes
    ├── 2. Save OutboxMessage to OutboxMessages table
    └── 3. Commit transaction

[Background Worker — OutboxPublisherWorker]
    │
    ├── Polls OutboxMessages table for unsent messages
    ├── Publishes each message to Service Bus
    ├── Marks message as published (ProcessedAt timestamp)
    └── Retries failed messages with backoff
```

### Dead-Letter Queue Strategy

Messages that fail all retry attempts are moved to the dead-letter queue:

```
Main Queue/Subscription
    │
    ├── Process message → fails
    ├── Retry 1 (1 sec delay) → fails
    ├── Retry 2 (5 sec delay) → fails
    ├── Retry 3 (30 sec delay) → fails
    │
    └── Dead-Letter Queue
            │
            ├── DeadLetterMonitor logs error with full message context
            └── Alert sent (via NotificationService or direct logging)
```

---

## 3. Complete Technology Stack

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>13</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PackageId>SmartSphere.GenAgent.Platform.Messaging</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Azure.Messaging.ServiceBus" Version="7.18.2" />
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="10.0.0" />
    <PackageReference Include="Microsoft.Extensions.Hosting.Abstractions" Version="10.0.0" />
    <PackageReference Include="System.Text.Json" Version="10.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\SmartSphere.GenAgent.Platform.Common.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Observability\SmartSphere.GenAgent.Platform.Observability.csproj" />
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| Azure.Messaging.ServiceBus | 7.18.2 | Azure Service Bus client SDK |
| Microsoft.EntityFrameworkCore | 10.0.0 | Outbox pattern persistence |
| Microsoft.Extensions.Hosting.Abstractions | 10.0.0 | `BackgroundService` for outbox worker |
| System.Text.Json | 10.0.0 | Event serialization/deserialization |
| **Platform.Common** | (project ref) | `IDomainEvent`, `Guard`, base types |
| **Platform.Observability** | (project ref) | `ICorrelationIdAccessor` for correlation propagation |

---

## 4. Public API Surface

### 4.1 IntegrationEvent Base

```csharp
/// <summary>
/// Base record for all integration events published across services.
/// </summary>
public abstract record IntegrationEvent
{
    public Guid EventId { get; init; } = Guid.NewGuid();
    public DateTimeOffset Timestamp { get; init; } = DateTimeOffset.UtcNow;
    public required string CorrelationId { get; init; }
    public required string Source { get; init; }
}

// Example concrete event
public sealed record AgentCreatedEvent : IntegrationEvent
{
    public required Guid TenantId { get; init; }
    public required Guid AgentId { get; init; }
    public required string AgentName { get; init; }
    public required string CreatedBy { get; init; }
}

public sealed record TenantQuotaExceededEvent : IntegrationEvent
{
    public required Guid TenantId { get; init; }
    public required string ResourceType { get; init; }
    public required int CurrentUsage { get; init; }
    public required int Limit { get; init; }
}
```

### 4.2 IEventPublisher

```csharp
/// <summary>
/// Publishes integration events to Azure Service Bus topics.
/// </summary>
public interface IEventPublisher
{
    /// <summary>
    /// Publishes an event to the specified topic.
    /// </summary>
    /// <typeparam name="T">Integration event type</typeparam>
    /// <param name="event">The event to publish</param>
    /// <param name="topic">Service Bus topic name</param>
    /// <param name="ct">Cancellation token</param>
    Task PublishAsync<T>(T @event, string topic, CancellationToken ct = default)
        where T : IntegrationEvent;

    /// <summary>
    /// Publishes multiple events in a batch to the specified topic.
    /// </summary>
    Task PublishBatchAsync<T>(IEnumerable<T> events, string topic, CancellationToken ct = default)
        where T : IntegrationEvent;
}
```

### 4.3 IEventSubscriber

```csharp
/// <summary>
/// Subscribes to Azure Service Bus topic subscriptions and processes events.
/// </summary>
public interface IEventSubscriber
{
    /// <summary>
    /// Subscribes to a topic subscription and processes events with the provided handler.
    /// </summary>
    /// <typeparam name="T">Integration event type</typeparam>
    /// <param name="topic">Service Bus topic name</param>
    /// <param name="subscription">Subscription name (usually the consuming service name)</param>
    /// <param name="handler">Async handler function</param>
    /// <param name="ct">Cancellation token</param>
    Task SubscribeAsync<T>(
        string topic,
        string subscription,
        Func<T, CancellationToken, Task> handler,
        CancellationToken ct = default) where T : IntegrationEvent;

    /// <summary>
    /// Unsubscribes from a topic subscription and stops processing.
    /// </summary>
    Task UnsubscribeAsync(string topic, string subscription, CancellationToken ct = default);
}
```

### 4.4 Outbox Pattern

```csharp
/// <summary>
/// Entity representing an outbox message to be published.
/// </summary>
public sealed class OutboxMessage
{
    public Guid Id { get; init; } = Guid.NewGuid();
    public required string EventType { get; init; }           // Full type name of the event
    public required string Topic { get; init; }               // Target Service Bus topic
    public required string Payload { get; init; }             // JSON-serialized event
    public required string CorrelationId { get; init; }
    public DateTimeOffset CreatedAt { get; init; } = DateTimeOffset.UtcNow;
    public DateTimeOffset? ProcessedAt { get; set; }          // Set when successfully published
    public int RetryCount { get; set; }
    public string? Error { get; set; }                        // Last error message
}

/// <summary>
/// Repository for outbox messages.
/// </summary>
public interface IOutboxRepository
{
    Task AddAsync(OutboxMessage message, CancellationToken ct = default);
    Task<IReadOnlyList<OutboxMessage>> GetUnprocessedAsync(int batchSize, CancellationToken ct = default);
    Task MarkAsProcessedAsync(Guid messageId, CancellationToken ct = default);
    Task MarkAsFailedAsync(Guid messageId, string error, CancellationToken ct = default);
    Task<int> CleanupProcessedAsync(TimeSpan olderThan, CancellationToken ct = default);
}

/// <summary>
/// Helper to save an event to the outbox in the same transaction as business data.
/// </summary>
public interface IOutboxWriter
{
    /// <summary>
    /// Adds an integration event to the outbox. Must be called within the same
    /// DbContext transaction as the business operation.
    /// </summary>
    Task WriteAsync<T>(T @event, string topic, CancellationToken ct = default)
        where T : IntegrationEvent;
}

/// <summary>
/// Background worker that polls the outbox and publishes pending messages.
/// </summary>
public abstract class OutboxPublisherWorker : BackgroundService
{
    // Polls every N seconds for unprocessed outbox messages
    // Publishes each to Service Bus via IEventPublisher
    // Marks as processed on success, increments retry on failure
    // Configurable batch size, poll interval, max retries
    protected override async Task ExecuteAsync(CancellationToken stoppingToken);
}
```

### 4.5 Messaging Configuration

```csharp
public sealed class MessagingOptions
{
    /// <summary>Azure Service Bus connection string (or Key Vault reference).</summary>
    public required string ConnectionString { get; set; }

    /// <summary>Retry policy configuration.</summary>
    public RetryPolicyOptions Retry { get; set; } = new();

    /// <summary>Outbox worker configuration.</summary>
    public OutboxOptions Outbox { get; set; } = new();
}

public sealed class RetryPolicyOptions
{
    public int MaxRetries { get; set; } = 3;
    public TimeSpan InitialDelay { get; set; } = TimeSpan.FromSeconds(1);
    public TimeSpan MaxDelay { get; set; } = TimeSpan.FromSeconds(30);
    public double BackoffMultiplier { get; set; } = 5.0;
}

public sealed class OutboxOptions
{
    public int BatchSize { get; set; } = 50;
    public TimeSpan PollInterval { get; set; } = TimeSpan.FromSeconds(5);
    public int MaxRetries { get; set; } = 5;
    public TimeSpan CleanupOlderThan { get; set; } = TimeSpan.FromDays(7);
}
```

### 4.6 Topic Constants

```csharp
public static class Topics
{
    public const string TenantEvents = "tenant-events";
    public const string AgentEvents = "agent-events";
    public const string SkillEvents = "skill-events";
    public const string RuntimeEvents = "runtime-events";
    public const string ModelRouterEvents = "model-router-events";
    public const string KnowledgeBaseEvents = "knowledge-base-events";
    public const string NotificationEvents = "notification-events";
    public const string SchedulerEvents = "scheduler-events";
}
```

### 4.7 Extension Methods

```csharp
public static class MessagingServiceCollectionExtensions
{
    /// <summary>
    /// Registers Azure Service Bus messaging: IEventPublisher, IEventSubscriber,
    /// ServiceBusClient, and retry policies.
    /// </summary>
    public static IServiceCollection AddPlatformMessaging(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.Configure<MessagingOptions>(configuration.GetSection("Messaging"));

        services.AddSingleton(sp =>
        {
            var options = sp.GetRequiredService<IOptions<MessagingOptions>>().Value;
            return new ServiceBusClient(options.ConnectionString);
        });

        services.AddSingleton<IEventPublisher, ServiceBusEventPublisher>();
        services.AddSingleton<IEventSubscriber, ServiceBusEventSubscriber>();

        return services;
    }

    /// <summary>
    /// Registers the outbox pattern: IOutboxWriter, IOutboxRepository,
    /// and the OutboxPublisherWorker background service.
    /// </summary>
    public static IServiceCollection AddOutboxPublisher<TWorker>(
        this IServiceCollection services)
        where TWorker : OutboxPublisherWorker
    {
        services.AddScoped<IOutboxWriter, OutboxWriter>();
        services.AddScoped<IOutboxRepository, OutboxRepository>();
        services.AddHostedService<TWorker>();
        return services;
    }
}
```

---

## 5. Configuration & Registration

### Service Registration

```csharp
// Program.cs of consuming service
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddPlatformMessaging(builder.Configuration);
builder.Services.AddOutboxPublisher<AgentServiceOutboxWorker>(); // if using outbox
```

### Configuration (appsettings.json)

```json
{
  "Messaging": {
    "ConnectionString": "Endpoint=sb://smartsphere-genagent.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=...",
    "Retry": {
      "MaxRetries": 3,
      "InitialDelay": "00:00:01",
      "MaxDelay": "00:00:30",
      "BackoffMultiplier": 5.0
    },
    "Outbox": {
      "BatchSize": 50,
      "PollInterval": "00:00:05",
      "MaxRetries": 5,
      "CleanupOlderThan": "7.00:00:00"
    }
  }
}
```

### Outbox Table (EF Core migration in each service)

```sql
CREATE TABLE [dbo].[OutboxMessages] (
    [Id]            UNIQUEIDENTIFIER NOT NULL DEFAULT NEWSEQUENTIALID(),
    [EventType]     NVARCHAR(512)    NOT NULL,
    [Topic]         NVARCHAR(256)    NOT NULL,
    [Payload]       NVARCHAR(MAX)    NOT NULL,
    [CorrelationId] NVARCHAR(128)    NOT NULL,
    [CreatedAt]     DATETIMEOFFSET   NOT NULL,
    [ProcessedAt]   DATETIMEOFFSET   NULL,
    [RetryCount]    INT              NOT NULL DEFAULT 0,
    [Error]         NVARCHAR(MAX)    NULL,
    CONSTRAINT [PK_OutboxMessages] PRIMARY KEY CLUSTERED ([Id])
);

CREATE INDEX [IX_OutboxMessages_ProcessedAt] ON [dbo].[OutboxMessages] ([ProcessedAt]) WHERE [ProcessedAt] IS NULL;
```

---

## 6. Usage Examples

### 6.1 Publishing an Integration Event (Direct)

```csharp
public class AgentCommandHandler(
    IEventPublisher eventPublisher,
    ICorrelationIdAccessor correlationAccessor) : IRequestHandler<CreateAgentCommand, Result<AgentResponse>>
{
    public async Task<Result<AgentResponse>> Handle(CreateAgentCommand request, CancellationToken ct)
    {
        // ... create agent ...

        await eventPublisher.PublishAsync(
            new AgentCreatedEvent
            {
                TenantId = request.TenantId,
                AgentId = agent.Id,
                AgentName = agent.Name,
                CreatedBy = request.UserId,
                CorrelationId = correlationAccessor.CorrelationId ?? Guid.NewGuid().ToString(),
                Source = ServiceNames.AgentService
            },
            Topics.AgentEvents,
            ct);

        return Result<AgentResponse>.Success(agent.ToResponse());
    }
}
```

### 6.2 Publishing via Outbox Pattern (Reliable)

```csharp
public class AgentCommandHandler(
    IRepository<Agent> repository,
    IUnitOfWork unitOfWork,
    IOutboxWriter outboxWriter) : IRequestHandler<CreateAgentCommand, Result<AgentResponse>>
{
    public async Task<Result<AgentResponse>> Handle(CreateAgentCommand request, CancellationToken ct)
    {
        var agent = new Agent(request.Name, request.TenantId, request.Description);
        repository.Add(agent);

        // Write event to outbox in the SAME transaction as business data
        await outboxWriter.WriteAsync(
            new AgentCreatedEvent
            {
                TenantId = request.TenantId,
                AgentId = agent.Id,
                AgentName = agent.Name,
                CreatedBy = request.UserId,
                CorrelationId = correlationAccessor.CorrelationId!,
                Source = ServiceNames.AgentService
            },
            Topics.AgentEvents,
            ct);

        await unitOfWork.SaveChangesAsync(ct); // both agent + outbox in same transaction
        return Result<AgentResponse>.Success(agent.ToResponse());
    }
}
```

### 6.3 Subscribing to Events

```csharp
public class RuntimeEventSubscriptionService(
    IEventSubscriber eventSubscriber,
    ILogger<RuntimeEventSubscriptionService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await eventSubscriber.SubscribeAsync<AgentCreatedEvent>(
            Topics.AgentEvents,
            "runtime-service",
            async (agentCreatedEvent, ct) =>
            {
                logger.LogInformation(
                    "Agent {AgentId} created for tenant {TenantId}. Warming agent cache...",
                    agentCreatedEvent.AgentId,
                    agentCreatedEvent.TenantId);

                // Handle the event — warm cache, update local state, etc.
                await WarmAgentCacheAsync(agentCreatedEvent.AgentId, ct);
            },
            stoppingToken);
    }
}
```

### 6.4 Implementing a Custom Outbox Worker

```csharp
public sealed class AgentServiceOutboxWorker(
    IServiceScopeFactory scopeFactory,
    IEventPublisher eventPublisher,
    IOptions<MessagingOptions> options,
    ILogger<AgentServiceOutboxWorker> logger)
    : OutboxPublisherWorker(scopeFactory, eventPublisher, options, logger)
{
    // Base class handles all polling, publishing, retry, and cleanup logic.
    // Override only if you need custom behavior.
}
```

### 6.5 Batch Publishing

```csharp
// Publish multiple events in a single Service Bus batch
var events = agents.Select(a => new AgentCreatedEvent
{
    TenantId = tenantId,
    AgentId = a.Id,
    AgentName = a.Name,
    CreatedBy = userId,
    CorrelationId = correlationId,
    Source = ServiceNames.AgentService
});

await eventPublisher.PublishBatchAsync(events, Topics.AgentEvents, ct);
```

---

## 7. Integration with Other Platform Packages

| Package | Integration |
|---|---|
| **Platform.Common** | Uses `IDomainEvent` as inspiration for `IntegrationEvent`, `Guard` clauses, `ServiceNames` |
| **Platform.Observability** | Uses `ICorrelationIdAccessor` to propagate correlation IDs in messages |
| **Platform.Security** | N/A — messages carry their own identity context (TenantId, UserId in event payload) |
| **Platform.AuditLog** | N/A — audit and messaging are independent concerns |
| **Platform.CostTracking** | Cost events can be published for async processing |
| **Platform.Data** | Outbox pattern uses EF Core `DbContext` for transactional outbox writes |
| **Platform.gRPC** | N/A — messaging is an alternative to gRPC for async communication |

### Dependency Direction

```
Platform.Common + Platform.Observability
    ↑
Platform.Messaging  (depends on Common, Observability)
    ↑
All services that publish or subscribe to events
```

---

## 8. Error Handling

### Publishing Errors

| Scenario | Behavior |
|---|---|
| Service Bus unavailable | Throws `ServiceBusException` — caller must handle (or use outbox) |
| Message too large (>256 KB) | Throws `ServiceBusException` — log error, do not retry |
| Serialization failure | Throws `JsonException` — programmer error, fix event structure |

### Subscribing Errors

| Scenario | Behavior |
|---|---|
| Handler throws transient exception | Retry with exponential backoff (configurable) |
| Handler throws permanent exception | Dead-letter the message after max retries |
| Deserialization failure | Dead-letter immediately (message format mismatch) |
| Connection lost | Auto-reconnect via `ServiceBusProcessor` built-in retry |

### Outbox Errors

| Scenario | Behavior |
|---|---|
| Publish to Service Bus fails | Increment `RetryCount`, set `Error`, retry on next poll |
| Max retries exceeded | Log critical error, stop retrying (manual intervention required) |
| Database unavailable | Worker logs error, waits for next poll interval |

### Dead-Letter Queue Monitoring

```csharp
// Dead-letter messages include:
// - DeadLetterReason: why the message was dead-lettered
// - DeadLetterErrorDescription: exception message
// - Original message properties and body
// The DeadLetterMonitor logs all dead-lettered messages at Error level
```

---

## 9. Testing Strategy

### 9.1 Testing Event Publishing

```csharp
[Fact]
public async Task PublishAsync_ShouldSendToCorrectTopic()
{
    var mockSender = new Mock<ServiceBusSender>();
    var publisher = new ServiceBusEventPublisher(mockClient.Object, options, logger);

    var @event = new AgentCreatedEvent
    {
        TenantId = Guid.NewGuid(),
        AgentId = Guid.NewGuid(),
        AgentName = "Test Agent",
        CreatedBy = "user-1",
        CorrelationId = "corr-123",
        Source = "agent-service"
    };

    await publisher.PublishAsync(@event, Topics.AgentEvents);

    mockSender.Verify(s => s.SendMessageAsync(
        It.Is<ServiceBusMessage>(m =>
            m.Subject == nameof(AgentCreatedEvent) &&
            m.CorrelationId == "corr-123"),
        It.IsAny<CancellationToken>()), Times.Once);
}
```

### 9.2 Testing Event Subscribing

```csharp
[Fact]
public async Task SubscribeAsync_ShouldInvokeHandler()
{
    var handlerInvoked = false;
    var subscriber = CreateTestSubscriber();

    await subscriber.SubscribeAsync<AgentCreatedEvent>(
        Topics.AgentEvents,
        "test-subscription",
        async (evt, ct) =>
        {
            handlerInvoked = true;
            evt.AgentName.Should().Be("Test Agent");
        });

    // Simulate message arrival
    await SimulateMessage(new AgentCreatedEvent { /* ... */ });

    handlerInvoked.Should().BeTrue();
}
```

### 9.3 Testing Outbox Pattern

```csharp
[Fact]
public async Task OutboxWriter_ShouldPersistMessage()
{
    var dbContext = CreateInMemoryDbContext();
    var writer = new OutboxWriter(dbContext, correlationAccessor);

    await writer.WriteAsync(
        new AgentCreatedEvent { /* ... */ },
        Topics.AgentEvents);
    await dbContext.SaveChangesAsync();

    var messages = await dbContext.Set<OutboxMessage>().ToListAsync();
    messages.Should().HaveCount(1);
    messages[0].ProcessedAt.Should().BeNull();
    messages[0].Topic.Should().Be(Topics.AgentEvents);
}
```

### 9.4 In-Memory Event Publisher for Integration Tests

```csharp
public sealed class InMemoryEventPublisher : IEventPublisher
{
    private readonly List<(IntegrationEvent Event, string Topic)> _published = [];
    public IReadOnlyList<(IntegrationEvent Event, string Topic)> PublishedEvents => _published;

    public Task PublishAsync<T>(T @event, string topic, CancellationToken ct = default)
        where T : IntegrationEvent
    {
        _published.Add((@event, topic));
        return Task.CompletedTask;
    }

    public Task PublishBatchAsync<T>(IEnumerable<T> events, string topic, CancellationToken ct = default)
        where T : IntegrationEvent
    {
        _published.AddRange(events.Select(e => ((IntegrationEvent)e, topic)));
        return Task.CompletedTask;
    }

    public void AssertPublished<T>(string topic) where T : IntegrationEvent =>
        _published.Should().Contain(x => x.Event is T && x.Topic == topic);
}
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.Messaging</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Azure Service Bus messaging abstractions for SmartSphere.GenAgent</Description>
  <PackageTags>smartsphere;genagent;messaging;servicebus;events;outbox</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Bug fix in retry logic | Patch | 1.0.0 → 1.0.1 |
| New Topic constant, new helper method | Minor | 1.0.1 → 1.1.0 |
| Breaking change to IEventPublisher | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
dotnet pack src/packages/SmartSphere.GenAgent.Platform.Messaging -c Release -o ./artifacts
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.Messaging.*.nupkg --source "SmartSphereFeed"
```

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.Messaging/
├── Configuration/
│   ├── MessagingOptions.cs
│   ├── OutboxOptions.cs
│   └── RetryPolicyOptions.cs
├── Constants/
│   └── Topics.cs
├── Events/
│   └── IntegrationEvent.cs
├── Interfaces/
│   ├── IEventPublisher.cs
│   ├── IEventSubscriber.cs
│   ├── IOutboxRepository.cs
│   └── IOutboxWriter.cs
├── Outbox/
│   ├── OutboxMessage.cs
│   ├── OutboxMessageEntityConfiguration.cs
│   ├── OutboxPublisherWorker.cs
│   ├── OutboxRepository.cs
│   └── OutboxWriter.cs
├── Publishers/
│   └── ServiceBusEventPublisher.cs
├── Subscribers/
│   └── ServiceBusEventSubscriber.cs
└── MessagingServiceCollectionExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Events | `*Event` | `AgentCreatedEvent`, `TenantQuotaExceededEvent` |
| Interfaces | `I` prefix | `IEventPublisher`, `IOutboxWriter` |
| Workers | `*Worker` | `OutboxPublisherWorker` |
| Topics | `kebab-case` constants | `Topics.AgentEvents = "agent-events"` |

### Coding Rules

- Integration events are **immutable records** — never modify after creation.
- Topic names use `kebab-case` strings.
- Subscription names match the consuming service name (e.g., `"runtime-service"`).
- All events include `CorrelationId` and `Source` — never omit them.
- Use the outbox pattern for any event that must be published reliably.
- Direct publishing (`IEventPublisher.PublishAsync`) is acceptable for fire-and-forget notifications.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Integration event contract** — `IntegrationEvent` is a cross-service contract. Changes to base properties affect all services. Add new optional properties; never remove or rename existing ones.
2. **Outbox reliability** — the outbox pattern ensures at-least-once delivery. The `OutboxPublisherWorker` must be idempotent-safe (subscribers should handle duplicate events).
3. **Serialization** — events are serialized as JSON. Ensure all event properties are serializable. Use `System.Text.Json` attributes if needed.
4. **Dead-letter queue** — dead-lettered messages require manual investigation. Ensure error details are included in the dead-letter reason.

### When Using This Package from a Service

1. **Call `AddPlatformMessaging(configuration)` in Program.cs**.
2. **Call `AddOutboxPublisher<TWorker>()`** if the service publishes events that must be reliable.
3. **Define events as sealed records** extending `IntegrationEvent`.
4. **Use `IOutboxWriter`** for transactional event publishing (same DB transaction).
5. **Use `IEventPublisher`** for fire-and-forget notifications.
6. **Create a `BackgroundService`** that calls `IEventSubscriber.SubscribeAsync` for each subscription.
7. **Include `OutboxMessages`** in your EF Core DbContext if using the outbox pattern.

### Common Mistakes to Avoid

- Do NOT publish events outside a transaction without using the outbox — you risk lost events.
- Do NOT mutate integration events after creation — they are immutable records.
- Do NOT use the same subscription name for different services — each service gets its own subscription.
- Do NOT forget to include `CorrelationId` and `Source` in events.
- Do NOT handle dead-letter messages automatically — they require manual investigation.
- Do NOT subscribe to events in the request pipeline — use `BackgroundService`.

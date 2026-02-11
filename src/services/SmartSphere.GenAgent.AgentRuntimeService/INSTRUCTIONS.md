# SmartSphere.GenAgent.AgentRuntimeService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the AgentRuntimeService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**AgentRuntimeService** is the core orchestration engine — the **BRAIN** of the SmartSphere.GenAgent Multi-Agent Platform. It receives normalized requests from ChannelGatewayService, resolves the appropriate agent configuration, manages conversation sessions, invokes LLMs, executes tool calls, and coordinates multi-agent workflows.

### Core Responsibilities

| Capability | Description |
|---|---|
| Request Processing | Receive normalized `ChannelRequest` from ChannelGatewayService via gRPC and orchestrate the full agent response cycle |
| Agent Resolution | Load agent configuration (system prompt, skills, model, temperature) via gRPC call to `AgentCatalogService.GetAgentConfig` |
| Skill Loading | Load skill metadata (available tools, API schemas) via gRPC call to `SkillRegistryService.GetSkillsForAgent` |
| LLM Invocation | Call Azure OpenAI with agent's system prompt, conversation history, and available tools. Uses Microsoft.Extensions.AI or Semantic Kernel for orchestration |
| Tool Execution | Execute tool calls returned by the LLM — either directly (Phase 1) or via `ToolExecutionService` (Phase 2) |
| RAG Search | Call `KnowledgeService.Search` for retrieval-augmented generation when the agent has knowledge bases configured |
| Session Management | Create, load, and persist conversation sessions in Redis (short-term) and SQL (durable) |
| Multi-Agent Coordination | Support agent hand-off workflows (e.g., FAQ agent → Booking agent) based on LLM routing decisions |
| Cost Calculation | Calculate total request cost (input tokens + output tokens + tool execution costs) and report via `TenantService.RecordUsage` gRPC |
| Event Publishing | Publish conversation events (`ConversationStarted`, `MessageProcessed`, `ConversationEnded`, `AgentHandoff`) to Azure Service Bus |
| Audit Logging | Every agent invocation and tool execution is audit-logged via `Platform.AuditLog` |

### Consumers / Callers

- **ChannelGatewayService** — Calls `ProcessRequest` / `ProcessRequestStream` gRPC to initiate agent processing
- **TranscriptWorker** — Subscribes to conversation events for transcript persistence and summarization
- **AdminPortal** — Subscribes to events for real-time dashboards (via SignalR)

---

## 2. Architecture & Design Patterns

### Clean Architecture Layers

```
SmartSphere.GenAgent.AgentRuntimeService/
├── src/
│   ├── AgentRuntime.Domain/             # Entities, Value Objects, Domain Events, Interfaces
│   ├── AgentRuntime.Application/        # Orchestration handlers, AI pipeline, DTOs
│   ├── AgentRuntime.Infrastructure/     # EF Core, Redis, gRPC clients, Azure OpenAI, Service Bus
│   ├── AgentRuntime.API/               # gRPC service implementation, middleware, Program.cs
│   └── AgentRuntime.Contracts/         # Shared Protobuf definitions, event contracts
├── tests/
│   ├── AgentRuntime.UnitTests/
│   ├── AgentRuntime.IntegrationTests/
│   └── AgentRuntime.ContractTests/
├── Dockerfile
├── deployment.yaml
└── AgentRuntimeService.sln
```

### Key Patterns

- **Orchestrator Pattern** — `AgentOrchestrator` coordinates the full request lifecycle: session → agent config → LLM → tool execution → response → cost → events.
- **Strategy Pattern** — `IAgentExecutionStrategy` allows different execution modes (single-turn, multi-turn, streaming, multi-agent).
- **Chain of Responsibility** — Pre-processing and post-processing middleware (content filtering, PII detection, response formatting).
- **Repository Pattern** — `ISessionRepository` abstracts session persistence (Redis + SQL dual-write).
- **Unit of Work** — EF Core `DbContext` for durable session/message persistence.
- **Outbox Pattern** — Conversation events are persisted to `OutboxMessages` in the same transaction as session updates, then published by a background worker.
- **Result Pattern** — All orchestration steps return `Result<T>` to avoid exceptions for expected failures.
- **Observer Pattern** — `ICostTracker` observes LLM calls and tool executions to accumulate request cost.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| API Framework | ASP.NET Core (gRPC) | 10.0 |
| AI Orchestration | Microsoft.Extensions.AI | 9.5.x |
| AI Orchestration (alt) | Microsoft.SemanticKernel | 1.30.x |
| LLM Client | Azure.AI.OpenAI | 2.1.x |
| ORM | Entity Framework Core | 10.0 |
| Database | Azure SQL / SQL Server | 2022 |
| Session Cache | StackExchange.Redis | 2.8.x |
| Messaging | Azure.Messaging.ServiceBus | 7.18.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| Mediator | MediatR | 12.4.x |
| Validation | FluentValidation | 11.10.x |
| Mapping | Mapster | 7.4.x |
| gRPC Server | Grpc.AspNetCore | 2.67.x |
| gRPC Client | Grpc.Net.Client | 2.67.x |
| Resilience | Microsoft.Extensions.Http.Resilience (Polly) | 9.0.x |
| Health Checks | AspNetCore.HealthChecks.SqlServer | 8.0.x |
| Health Checks | AspNetCore.HealthChecks.Redis | 8.0.x |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Testing | Testcontainers | 4.2.x |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.AuditLog | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.CostTracking | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Security | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Messaging | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Data | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.gRPC | latest |

---

## 4. Inter-Service Communication

### Communication Map

| Direction | Protocol | Details |
|---|---|---|
| ChannelGatewayService → AgentRuntimeService | gRPC (server) | See [`GRPC_API.md`](./GRPC_API.md) for exposed gRPC endpoints |
| AgentRuntimeService → AgentCatalogService | gRPC (client) | `GetAgentConfig`, `GetAgentsByTenant` |
| AgentRuntimeService → SkillRegistryService | gRPC (client) | `GetSkillsForAgent`, `GetSkillById` |
| AgentRuntimeService → KnowledgeService | gRPC (client) | `Search` (RAG queries) |
| AgentRuntimeService → TenantService | gRPC (client) | `RecordUsage`, `GetTenantContext` |
| AgentRuntimeService → ToolExecutionService | gRPC (client) | `ExecuteTool` (Phase 2) |
| AgentRuntimeService → ModelGatewayService | gRPC (client) | `Complete`, `CompleteStream` (Phase 2) |
| AgentRuntimeService → Azure OpenAI | HTTPS | Direct LLM calls (Phase 1, before ModelGateway) |
| AgentRuntimeService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas |

### Companion File Reference

| File | Contents |
|---|---|
| [`GRPC_API.md`](./GRPC_API.md) | Exposed gRPC service definitions (`ProcessRequest`, `ProcessRequestStream`) |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic config, conversation event contracts, outbox pattern |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Sessions, Messages, OutboxMessages tables, indexes, migration strategy |

### Communication Flow Summary

```
ChannelGatewayService ──gRPC──► AgentRuntimeService
                                     │
                                     ├──gRPC──► AgentCatalogService (GetAgentConfig)
                                     ├──gRPC──► SkillRegistryService (GetSkillsForAgent)
                                     ├──gRPC──► KnowledgeService (Search — RAG)
                                     │
                                     ├──HTTPS──► Azure OpenAI (ChatCompletion)
                                     │           ║ Phase 2: via ModelGatewayService gRPC
                                     │
                                     ├──gRPC──► ToolExecutionService (Phase 2)
                                     │           ║ Phase 1: direct HTTP calls
                                     │
                                     ├──gRPC──► TenantService (RecordUsage)
                                     │
                                     ├──Redis──► Session cache (read/write)
                                     ├──SQL──► Durable sessions + messages
                                     │
                                     └──Service Bus──► runtime-events topic
                                                        └── TranscriptWorker (subscriber)
```

---

## 5. Authentication & Authorization

### gRPC API (ChannelGateway → AgentRuntimeService)

- **mTLS** for service-to-service transport-level authentication.
- **API key** passed via gRPC metadata as a secondary check.
- `Platform.Security` provides the `ServiceAuthInterceptor`.

```csharp
// gRPC server auth configuration
services.AddGrpc(options =>
{
    options.Interceptors.Add<ServiceAuthInterceptor>();
    options.Interceptors.Add<CorrelationIdInterceptor>();
    options.MaxReceiveMessageSize = 4 * 1024 * 1024; // 4MB for large conversation histories
});
```

### gRPC Clients (AgentRuntime → Admin Services)

- **mTLS** + **API key** for all outbound gRPC calls.
- Each client is registered via `AddGrpcClient<T>` with `ServiceAuthCallCredentials`.

### Azure OpenAI

- **API key** stored in Azure Key Vault, injected at startup.
- Alternatively, **Managed Identity** with Azure AD token for Azure OpenAI.

```csharp
// Azure OpenAI client configuration
builder.Services.AddSingleton(sp =>
{
    var config = sp.GetRequiredService<IConfiguration>();
    var credential = new AzureKeyCredential(config["AzureOpenAI:ApiKey"]!);
    return new AzureOpenAIClient(new Uri(config["AzureOpenAI:Endpoint"]!), credential);
});
```

---

## 6. Database Schema

> Full database schema, entity definitions, indexes, and migration strategy are documented in [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md).

### Summary

| Table | Purpose |
|---|---|
| `Sessions` | Conversation sessions with tenant, agent, channel, status, timestamps |
| `SessionMessages` | Individual messages within a session (user + assistant + tool calls) |
| `OutboxMessages` | Transactional outbox for reliable event publishing |

---

## 7. Message Queues & Events

> Full event contracts, C# record definitions, and Service Bus configuration are documented in [`EVENTS.md`](./EVENTS.md).

### Outbox Worker

The `OutboxPublisherWorker` (BackgroundService) polls `OutboxMessages` every 5 seconds, publishes to Service Bus, and marks as processed. On failure, it increments `RetryCount` and applies exponential backoff.

### Events Published

| Event | When |
|---|---|
| `ConversationStarted` | New session created |
| `MessageProcessed` | User message processed and agent response generated |
| `ToolExecuted` | Tool/skill was invoked during processing |
| `AgentHandoff` | Conversation handed off from one agent to another |
| `ConversationEnded` | Session ended (user disconnect, agent decision, or timeout) |

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Retry Policy |
|---|---|---|---|---|
| AgentCatalogService (gRPC) | Load agent config | mTLS + API key | 5s | 3 retries, circuit breaker |
| SkillRegistryService (gRPC) | Load skill metadata | mTLS + API key | 5s | 3 retries, circuit breaker |
| KnowledgeService (gRPC) | RAG search | mTLS + API key | 10s | 2 retries, circuit breaker |
| TenantService (gRPC) | Record usage, get context | mTLS + API key | 5s | 3 retries, circuit breaker |
| ToolExecutionService (gRPC) | Execute tools (Phase 2) | mTLS + API key | 30s | 2 retries, circuit breaker |
| ModelGatewayService (gRPC) | LLM calls (Phase 2) | mTLS + API key | 120s | 2 retries, circuit breaker |
| Azure OpenAI (HTTPS) | LLM chat completion (Phase 1) | API key / Managed Identity | 120s | 2 retries, exponential backoff |
| Azure SQL | Session + message persistence | Connection string (Key Vault) | 30s | N/A |
| Redis | Session cache, conversation history | Connection string (Key Vault) | 5s | 2 retries |
| Azure Service Bus | Event publishing | Connection string (Key Vault) | 30s | 5 retries, exponential backoff |
| Azure Key Vault | Secret retrieval | Managed Identity | 10s | Built-in SDK retry |

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "GrpcClients": {
    "AgentCatalogService": "https://agent-catalog:5001",
    "SkillRegistryService": "https://skill-registry:5001",
    "KnowledgeService": "https://knowledge-service:5001",
    "TenantService": "https://tenant-service:5001",
    "ToolExecutionService": "https://tool-execution:5001",
    "ModelGatewayService": "https://model-gateway:5001"
  },
  "ConnectionStrings": {
    "AgentRuntimeDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "AzureOpenAI": {
    "Endpoint": "https://smartsphere-openai.openai.azure.com/",
    "ApiKey": "{{from-keyvault}}",
    "DefaultModel": "gpt-4o",
    "DefaultTemperature": 0.7,
    "DefaultMaxTokens": 4096
  },
  "ServiceBus": {
    "RuntimeEventsTopic": "runtime-events",
    "OutboxPollingIntervalSeconds": 5
  },
  "Session": {
    "DefaultTimeoutMinutes": 30,
    "MaxMessagesPerSession": 200,
    "MaxConcurrentSessionsPerTenant": 1000,
    "RedisCacheTtlMinutes": 60,
    "AbandonedSessionCheckIntervalMinutes": 5
  },
  "Redis": {
    "InstanceName": "AgentRuntime:",
    "SessionKeyPrefix": "session:",
    "ConversationKeyPrefix": "conversation:"
  },
  "Orchestration": {
    "MaxToolCallsPerTurn": 10,
    "MaxAgentHandoffsPerSession": 5,
    "EnableStreaming": true,
    "EnableMultiAgent": true
  },
  "CostTracking": {
    "Gpt4oInputCostPer1kTokens": 0.005,
    "Gpt4oOutputCostPer1kTokens": 0.015,
    "Gpt4oMiniInputCostPer1kTokens": 0.00015,
    "Gpt4oMiniOutputCostPer1kTokens": 0.0006,
    "ToolExecutionBaseCost": 0.001
  },
  "FeatureFlags": {
    "EnablePhase2ToolExecution": false,
    "EnablePhase2ModelGateway": false,
    "EnableRagSearch": true,
    "EnableMultiAgentHandoff": true,
    "EnableStreamingResponses": true,
    "EnableContentFiltering": true
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore": "Warning",
      "Grpc": "Information",
      "Azure.AI.OpenAI": "Warning"
    }
  }
}
```

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `AZURE_KEY_VAULT_URI` | Key Vault URI for secrets | Yes |
| `ASPNETCORE_ENVIRONMENT` | Development, Staging, Production | Yes |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | App Insights connection | Yes |

---

## 10. Error Handling & Validation

### Orchestration Error Handling

The `AgentOrchestrator` uses the Result pattern to handle failures at each stage. Each step returns `Result<T>` and failures short-circuit the pipeline.

```csharp
public class AgentOrchestrator
{
    public async Task<Result<AgentResponse>> ProcessAsync(
        ChannelRequest request, string correlationId, CancellationToken ct)
    {
        // Step 1: Load or create session
        var sessionResult = await _sessionManager.GetOrCreateSessionAsync(
            request.TenantId, request.SessionId, request.SenderIdentifier, request.ChannelType, ct);
        if (!sessionResult.IsSuccess)
            return Result<AgentResponse>.Failure(sessionResult.Error);

        var session = sessionResult.Value;

        // Step 2: Load agent configuration
        var agentConfig = await _agentCatalogClient.GetAgentConfigAsync(
            session.TenantId, session.AgentId, correlationId, ct);
        if (agentConfig is null)
            return Result<AgentResponse>.Failure("Agent not found or not active");

        // Step 3: Load skills (tools) for the agent
        var skills = await _skillRegistryClient.GetSkillsForAgentAsync(
            agentConfig.AgentId, correlationId, ct);

        // Step 4: Build conversation history
        var history = await _sessionManager.GetConversationHistoryAsync(session.Id, ct);
        history.Add(new ChatMessage(ChatRole.User, request.Content));

        // Step 5: RAG search (if agent has knowledge bases)
        if (agentConfig.KnowledgeBaseIds.Any())
        {
            var ragContext = await _knowledgeClient.SearchAsync(
                request.TenantId, agentConfig.KnowledgeBaseIds, request.Content, correlationId, ct);
            if (ragContext.IsSuccess && ragContext.Value.Any())
                history.Insert(history.Count - 1, BuildRagContextMessage(ragContext.Value));
        }

        // Step 6: Call LLM
        var llmResult = await _llmInvoker.CompleteAsync(agentConfig, history, skills, ct);
        if (!llmResult.IsSuccess)
            return Result<AgentResponse>.Failure($"LLM call failed: {llmResult.Error}");

        // Step 7: Handle tool calls (if any)
        var response = llmResult.Value;
        var toolCallCount = 0;
        while (response.ToolCalls.Any() && toolCallCount < _options.MaxToolCallsPerTurn)
        {
            var toolResults = await ExecuteToolCallsAsync(response.ToolCalls, session, correlationId, ct);
            history.Add(response.ToAssistantMessage());
            history.AddRange(toolResults.Select(tr => tr.ToToolMessage()));

            response = (await _llmInvoker.CompleteAsync(agentConfig, history, skills, ct)).Value;
            toolCallCount++;
        }

        // Step 8: Check for agent handoff
        if (response.ShouldHandoff)
        {
            return await HandleAgentHandoffAsync(session, response, request, correlationId, ct);
        }

        // Step 9: Persist session and messages
        await _sessionManager.AddMessagesAsync(session.Id, request.Content, response.Content, ct);

        // Step 10: Calculate and record cost
        var cost = _costCalculator.Calculate(llmResult.Value.Usage, toolCallCount);
        await _tenantClient.RecordUsageAsync(session.TenantId, session.AgentId, correlationId, cost, ct);

        // Step 11: Publish event (via outbox)
        await _eventPublisher.PublishAsync(new MessageProcessedEvent
        {
            TenantId = session.TenantId,
            SessionId = session.Id,
            AgentId = session.AgentId,
            CorrelationId = correlationId,
            InputTokens = llmResult.Value.Usage.InputTokens,
            OutputTokens = llmResult.Value.Usage.OutputTokens,
            ToolCallCount = toolCallCount,
            Cost = cost
        });

        return Result<AgentResponse>.Success(new AgentResponse
        {
            SessionId = session.Id,
            Content = response.Content,
            AgentId = session.AgentId,
            SessionEnded = response.SessionEnded
        });
    }
}
```

### Standardized gRPC Error Handling

```csharp
// gRPC errors use standard status codes
// NOT_FOUND → agent or session not found
// INVALID_ARGUMENT → malformed request
// RESOURCE_EXHAUSTED → max sessions exceeded or tool call limit hit
// UNAVAILABLE → downstream service failure (LLM, admin services)
// DEADLINE_EXCEEDED → LLM or tool execution timed out
// INTERNAL → unexpected error

catch (AgentNotFoundException ex)
{
    throw new RpcException(new Status(StatusCode.NotFound, ex.Message));
}
catch (LlmInvocationException ex)
{
    _logger.LogError(ex, "LLM invocation failed for CorrelationId={CorrelationId}", correlationId);
    throw new RpcException(new Status(StatusCode.Unavailable, "AI model temporarily unavailable"));
}
catch (ToolExecutionException ex)
{
    _logger.LogWarning(ex, "Tool execution failed for CorrelationId={CorrelationId}", correlationId);
    // Tool failures are not fatal — return partial response
}
```

### Validation

```csharp
public class ProcessRequestValidator : AbstractValidator<ProcessRequestMessage>
{
    public ProcessRequestValidator()
    {
        RuleFor(x => x.TenantId).NotEmpty();
        RuleFor(x => x.ChannelType).NotEmpty();
        RuleFor(x => x.Content).NotEmpty().MaximumLength(10000);
        RuleFor(x => x.SenderIdentifier).NotEmpty();
        RuleFor(x => x.CorrelationId).NotEmpty();
    }
}
```

---

## 11. Logging & Monitoring

### Health Checks

Register all health checks in a single extension method.

```csharp
/// <summary>
/// Registers all AgentRuntimeService health checks: SQL Server, Redis, Azure Service Bus, Azure OpenAI, and downstream gRPC services.
/// Call this once in Program.cs via builder.Services.AddAgentRuntimeHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddAgentRuntimeHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("AgentRuntimeDb")!,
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
                tags: ["messaging", "ready"])
            .AddCheck<AzureOpenAIHealthCheck>(
                "azure-openai",
                tags: ["ai", "ready"])
            .AddCheck<AgentCatalogGrpcHealthCheck>(
                "agent-catalog-grpc",
                tags: ["grpc", "ready"])
            .AddCheck<SkillRegistryGrpcHealthCheck>(
                "skill-registry-grpc",
                tags: ["grpc", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddAgentRuntimeHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") });
```

### Structured Logging

```csharp
Log.Information("Processing request: TenantId={TenantId} AgentId={AgentId} SessionId={SessionId} CorrelationId={CorrelationId}",
    tenantId, agentId, sessionId, correlationId);

Log.Information("LLM completed: Model={Model} InputTokens={InputTokens} OutputTokens={OutputTokens} Duration={Duration}ms CorrelationId={CorrelationId}",
    model, inputTokens, outputTokens, durationMs, correlationId);

Log.Information("Tool executed: ToolName={ToolName} Duration={Duration}ms Success={Success} CorrelationId={CorrelationId}",
    toolName, durationMs, success, correlationId);

Log.Warning("Agent handoff: FromAgent={FromAgent} ToAgent={ToAgent} SessionId={SessionId} CorrelationId={CorrelationId}",
    fromAgentId, toAgentId, sessionId, correlationId);
```

### Dashboard Alerts

- LLM P99 latency > 30s → Alert
- Tool execution failure rate > 5% → Alert
- Session creation rate spike (>200% baseline) → Alert
- Outbox messages unprocessed > 100 → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Session Caching Strategy

```csharp
// Cache keys
"session:{sessionId}"                     → Full session object (60 min TTL, refreshed on access)
"conversation:{sessionId}:history"        → Last N messages as JSON array (60 min TTL)
"session:tenant:{tenantId}:active"        → Set of active session IDs per tenant
"session:sender:{senderIdentifier}"       → Most recent session ID for sender (for session continuity)
```

### Dual-Write Session Strategy

```
1. On session create / message add:
   a. Write to Redis (fast, for current request)
   b. Write to SQL (durable, via EF Core)
   c. Both in parallel (Task.WhenAll) — Redis is authoritative for active sessions

2. On session load:
   a. Check Redis first (cache hit → done)
   b. Cache miss → load from SQL → populate Redis

3. On session end / timeout:
   a. Update SQL status to "Completed" / "Abandoned"
   b. Remove from Redis
```

### LLM Call Optimization

- **Conversation windowing** — Only send the last 20 messages to the LLM to stay within context limits. Full history is stored in SQL/Redis.
- **Token estimation** — Pre-estimate token count before LLM call to select appropriate model (GPT-4o for complex, GPT-4o-mini for simple).
- **Streaming** — Use server-side streaming for web chat to reduce perceived latency.
- **Caching** — Cache agent configs and skill metadata in Redis (5 min TTL) to avoid gRPC round trips on every request.

### Scaling Considerations

- **Horizontal scaling** — Session state in Redis ensures any instance can handle any request.
- **Connection pooling** — EF Core `MaxPoolSize=100`, gRPC channel reuse.
- **Backpressure** — If LLM is overloaded, return `RESOURCE_EXHAUSTED` to ChannelGateway, which returns 429 to the channel.
- **Abandoned session cleanup** — Background worker checks for sessions with no activity in 30 minutes and publishes `ConversationEnded` events.

---

## 13. Security Best Practices

1. **Never store secrets in appsettings** — All secrets (Azure OpenAI key, connection strings) come from Azure Key Vault.
2. **Content filtering** — Pre-filter user input and post-filter LLM output for harmful content using Azure Content Safety.
3. **PII detection** — Detect and mask PII in logs. Never log user message content at INFO level.
4. **Tenant isolation** — Sessions are scoped to a tenant. Cross-tenant session access is impossible.
5. **Tool execution sandboxing** — In Phase 2, tools execute in ToolExecutionService with timeout and resource limits. In Phase 1, direct tool calls have strict timeout and response size limits.
6. **Prompt injection mitigation** — System prompts include guardrails. User input is placed in a clearly delimited section.
7. **mTLS for all service-to-service** — All gRPC calls use mutual TLS.
8. **Audit logging** — Every LLM invocation and tool execution is audit-logged with `Platform.AuditLog`.
9. **Concurrency control** — EF Core `RowVersion` on Sessions prevents concurrent modification.
10. **Rate limiting** — Enforced at ChannelGateway level; AgentRuntime trusts that incoming requests are already rate-limited.

---

## 14. Testing Strategy

### Unit Tests (AgentRuntime.UnitTests)

- Test `AgentOrchestrator` with mocked dependencies (LLM, gRPC clients, session manager).
- Test cost calculation logic with various token counts and tool call scenarios.
- Test session management (create, load, expire, handoff).
- Test tool call parsing and result formatting.
- Test conversation windowing logic.

```csharp
[Fact]
public async Task Orchestrator_SimpleMessage_ReturnsAgentResponse()
{
    // Arrange
    _sessionManager.GetOrCreateSessionAsync(Arg.Any<Guid>(), Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>(), Arg.Any<CancellationToken>())
        .Returns(Result<Session>.Success(TestSession));
    _agentCatalogClient.GetAgentConfigAsync(Arg.Any<Guid>(), Arg.Any<Guid>(), Arg.Any<string>(), Arg.Any<CancellationToken>())
        .Returns(TestAgentConfig);
    _llmInvoker.CompleteAsync(Arg.Any<AgentConfig>(), Arg.Any<List<ChatMessage>>(), Arg.Any<List<Skill>>(), Arg.Any<CancellationToken>())
        .Returns(Result<LlmResponse>.Success(new LlmResponse { Content = "Hello! How can I help?", ToolCalls = [] }));

    // Act
    var result = await _orchestrator.ProcessAsync(TestRequest, "corr-123", CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Content.Should().Be("Hello! How can I help?");
    await _tenantClient.Received(1).RecordUsageAsync(Arg.Any<Guid>(), Arg.Any<Guid>(), "corr-123", Arg.Any<decimal>(), Arg.Any<CancellationToken>());
}

[Fact]
public async Task Orchestrator_WithToolCalls_ExecutesToolsAndRetries()
{
    // Arrange — LLM returns tool call, then final response
    _llmInvoker.CompleteAsync(Arg.Any<AgentConfig>(), Arg.Any<List<ChatMessage>>(), Arg.Any<List<Skill>>(), Arg.Any<CancellationToken>())
        .Returns(
            Result<LlmResponse>.Success(new LlmResponse
            {
                Content = "",
                ToolCalls = [new ToolCall { Name = "check_availability", Arguments = "{\"date\":\"2026-02-12\"}" }]
            }),
            Result<LlmResponse>.Success(new LlmResponse { Content = "Tomorrow at 2pm is available!", ToolCalls = [] })
        );

    // Act
    var result = await _orchestrator.ProcessAsync(TestRequest, "corr-456", CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Content.Should().Contain("available");
}
```

### Integration Tests (AgentRuntime.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Use WireMock.Net to mock Azure OpenAI responses.
- Test full gRPC request → orchestration → response flow.
- Test session persistence (Redis + SQL dual-write).
- Test outbox publishing flow.

### Contract Tests (AgentRuntime.ContractTests)

- Verify gRPC proto compatibility with ChannelGatewayService.
- Verify event schema compatibility for `runtime-events` topic.

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Domain | 90% |
| Application (Orchestrator, Cost Calculator) | 85% |
| Infrastructure | 70% |
| API | 75% (integration tests) |

---

## 15. Build & Deployment

### Docker

This service uses a `Dockerfile` at the project root. If you need to modify the container image, build steps, or base image — edit the `Dockerfile` directly.

### Kubernetes / Deployment

All deployment manifests, service definitions, ingress rules, ConfigMaps, and HPA configurations live in `deployment.yaml` at the project root. All CI/CD and infrastructure-as-code changes should be made in that file.

### CI/CD Pipeline Steps

1. **Build** → `dotnet build`
2. **Test** → `dotnet test` (unit + integration with Testcontainers)
3. **Code Quality** → SonarQube / CodeQL scan
4. **Docker Build** → Build and push to ACR
5. **Deploy** → Helm chart upgrade to AKS via `deployment.yaml`

---

## 16. Code Standards

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Namespace | `SmartSphere.GenAgent.AgentRuntime.{Layer}` | `SmartSphere.GenAgent.AgentRuntime.Domain` |
| Entity | PascalCase, singular | `Session`, `SessionMessage` |
| Interface | `I` prefix | `ISessionRepository`, `IAgentOrchestrator` |
| Event | `{Noun}{Verb}Event` | `ConversationStartedEvent`, `MessageProcessedEvent` |
| Strategy | `{Name}ExecutionStrategy` | `SingleTurnExecutionStrategy`, `StreamingExecutionStrategy` |
| gRPC Client Wrapper | `I{Service}Client` | `IAgentCatalogClient`, `ISkillRegistryClient` |
| Cost Calculator | `I{Domain}Calculator` | `ICostCalculator` |

### Project Structure (Application layer)

```
AgentRuntime.Application/
├── Orchestration/
│   ├── AgentOrchestrator.cs
│   ├── IAgentOrchestrator.cs
│   ├── Strategies/
│   │   ├── IAgentExecutionStrategy.cs
│   │   ├── SingleTurnStrategy.cs
│   │   ├── MultiTurnStrategy.cs
│   │   └── StreamingStrategy.cs
│   └── Pipeline/
│       ├── ContentFilterMiddleware.cs
│       ├── PiiDetectionMiddleware.cs
│       └── ResponseFormattingMiddleware.cs
├── Sessions/
│   ├── SessionManager.cs
│   ├── ISessionManager.cs
│   └── Models/
│       ├── SessionDto.cs
│       └── ConversationHistoryDto.cs
├── LLM/
│   ├── ILlmInvoker.cs
│   ├── AzureOpenAIInvoker.cs
│   └── Models/
│       ├── LlmResponse.cs
│       └── TokenUsage.cs
├── Tools/
│   ├── IToolExecutor.cs
│   ├── DirectToolExecutor.cs          # Phase 1
│   ├── ServiceToolExecutor.cs         # Phase 2 (via ToolExecutionService)
│   └── Models/
│       ├── ToolCall.cs
│       └── ToolResult.cs
├── Cost/
│   ├── ICostCalculator.cs
│   ├── CostCalculator.cs
│   └── Models/
│       └── CostBreakdown.cs
└── Common/
    ├── Behaviours/
    │   ├── LoggingBehaviour.cs
    │   └── AuditBehaviour.cs
    └── Mappings/
        └── AgentRuntimeMappingConfig.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| gRPC `UNAVAILABLE` | AgentRuntimeService pod not ready | Check health endpoint; verify DB, Redis, OpenAI connectivity |
| LLM timeout | Azure OpenAI endpoint slow or overloaded | Check Azure OpenAI metrics; verify endpoint health; consider fallback model |
| Session not found | Session expired from Redis and SQL | Check session timeout config; verify Redis TTL; check SQL `Sessions` table |
| Tool call loop | LLM keeps requesting tool calls | Verify `MaxToolCallsPerTurn` is set; check tool definitions for clarity |
| Agent handoff failure | Target agent not found or inactive | Verify agent config in AgentCatalogService; check handoff rules |
| High latency (>30s) | Complex multi-tool conversation | Profile LLM call vs tool execution time; optimize conversation window; use streaming |
| Cost not recorded | TenantService gRPC call failed | Check TenantService health; cost is retried 3 times; check circuit breaker state |
| Events not published | Outbox worker stopped or Service Bus down | Check outbox table for unprocessed rows; verify SB connection; restart outbox worker |
| Conversation history too large | Long session exceeding token limits | Verify conversation windowing is active (last 20 messages); check summarization |
| Concurrent session corruption | Two requests modifying same session | Verify EF Core RowVersion concurrency; ensure Redis atomic operations |

---

## 18. Notes for AI Agents

### When generating code for AgentRuntimeService:

1. **Use the Orchestrator** — All request processing flows through `AgentOrchestrator`. Never handle LLM calls directly in the gRPC service implementation.
2. **Always include audit logging** — Use `Platform.AuditLog` for every LLM invocation and tool execution: `_auditLogger.LogAsync(action, entityType, entityId, correlationId, details)`.
3. **Always include cost tracking** — Use `Platform.CostTracking` and `ICostCalculator` for every LLM call. Report cost via `TenantService.RecordUsage`.
4. **Always propagate correlation ID** — Extract from incoming gRPC metadata and propagate to all downstream calls, events, and log messages.
5. **Dual-write sessions** — Always write session state to both Redis AND SQL. Redis is the fast path; SQL is the durable backup.
6. **Use Result pattern** — Orchestration steps return `Result<T>`. Never throw exceptions for expected failures.
7. **Outbox for events** — Never publish directly to Service Bus. Always write to the outbox table in the same DB transaction.
8. **Conversation windowing** — Only send the last 20 messages to the LLM. Store full history in SQL.
9. **Tool call limits** — Enforce `MaxToolCallsPerTurn` to prevent infinite loops.
10. **Streaming for web chat** — Use `ProcessRequestStream` for web chat channels to stream tokens in real-time.
11. **Phase 1 vs Phase 2** — Check `FeatureFlags.EnablePhase2ToolExecution` and `EnablePhase2ModelGateway` to determine whether to use direct calls or the Phase 2 services.
12. **Health checks** — Use the single `AddAgentRuntimeHealthChecks()` extension method.
13. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.
14. **Prefer async/await** — All I/O operations must be async. Use `CancellationToken` everywhere.
15. **Use Mapster for mapping** — Do not write manual mapping code.
16. **Soft delete sessions** — Never hard-delete sessions. Set `Status = "Completed"` and persist.

### Common pitfalls:

- **Do NOT** call Azure OpenAI directly from the gRPC service — always go through `ILlmInvoker`.
- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode model names — Use agent config from AgentCatalogService.
- **Do NOT** log user message content at INFO level — Only log at DEBUG level with PII masking.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.
- **Do NOT** block on Redis failures — If Redis is down, fall back to SQL for session reads.
- **Do NOT** return EF entities from gRPC endpoints — Always map to DTOs or Protobuf messages.

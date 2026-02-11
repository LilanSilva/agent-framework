# SmartSphere.GenAgent.ToolExecutionService — INSTRUCTIONS.md

> **Phase 2 Service** — This service is designed now but will be implemented when scale requires separating tool execution from AgentRuntimeService. In Phase 1, AgentRuntimeService executes tools directly.

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the ToolExecutionService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**ToolExecutionService** provides sandboxed, reliable execution of external API calls (skills) on behalf of `AgentRuntimeService`. It centralizes secret retrieval, timeout management, retry logic, circuit breaking, and execution logging.

### Core Responsibilities

| Capability | Description |
|---|---|
| Tool Execution | Execute external API calls based on skill definitions from SkillRegistryService |
| Secret Retrieval | Fetch API keys and connection strings from Azure Key Vault using the skill's `ConnectionSecretName` |
| Timeout & Retry | Apply configurable timeout, retry with exponential backoff, and circuit breaker per skill |
| Cost Tracking | Calculate cost per tool execution (fixed cost per call or metered) and return cost to AgentRuntimeService |
| Execution Logging | Log every execution with input, output, duration, and success/failure for debugging |
| Schema Validation | Validate tool inputs against the skill's API schema before execution |
| Rate Limiting | Per-skill rate limiting to prevent overwhelming external APIs |

### Consumers / Callers

- **AgentRuntimeService** — Calls `ExecuteTool` gRPC when the LLM decides to invoke a tool

### Upstream Dependencies

- **SkillRegistryService** — Provides skill metadata and API schema (cached)
- **Azure Key Vault** — Provides API keys and secrets for external APIs
- **External APIs** — The actual third-party APIs that skills wrap (booking systems, CRMs, weather, etc.)

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.ToolExecutionService/
├── src/
│   ├── ToolExecutionService.Domain/            # Entities, Interfaces, Execution Logic
│   ├── ToolExecutionService.Application/       # Execution Handlers, Validators, DTOs
│   ├── ToolExecutionService.Infrastructure/    # HTTP Clients, Key Vault, Skill Cache, DB
│   ├── ToolExecutionService.API/              # gRPC Server, Middleware, Program.cs
│   └── ToolExecutionService.Contracts/        # Shared Protobuf definitions
├── tests/
│   ├── ToolExecutionService.UnitTests/
│   └── ToolExecutionService.IntegrationTests/
├── Dockerfile
├── deployment.yaml
└── ToolExecutionService.sln
```

### Key Patterns

- **Strategy Pattern** — Each skill type (REST API, GraphQL, SOAP, custom function) has a dedicated execution strategy implementing `IToolExecutor`.
- **Circuit Breaker** — Per-skill circuit breaker via Polly. Prevents cascading failures when external APIs are down.
- **Bulkhead Isolation** — Each skill gets its own HTTP client with separate connection pool and concurrency limits.
- **Decorator Pattern** — Execution pipeline: Validate → Rate Limit → Retrieve Secret → Execute → Log.
- **Repository Pattern** — Execution logs stored via `IExecutionLogRepository`.
- **Cache-Aside** — Skill metadata and secrets cached in Redis with TTL-based invalidation.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| API Framework | ASP.NET Core (gRPC only) | 10.0 |
| ORM | Entity Framework Core | 10.0 |
| Database | Azure SQL / SQL Server | 2022 |
| HTTP Client | IHttpClientFactory + Polly | 10.0 / 8.5.x |
| Caching | StackExchange.Redis | 2.8.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| gRPC | Grpc.AspNetCore | 2.67.x |
| Resilience | Microsoft.Extensions.Http.Resilience (Polly) | 10.0 |
| Validation | FluentValidation | 11.10.x |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Testing | WireMock.Net | 1.6.x |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Security | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Data | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.gRPC | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.CostTracking | latest |

---

## 4. Inter-Service Communication

### Communication Map

| Direction | Protocol | Details |
|---|---|---|
| AgentRuntimeService → ToolExecutionService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions |
| ToolExecutionService → External APIs | HTTP/HTTPS | Skill-specific API calls |
| ToolExecutionService → Azure Key Vault | HTTPS | Secret retrieval for API keys |
| ToolExecutionService → Redis | TCP | Skill metadata cache, secret cache, rate limit counters |
| ToolExecutionService → Azure SQL | TCP | Execution log persistence |

### Companion File Reference

| File | Contents |
|---|---|
| [`GRPC_API.md`](./GRPC_API.md) | Full gRPC proto definitions for `ExecuteTool`, `BatchExecuteTools` |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Execution log tables, indexes, retention policy |

### Execution Flow

```
AgentRuntimeService
  └── gRPC: ExecuteTool(skill_id, function_name, input_json)
        │
        ToolExecutionService Pipeline:
        ├── 1. Validate input against skill schema
        ├── 2. Check per-skill rate limit (Redis)
        ├── 3. Check circuit breaker state
        ├── 4. Retrieve API key from Key Vault (cached in Redis, 1h TTL)
        ├── 5. Execute HTTP call to external API
        │     ├── Timeout: configurable per skill (default 15s)
        │     ├── Retry: 3 attempts with exponential backoff
        │     └── Circuit breaker: open after 5 consecutive failures
        ├── 6. Log execution to SQL
        ├── 7. Calculate cost
        └── 8. Return result to AgentRuntimeService
```

---

## 5. Authentication & Authorization

### gRPC API (AgentRuntimeService → ToolExecutionService)

- **mTLS** for service-to-service authentication.
- **API key** via gRPC metadata (validated by `ServiceAuthInterceptor` from `Platform.gRPC`).
- No user-facing authentication — this is an internal service only.

### External API Authentication

Each skill stores its API key reference as a `ConnectionSecretName` in SkillRegistryService. ToolExecutionService retrieves the actual secret from Azure Key Vault.

```csharp
public interface ISecretProvider
{
    /// <summary>
    /// Retrieve a secret from Azure Key Vault. Results cached in Redis for 1 hour.
    /// </summary>
    Task<string> GetSecretAsync(string secretName, CancellationToken cancellationToken);
}
```

Supported auth patterns for external APIs:
- **API Key** — Header (`Authorization: Bearer {key}` or custom header)
- **Basic Auth** — Username + password from Key Vault
- **OAuth 2.0 Client Credentials** — Token endpoint + client ID/secret from Key Vault

---

## 6. Database Schema

> Full database schema, entity definitions, and retention policy are documented in [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md).

### Summary

| Table | Purpose |
|---|---|
| `ExecutionLogs` | Detailed log of every tool execution (input, output, duration, cost, success/failure) |
| `CircuitBreakerState` | Persistent circuit breaker state per skill (for restart recovery) |

---

## 7. Message Queues & Events

ToolExecutionService does **not** publish or subscribe to Service Bus events. It is a purely synchronous service called via gRPC. All event publishing happens in AgentRuntimeService after receiving the tool execution result.

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Rate Limit |
|---|---|---|---|---|
| Azure Key Vault | Retrieve API keys for skills | Managed Identity | 10s | 25 req/s |
| Redis | Cache skill metadata, secrets, rate limits | Connection string (Key Vault) | 5s | N/A |
| Azure SQL | Execution log storage | Connection string (Key Vault) | 30s | N/A |
| External Skill APIs | Actual tool execution targets | Varies per skill | Configurable (default 15s) | Configurable per skill |

### Resilience Configuration

```csharp
// Per-skill HTTP client with Polly resilience pipeline
services.AddHttpClient($"skill-{skillId}", client =>
{
    client.Timeout = TimeSpan.FromSeconds(skillConfig.TimeoutSeconds);
})
.AddResilienceHandler($"skill-{skillId}-resilience", builder =>
{
    builder
        .AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            Delay = TimeSpan.FromSeconds(1),
            BackoffType = DelayBackoffType.Exponential
        })
        .AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(30),
            MinimumThroughput = 5,
            BreakDuration = TimeSpan.FromSeconds(60)
        })
        .AddTimeout(TimeSpan.FromSeconds(skillConfig.TimeoutSeconds));
});
```

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "ConnectionStrings": {
    "ToolExecutionDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}"
  },
  "KeyVault": {
    "Uri": "{{AZURE_KEY_VAULT_URI}}",
    "SecretCacheDurationMinutes": 60
  },
  "Execution": {
    "DefaultTimeoutSeconds": 15,
    "DefaultMaxRetries": 3,
    "DefaultRateLimit": 100,
    "LogRetentionDays": 30
  },
  "CircuitBreaker": {
    "DefaultFailureRatio": 0.5,
    "DefaultSamplingDurationSeconds": 30,
    "DefaultBreakDurationSeconds": 60,
    "DefaultMinimumThroughput": 5
  },
  "GrpcEndpoints": {
    "SkillRegistryService": "https://skill-registry-service:8443"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "System.Net.Http.HttpClient": "Warning"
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

### Input Validation

Before executing a tool, the service validates inputs against the skill's API schema:

```csharp
public interface ISchemaValidator
{
    /// <summary>
    /// Validate tool input JSON against the skill's registered API schema.
    /// Returns validation result with specific error details.
    /// </summary>
    ValidationResult Validate(string inputJson, string apiSchemaJson);
}
```

### Error Classification

| Error Type | gRPC Status | Action |
|---|---|---|
| Schema validation failure | `INVALID_ARGUMENT` | Return immediately with validation errors |
| Rate limit exceeded | `RESOURCE_EXHAUSTED` | Return immediately with retry-after hint |
| Circuit breaker open | `UNAVAILABLE` | Return immediately with circuit breaker status |
| External API timeout | `DEADLINE_EXCEEDED` | After retries exhausted, return with timeout error |
| External API 4xx | `FAILED_PRECONDITION` | Return with original API error details |
| External API 5xx | `UNAVAILABLE` | After retries exhausted, return with server error |
| Key Vault failure | `INTERNAL` | Log and return with generic error |

---

## 11. Logging & Monitoring

### Health Checks

```csharp
/// <summary>
/// Registers all ToolExecutionService health checks: SQL Server, Redis, and Key Vault.
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddToolExecutionServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("ToolExecutionDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureKeyVault(
                new Uri(configuration["KeyVault:Uri"]!),
                new DefaultAzureCredential(),
                _ => { },
                name: "keyvault",
                tags: ["secrets", "ready"]);

        return services;
    }
}
```

### Structured Logging

```csharp
Log.Information("Tool executed: Skill={SkillName}, Function={FunctionName}, Duration={Duration}ms, Success={Success}, Cost={Cost}",
    skillName, functionName, durationMs, success, cost);
Log.Warning("Circuit breaker opened for skill {SkillId}: {ConsecutiveFailures} consecutive failures",
    skillId, consecutiveFailures);
Log.Error(ex, "Tool execution failed: Skill={SkillId}, CorrelationId={CorrelationId}", skillId, correlationId);
```

---

## 12. Performance & Scalability

### Caching Strategy

```csharp
// Cache keys
"skill:{skillId}:metadata"     → Skill metadata (schema, config) — 15 min TTL
"secret:{secretName}"          → Decrypted API key — 60 min TTL
"ratelimit:{skillId}"          → Sliding window counter — per-minute
"circuitbreaker:{skillId}"     → Circuit breaker state — no TTL (managed by Polly)
```

### Connection Pooling

- Each skill gets a dedicated `HttpClient` via `IHttpClientFactory` with its own connection pool.
- Connection pool size: 10 per skill (configurable).
- Idle connection timeout: 2 minutes.

### Scaling Notes

- Stateless service — scale horizontally by adding replicas.
- Redis-based rate limits work correctly across multiple instances.
- Circuit breaker state is per-instance (not shared) — acceptable because each instance builds its own failure metrics.

---

## 13. Security Best Practices

1. **Never log secrets** — API keys are masked in all logs. Use `[REDACTED]` placeholder.
2. **Secret caching** — Secrets cached in Redis with encryption at rest enabled.
3. **Input sanitization** — All tool inputs are validated and sanitized before external API calls.
4. **Output sanitization** — External API responses are sanitized (remove potential XSS, limit size) before returning.
5. **Network isolation** — External API calls go through Azure Private Endpoints where possible.
6. **Timeout enforcement** — Hard timeouts prevent hanging connections from consuming resources.
7. **No secrets in config** — All secrets from Azure Key Vault via Managed Identity.
8. **Audit trail** — Every execution logged with full context (minus secrets).

---

## 14. Testing Strategy

### Unit Tests

- Test each `IToolExecutor` strategy (REST, GraphQL, etc.).
- Test schema validation logic.
- Test circuit breaker state transitions.
- Test cost calculation.
- Mock: `IHttpClientFactory`, `ISecretProvider`, `IExecutionLogRepository`.

### Integration Tests

- Use WireMock.Net to simulate external APIs.
- Test full execution pipeline (validate → rate limit → execute → log).
- Test circuit breaker opening and recovery.
- Use Testcontainers for SQL Server and Redis.

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Domain | 90% |
| Application | 85% |
| Infrastructure | 70% |

---

## 15. Build & Deployment

### Docker

This service uses a `Dockerfile` at the project root. Edit the `Dockerfile` if you need to change the container image or build configuration.

### Kubernetes / Deployment

All deployment manifests live in `deployment.yaml`. This is an internal-only service — no public ingress required.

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
| Namespace | `SmartSphere.GenAgent.ToolExecutionService.{Layer}` | `SmartSphere.GenAgent.ToolExecutionService.Domain` |
| Interface | `I` prefix | `IToolExecutor`, `ISecretProvider` |
| Executor | `{Type}ToolExecutor` | `RestApiToolExecutor`, `GraphQlToolExecutor` |
| Configuration | `{Skill}Config` | `SkillExecutionConfig` |

### Project Structure

```
ToolExecutionService.Domain/
├── Entities/
│   ├── ExecutionLog.cs
│   └── CircuitBreakerState.cs
├── Interfaces/
│   ├── IToolExecutor.cs
│   ├── ISecretProvider.cs
│   ├── ISchemaValidator.cs
│   └── IExecutionLogRepository.cs
├── Enums/
│   ├── ExecutionStatus.cs
│   └── SkillAuthType.cs
└── Exceptions/
    ├── ToolExecutionException.cs
    ├── SchemaValidationException.cs
    └── CircuitBreakerOpenException.cs

ToolExecutionService.Application/
├── Execution/
│   ├── ToolExecutionHandler.cs
│   ├── BatchToolExecutionHandler.cs
│   └── ExecutionPipeline.cs
├── Validation/
│   └── JsonSchemaValidator.cs
├── CostCalculation/
│   └── ToolCostCalculator.cs
└── DTOs/
    ├── ExecutionResultDto.cs
    └── ExecutionLogDto.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| `UNAVAILABLE` from gRPC | Service not ready or crashing | Check health endpoint; verify Key Vault connectivity |
| All tool calls failing | Key Vault secret expired or API key revoked | Check Key Vault secret; regenerate API key with external provider |
| Circuit breaker open | External API consistently failing | Check external API status; wait for break duration to elapse |
| High latency | External API slow or DNS resolution issues | Check external API latency; verify DNS resolution; increase timeout |
| Rate limit errors | Too many calls to a single skill | Increase per-skill rate limit or implement request queuing |
| Secret cache miss storms | Redis down or TTL too short | Check Redis connectivity; increase secret cache TTL |

---

## 18. Notes for AI Agents

### When generating code for ToolExecutionService:

1. **Phase 2 service** — This service does not exist in Phase 1. Code should be designed for future implementation.
2. **Always validate input** — Validate tool inputs against the skill schema before executing.
3. **Never log secrets** — Mask all API keys, tokens, and passwords in logs.
4. **Use Polly** — All HTTP calls must use resilience pipelines (retry + circuit breaker + timeout).
5. **IHttpClientFactory** — Never create `HttpClient` manually. Always use the factory with named clients per skill.
6. **Cost tracking** — Every execution must calculate and return cost in the response.
7. **Idempotency** — Some skills may be idempotent (GET requests), others not (POST). Respect the skill's HTTP method when retrying.
8. **Execution logs** — Every call must be logged to `ExecutionLogs` table, regardless of success or failure.
9. **Secret caching** — Cache secrets in Redis with 60-minute TTL. Never cache secrets in memory (pod restarts would lose them).
10. **gRPC deadlines** — Respect the deadline propagated from AgentRuntimeService. Return `DEADLINE_EXCEEDED` if the total execution time exceeds the deadline.

### Common pitfalls:

- **Do NOT** call external APIs without timeout — Always set explicit timeout per skill.
- **Do NOT** retry POST/PUT/DELETE blindly — Only retry idempotent operations unless the skill is configured otherwise.
- **Do NOT** store secrets in memory long-term — Use Redis cache with TTL.
- **Do NOT** share `HttpClient` instances across skills — Each skill gets its own named client.
- **Do NOT** return raw external API responses — Sanitize and structure all responses.

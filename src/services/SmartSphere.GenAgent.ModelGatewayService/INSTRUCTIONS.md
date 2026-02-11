# SmartSphere.GenAgent.ModelGatewayService — INSTRUCTIONS.md

> **Phase 2 Service** — This service is designed now but will be implemented when scale requires centralized model management. In Phase 1, AgentRuntimeService calls Azure OpenAI directly.

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the ModelGatewayService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**ModelGatewayService** provides centralized, managed access to Large Language Models (LLMs). Instead of every service calling Azure OpenAI directly, all model invocations route through this gateway, enabling cost control, multi-model routing, rate limiting, fallback logic, and usage analytics.

### Core Responsibilities

| Capability | Description |
|---|---|
| Model Invocation | Proxy LLM requests to Azure OpenAI (or other model providers) |
| Multi-Model Routing | Route requests to different models based on agent config, tenant tier, or request complexity |
| Cost Calculation | Calculate cost per invocation (input tokens x input price + output tokens x output price) |
| Rate Limiting | Per-tenant, per-model rate limiting to control costs and prevent abuse |
| Fallback Logic | If the primary model fails (429, 503), automatically retry with a fallback model |
| Response Caching | Cache identical prompts with same parameters to reduce redundant API calls (optional, configurable) |
| Usage Logging | Log every model invocation with tokens, cost, latency, and model metadata |
| Model Configuration | Manage available models, pricing, and deployment endpoints |

### Consumers / Callers

- **AgentRuntimeService** — Calls `InvokeModel` / `InvokeModelStream` gRPC for all LLM interactions

### Upstream Dependencies

- **Azure OpenAI** — Primary model provider (GPT-4o, GPT-4o-mini, etc.)
- **Azure Key Vault** — Model API keys and endpoint URLs
- **Redis** — Rate limit counters, response cache, model config cache

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.ModelGatewayService/
├── src/
│   ├── ModelGatewayService.Domain/            # Entities, Interfaces, Pricing Logic
│   ├── ModelGatewayService.Application/       # Invocation Handlers, Routing Logic, DTOs
│   ├── ModelGatewayService.Infrastructure/    # Azure OpenAI Client, Redis, Key Vault, DB
│   ├── ModelGatewayService.API/              # gRPC Server, Middleware, Program.cs
│   └── ModelGatewayService.Contracts/        # Shared Protobuf definitions
├── tests/
│   ├── ModelGatewayService.UnitTests/
│   └── ModelGatewayService.IntegrationTests/
├── Dockerfile
├── deployment.yaml
└── ModelGatewayService.sln
```

### Key Patterns

- **Strategy Pattern** — Model providers (Azure OpenAI, Anthropic, etc.) implement `IModelProvider`. Routing selects the appropriate provider + model.
- **Chain of Responsibility** — Request pipeline: Rate Limit → Cache Check → Route → Invoke → Log → Calculate Cost → Cache Store.
- **Circuit Breaker** — Per-model circuit breaker. If a model returns 5 consecutive 429/503 errors, circuit opens and falls back.
- **Decorator Pattern** — Model invocation is wrapped with logging, cost calculation, and caching decorators.
- **Repository Pattern** — Usage logs stored via `IModelUsageRepository`.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| API Framework | ASP.NET Core (gRPC only) | 10.0 |
| ORM | Entity Framework Core | 10.0 |
| Database | Azure SQL / SQL Server | 2022 |
| AI Client | Azure.AI.OpenAI | 2.1.x |
| AI Abstractions | Microsoft.Extensions.AI | 10.0 |
| Caching | StackExchange.Redis | 2.8.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| gRPC | Grpc.AspNetCore | 2.67.x |
| Resilience | Microsoft.Extensions.Http.Resilience (Polly) | 10.0 |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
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
| AgentRuntimeService → ModelGatewayService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions |
| ModelGatewayService → Azure OpenAI | HTTPS | Model invocation via SDK |
| ModelGatewayService → Azure Key Vault | HTTPS | API key and endpoint retrieval |
| ModelGatewayService → Redis | TCP | Rate limits, response cache, config cache |
| ModelGatewayService → Azure SQL | TCP | Usage log persistence |

### Companion File Reference

| File | Contents |
|---|---|
| [`GRPC_API.md`](./GRPC_API.md) | Full gRPC proto definitions for `InvokeModel`, `InvokeModelStream`, `GetModelInfo` |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Usage log tables, model config tables, indexes |

### Request Flow

```
AgentRuntimeService
  └── gRPC: InvokeModel(model_name, messages, tools, parameters)
        │
        ModelGatewayService Pipeline:
        ├── 1. Check per-tenant rate limit (Redis)
        ├── 2. Check response cache (optional, if enabled for model)
        │     ├── Cache hit → return cached response + cost = 0
        │     └── Cache miss → continue
        ├── 3. Route to model provider
        │     ├── Primary: GPT-4o on Azure OpenAI East US
        │     ├── Fallback 1: GPT-4o on Azure OpenAI West Europe
        │     └── Fallback 2: GPT-4o-mini (cheaper, lower quality)
        ├── 4. Invoke model via Azure OpenAI SDK
        │     ├── Success → continue
        │     └── 429/503 → circuit breaker check → try fallback
        ├── 5. Calculate cost (input tokens x price + output tokens x price)
        ├── 6. Log usage to SQL
        ├── 7. Store in response cache (if enabled)
        └── 8. Return response + cost breakdown
```

---

## 5. Authentication & Authorization

### gRPC API (AgentRuntimeService → ModelGatewayService)

- **mTLS** for service-to-service authentication.
- **API key** via gRPC metadata (validated by `ServiceAuthInterceptor`).
- No user-facing authentication — internal service only.

### Azure OpenAI Authentication

- **API key** retrieved from Azure Key Vault per model deployment.
- **Managed Identity** supported as alternative (preferred for production).

---

## 6. Database Schema

> Full database schema, model configuration tables, and retention policy are documented in [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md).

### Summary

| Table | Purpose |
|---|---|
| `ModelUsageLogs` | Per-invocation log: tokens, cost, latency, model, tenant |
| `ModelConfigurations` | Available models, pricing, endpoints, rate limits |
| `ModelFallbackChains` | Fallback routing chains per model |

---

## 7. Message Queues & Events

ModelGatewayService does **not** publish or subscribe to Service Bus events. It is a purely synchronous service called via gRPC. All event publishing happens in AgentRuntimeService.

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Rate Limit |
|---|---|---|---|---|
| Azure OpenAI | LLM invocation | API key / Managed Identity | 60s | Per-deployment (varies) |
| Azure Key Vault | API key and endpoint retrieval | Managed Identity | 10s | 25 req/s |
| Redis | Rate limits, response cache | Connection string (Key Vault) | 5s | N/A |
| Azure SQL | Usage log storage | Connection string (Key Vault) | 30s | N/A |

### Azure OpenAI Retry Configuration

```csharp
// Polly resilience pipeline for Azure OpenAI calls
builder.AddResilienceHandler("openai-resilience", pipeline =>
{
    pipeline
        .AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            Delay = TimeSpan.FromSeconds(2),
            BackoffType = DelayBackoffType.Exponential,
            ShouldHandle = args => ValueTask.FromResult(
                args.Outcome.Result?.StatusCode is
                    HttpStatusCode.TooManyRequests or    // 429
                    HttpStatusCode.ServiceUnavailable or  // 503
                    HttpStatusCode.InternalServerError)   // 500
        })
        .AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(60),
            MinimumThroughput = 10,
            BreakDuration = TimeSpan.FromSeconds(30)
        })
        .AddTimeout(TimeSpan.FromSeconds(60));
});
```

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "ConnectionStrings": {
    "ModelGatewayDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}"
  },
  "KeyVault": {
    "Uri": "{{AZURE_KEY_VAULT_URI}}"
  },
  "ModelProviders": {
    "AzureOpenAI": {
      "Deployments": [
        {
          "Name": "gpt-4o",
          "Endpoint": "https://smartsphere-eastus.openai.azure.com/",
          "SecretName": "openai-eastus-key",
          "Region": "EastUS",
          "Priority": 1
        },
        {
          "Name": "gpt-4o",
          "Endpoint": "https://smartsphere-westeurope.openai.azure.com/",
          "SecretName": "openai-westeurope-key",
          "Region": "WestEurope",
          "Priority": 2
        },
        {
          "Name": "gpt-4o-mini",
          "Endpoint": "https://smartsphere-eastus.openai.azure.com/",
          "SecretName": "openai-eastus-key",
          "Region": "EastUS",
          "Priority": 3
        }
      ]
    }
  },
  "Pricing": {
    "gpt-4o": {
      "InputPricePer1KTokens": 0.005,
      "OutputPricePer1KTokens": 0.015
    },
    "gpt-4o-mini": {
      "InputPricePer1KTokens": 0.00015,
      "OutputPricePer1KTokens": 0.0006
    }
  },
  "RateLimiting": {
    "DefaultRequestsPerMinutePerTenant": 60,
    "DefaultTokensPerMinutePerTenant": 100000
  },
  "Caching": {
    "Enabled": false,
    "DefaultTtlMinutes": 60,
    "MaxCachedResponseSizeBytes": 10240
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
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

### Error Classification

| Error Type | gRPC Status | Action |
|---|---|---|
| Invalid model name | `INVALID_ARGUMENT` | Return immediately |
| Missing required messages | `INVALID_ARGUMENT` | Return immediately |
| Tenant rate limit exceeded | `RESOURCE_EXHAUSTED` | Return with retry-after hint |
| Model rate limit (429) | `RESOURCE_EXHAUSTED` | Retry with backoff, then fallback |
| Model unavailable (503) | `UNAVAILABLE` | Retry, then fallback |
| All models failed | `UNAVAILABLE` | Return after all fallbacks exhausted |
| Content filter triggered | `PERMISSION_DENIED` | Return Azure OpenAI content filter details |
| Context length exceeded | `INVALID_ARGUMENT` | Return with max context length info |
| Key Vault failure | `INTERNAL` | Log and return generic error |

### Fallback Decision Matrix

```
Primary model returns 429/503
  → Check circuit breaker
    → If open: skip to fallback
    → If closed: retry (3 attempts)
      → Still failing: open circuit, try fallback 1
        → Fallback 1 fails: try fallback 2
          → All fail: return UNAVAILABLE to caller
```

---

## 11. Logging & Monitoring

### Health Checks

```csharp
/// <summary>
/// Registers all ModelGatewayService health checks: SQL Server, Redis, Key Vault, and Azure OpenAI endpoint.
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddModelGatewayServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("ModelGatewayDb")!,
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
Log.Information("Model invoked: Model={ModelName}, Region={Region}, InputTokens={Input}, OutputTokens={Output}, Cost={Cost:F6}, Duration={Duration}ms",
    modelName, region, inputTokens, outputTokens, cost, durationMs);
Log.Warning("Model fallback triggered: Primary={PrimaryModel} → Fallback={FallbackModel}, Reason={Reason}",
    primary, fallback, reason);
Log.Error("All models failed for tenant {TenantId}: {ErrorMessage}", tenantId, errorMessage);
```

### Dashboard Alerts

- Model invocation P99 > 10s → Alert
- Fallback trigger rate > 20% → Alert
- All models unavailable for any tenant → Critical alert
- Cost anomaly (daily cost > 200% of average) → Alert

---

## 12. Performance & Scalability

### Caching Strategy

```csharp
// Cache keys
"model:ratelimit:{tenantId}:{modelName}:rpm"    → Request count per minute (sliding window)
"model:ratelimit:{tenantId}:{modelName}:tpm"    → Token count per minute
"model:config:{modelName}"                       → Model configuration (15 min TTL)
"model:response:{hash}"                          → Cached response (configurable TTL, default 60 min)
"model:secret:{secretName}"                      → API key (60 min TTL)
```

### Response Cache

- Cache key is a hash of: `model_name + messages (serialized) + temperature + max_tokens + tools`.
- Only cache when: temperature = 0 AND no tool calls AND caching enabled for the model.
- Maximum cached response size: 10KB.
- Cache hit returns `cost = 0` (no model invocation).

### Scaling Notes

- Stateless service — scale horizontally.
- Redis-based rate limits work across all instances.
- Consider separate Azure OpenAI deployments per region for geographic routing.
- Monitor Azure OpenAI TPM (tokens per minute) limits and auto-scale accordingly.

---

## 13. Security Best Practices

1. **Never log prompts or completions** — Only log token counts and costs. Full content stays in AgentRuntimeService.
2. **API key rotation** — Support automatic key rotation via Key Vault. Cache TTL ensures new keys propagate within 60 minutes.
3. **Content filtering** — Respect Azure OpenAI content filters. Log filter triggers for compliance.
4. **Tenant isolation** — Rate limits are per-tenant. One tenant cannot exhaust another's quota.
5. **No secrets in config** — All model API keys from Key Vault.
6. **Response sanitization** — Strip any model provider metadata from responses before returning to caller.

---

## 14. Testing Strategy

### Unit Tests

- Test model routing logic (primary → fallback chain).
- Test cost calculation (various models, token counts).
- Test rate limiting logic.
- Test cache key generation and hit/miss paths.
- Mock: `IModelProvider`, `ICacheService`, `IModelUsageRepository`.

### Integration Tests

- Test against Azure OpenAI sandbox/test deployments.
- Test circuit breaker opening and recovery with simulated failures.
- Test rate limiting across concurrent requests.
- Use Testcontainers for SQL Server and Redis.

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Domain (pricing, routing) | 95% |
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
| Namespace | `SmartSphere.GenAgent.ModelGatewayService.{Layer}` | `SmartSphere.GenAgent.ModelGatewayService.Domain` |
| Interface | `I` prefix | `IModelProvider`, `IModelRouter` |
| Provider | `{ProviderName}ModelProvider` | `AzureOpenAIModelProvider` |
| Configuration | `{Model}Config` | `ModelDeploymentConfig` |

### Project Structure

```
ModelGatewayService.Domain/
├── Entities/
│   ├── ModelUsageLog.cs
│   ├── ModelConfiguration.cs
│   └── ModelFallbackChain.cs
├── Interfaces/
│   ├── IModelProvider.cs
│   ├── IModelRouter.cs
│   ├── IModelUsageRepository.cs
│   └── ICostCalculator.cs
├── ValueObjects/
│   ├── ModelPricing.cs
│   └── TokenUsage.cs
└── Exceptions/
    ├── ModelUnavailableException.cs
    ├── RateLimitExceededException.cs
    └── ContentFilterException.cs

ModelGatewayService.Application/
├── Invocation/
│   ├── ModelInvocationHandler.cs
│   ├── StreamingInvocationHandler.cs
│   └── InvocationPipeline.cs
├── Routing/
│   ├── IModelRouter.cs
│   └── PriorityFallbackRouter.cs
├── Caching/
│   ├── ResponseCacheService.cs
│   └── CacheKeyGenerator.cs
├── CostCalculation/
│   └── TokenBasedCostCalculator.cs
└── DTOs/
    ├── InvocationResultDto.cs
    └── CostBreakdownDto.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| All model calls returning `UNAVAILABLE` | Azure OpenAI outage or API key expired | Check Azure OpenAI status page; verify Key Vault secrets |
| High cost anomalies | Misconfigured pricing or unexpected high-token requests | Review `ModelUsageLogs`; verify pricing config; check for prompt injection |
| Rate limit errors for all tenants | Global rate limit too low or Azure OpenAI TPM exhausted | Increase TPM limit on Azure OpenAI deployment; scale deployments |
| Cache not working | Caching disabled or temperature > 0 | Verify `Caching.Enabled = true`; caching only works with `temperature = 0` |
| Fallback chain not triggering | Circuit breaker thresholds too high | Lower `MinimumThroughput` or `FailureRatio` for faster detection |
| Slow responses | Azure OpenAI region latency or large context | Route to nearest region; reduce conversation context window |

---

## 18. Notes for AI Agents

### When generating code for ModelGatewayService:

1. **Phase 2 service** — This service does not exist in Phase 1. Code should be designed for future implementation.
2. **Never log prompts** — Prompts and completions contain user data. Log only token counts, costs, and model metadata.
3. **Use Microsoft.Extensions.AI** — Abstract model providers behind `IChatClient` for provider-agnostic code.
4. **Cost calculation is critical** — Every invocation must calculate and return accurate cost. Use the pricing configuration, not hardcoded values.
5. **Fallback is essential** — Every model invocation must have a fallback chain. Never return `UNAVAILABLE` without trying all fallbacks.
6. **Rate limiting is per-tenant** — Use Redis sliding window counters. Check both RPM (requests) and TPM (tokens).
7. **Response caching is optional** — Only enable for deterministic requests (temperature = 0, no tools). Default to disabled.
8. **Streaming support** — `InvokeModelStream` must stream chunks back to the caller as they arrive from the model provider.
9. **Timeout handling** — Azure OpenAI can take up to 60 seconds for complex requests. Default timeout is 60s.
10. **Circuit breaker per deployment** — Each model deployment (region + model) has its own circuit breaker state.

### Common pitfalls:

- **Do NOT** hardcode model pricing — Always read from configuration. Pricing changes frequently.
- **Do NOT** cache responses with `temperature > 0` — Non-deterministic responses should not be cached.
- **Do NOT** ignore `finish_reason` — Check if the model stopped due to `max_tokens`, `content_filter`, or `stop`.
- **Do NOT** exceed Azure OpenAI context limits — Validate total token count before sending.
- **Do NOT** retry on `content_filter` errors — These are not transient; retrying will get the same result.

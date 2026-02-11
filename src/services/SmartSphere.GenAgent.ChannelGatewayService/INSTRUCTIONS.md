# SmartSphere.GenAgent.ChannelGatewayService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the ChannelGatewayService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**ChannelGatewayService** is the unified entry point for ALL external communication channels in the SmartSphere.GenAgent Multi-Agent Platform. Every phone call, web chat message, WhatsApp message, and SMS that enters the platform flows through this gateway.

### Core Responsibilities

| Capability | Description |
|---|---|
| Channel Ingestion | Accept webhooks from Twilio (voice/SMS), WhatsApp Business API, and custom web chat clients |
| Payload Normalization | Transform channel-specific payloads into a unified `ChannelRequest` internal format |
| Tenant Validation | Validate tenant identity and active status via gRPC call to `TenantService.ValidateTenant` |
| Quota Enforcement | Check tenant quota via gRPC call to `TenantService.CheckQuota` — if exceeded, reject request and trigger billing email |
| Rate Limiting | Apply per-tenant rate limits using configuration from `TenantService.GetRateLimitConfig`, enforced via Redis sliding-window counters |
| Request Routing | Forward normalized `ChannelRequest` to `AgentRuntimeService` via gRPC |
| Response Formatting | Transform `AgentRuntimeService` response back to channel-specific format (Twilio TwiML, WhatsApp template, JSON for web chat) |
| Event Publishing | Publish `RequestReceived` and `RequestRejected` events to Azure Service Bus topic `gateway-events` |
| Cost Tracking | Attach correlation ID and estimated cost metadata to every request flowing through the gateway |

### Consumers / Callers

- **Twilio** — Sends webhooks for incoming phone calls and SMS
- **WhatsApp Business API** — Sends webhooks for incoming WhatsApp messages
- **Web Chat SPA** — Sends HTTP requests with JWT authentication
- **AgentRuntimeService** — Receives normalized requests via gRPC (downstream)
- **TenantService** — Called via gRPC for validation, quota, and rate-limit configuration

### This Service Is Stateless

ChannelGatewayService **has NO database**. All state lives in Redis (rate-limit counters, short-term caches) and is ephemeral. Persistent data is owned by TenantService (quotas) and AgentRuntimeService (sessions).

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.ChannelGatewayService/
├── src/
│   ├── ChannelGateway.API/               # Minimal API endpoints, middleware, Program.cs
│   ├── ChannelGateway.Core/              # Channel abstractions, normalization, routing logic
│   ├── ChannelGateway.Infrastructure/    # gRPC clients, Redis, Service Bus publisher
│   └── ChannelGateway.Contracts/         # Shared DTOs, event contracts, proto references
├── tests/
│   ├── ChannelGateway.UnitTests/
│   ├── ChannelGateway.IntegrationTests/
│   └── ChannelGateway.ContractTests/
├── Dockerfile
├── deployment.yaml
└── ChannelGatewayService.sln
```

### Key Patterns

- **Strategy Pattern** — Each channel (Twilio, WhatsApp, WebChat) implements `IChannelAdapter` for ingestion and response formatting. New channels are added by implementing the interface.
- **Pipeline Pattern** — Each request flows through: Authenticate → Normalize → Validate Tenant → Check Quota → Rate Limit → Route → Format Response.
- **Factory Pattern** — `ChannelAdapterFactory` resolves the correct `IChannelAdapter` based on the incoming webhook route.
- **Circuit Breaker** — gRPC calls to downstream services (TenantService, AgentRuntimeService) use Polly circuit breakers.
- **Result Pattern** — All pipeline steps return `Result<T>` to avoid exceptions for expected failures (invalid tenant, quota exceeded, rate limited).
- **Outbox Pattern** — Events are published to Service Bus via a lightweight in-memory outbox with retry. Since this service has no database, the outbox is Redis-backed (not SQL-backed).

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| API Framework | ASP.NET Core (Minimal APIs) | 10.0 |
| gRPC Client | Grpc.Net.Client | 2.67.x |
| Caching / Rate Limiting | StackExchange.Redis | 2.8.x |
| Messaging | Azure.Messaging.ServiceBus | 7.18.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| Resilience | Microsoft.Extensions.Http.Resilience (Polly) | 9.0.x |
| Validation | FluentValidation | 11.10.x |
| Mapping | Mapster | 7.4.x |
| Health Checks | AspNetCore.HealthChecks.Redis | 8.0.x |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Testing | WireMock.Net | 1.6.x |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.CostTracking | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Security | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Messaging | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.gRPC | latest |

---

## 4. Inter-Service Communication

### Communication Map

| Direction | Protocol | Details |
|---|---|---|
| External Channels → ChannelGatewayService | HTTP Webhooks | See [`HTTP_API.md`](./HTTP_API.md) for webhook endpoints |
| ChannelGatewayService → TenantService | gRPC (client) | `ValidateTenant`, `CheckQuota`, `GetRateLimitConfig` |
| ChannelGatewayService → AgentRuntimeService | gRPC (client) | `ProcessRequest` — send normalized request, receive agent response |
| ChannelGatewayService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas |
| ChannelGatewayService → Redis | Rate Limiting | Sliding-window counters per tenant |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Webhook endpoints for Twilio, WhatsApp, Web Chat; health endpoints |
| [`GRPC_API.md`](./GRPC_API.md) | gRPC client contracts consumed from TenantService and AgentRuntimeService |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic config, event contracts (`RequestReceived`, `RequestRejected`) |

### Communication Flow Summary

```
Twilio ──webhook──► ChannelGatewayService ──gRPC──► TenantService (Validate + Quota + RateLimit)
WhatsApp ──webhook──►        │                          │
WebChat ──HTTP POST──►       │                          ▼
                             │                  If quota exceeded → reject + email
                             │
                             ├──gRPC──► AgentRuntimeService (ProcessRequest)
                             │                          │
                             │                          ▼
                             │                  Agent response returned
                             │
                             ├──Service Bus──► gateway-events topic (RequestReceived / RequestRejected)
                             │
                             ▼
                     Format response back to channel-specific format
```

---

## 5. Authentication & Authorization

### Webhook Authentication (Channel-Specific)

Each channel has its own authentication mechanism. The `IChannelAdapter` interface includes an `AuthenticateAsync` method.

| Channel | Auth Method | Implementation |
|---|---|---|
| Twilio (Voice/SMS) | Twilio request signature validation (`X-Twilio-Signature`) | Validate HMAC-SHA1 using Twilio Auth Token |
| WhatsApp Business API | Webhook verification token + payload signature (`X-Hub-Signature-256`) | Validate HMAC-SHA256 using App Secret |
| Web Chat | JWT bearer token (Azure AD / Entra ID) | `Microsoft.Identity.Web` validates JWT; extract `tenant_id` claim |

```csharp
public interface IChannelAdapter
{
    string ChannelType { get; } // "twilio-voice", "twilio-sms", "whatsapp", "webchat"
    Task<Result<bool>> AuthenticateAsync(HttpContext context);
    Task<Result<ChannelRequest>> NormalizeAsync(HttpContext context);
    Task<IResult> FormatResponseAsync(AgentResponse agentResponse, HttpContext context);
}

// Twilio signature validation example
public class TwilioChannelAdapter : IChannelAdapter
{
    public async Task<Result<bool>> AuthenticateAsync(HttpContext context)
    {
        var signature = context.Request.Headers["X-Twilio-Signature"].FirstOrDefault();
        if (string.IsNullOrEmpty(signature))
            return Result<bool>.Failure("Missing Twilio signature");

        var validator = new RequestValidator(_twilioAuthToken);
        var requestUrl = $"{context.Request.Scheme}://{context.Request.Host}{context.Request.Path}";
        var parameters = await ReadFormDataAsync(context);

        return validator.Validate(requestUrl, parameters, signature)
            ? Result<bool>.Success(true)
            : Result<bool>.Failure("Invalid Twilio signature");
    }
}
```

### gRPC Client Authentication (Service-to-Service)

- **mTLS** for transport-level authentication.
- **API key** passed via gRPC metadata (`x-api-key` header).
- `Platform.gRPC` provides `ServiceAuthCallCredentials` for automatic key injection.

```csharp
// gRPC client configuration in Program.cs
builder.Services.AddGrpcClient<TenantGrpc.TenantGrpcClient>(options =>
{
    options.Address = new Uri(builder.Configuration["GrpcClients:TenantService"]!);
})
.AddCallCredentials(ServiceAuthCallCredentials.Create(builder.Configuration))
.AddStandardResilienceHandler(); // Polly retry + circuit breaker
```

---

## 6. Database Schema

> **This service has NO database.** ChannelGatewayService is fully stateless. All persistent state is owned by upstream/downstream services:
>
> - **Tenant data** → TenantService
> - **Session state** → AgentRuntimeService (Redis + SQL)
> - **Rate limit counters** → Redis (ephemeral)
>
> No `DATABASE_SCHEMA.md` companion file exists for this service.

---

## 7. Message Queues & Events

> Full event contracts, C# record definitions, and Service Bus configuration are documented in [`EVENTS.md`](./EVENTS.md).

### Overview

ChannelGatewayService **publishes** events to the `gateway-events` Service Bus topic. It does not subscribe to any topics (it receives tenant config changes via gRPC calls with Redis caching instead).

### Events Published

| Event | When | Purpose |
|---|---|---|
| `RequestReceived` | Every valid request enters the pipeline | Analytics, audit trail, dashboards |
| `RequestRejected` | Request rejected (invalid tenant, quota exceeded, rate limited) | Alerting, billing notifications, analytics |

### Publishing Strategy

Since this service has no database, events are published directly to Service Bus with retry. A lightweight in-memory buffer ensures transient failures don't lose events.

```csharp
// Fire-and-forget with retry — events are best-effort for analytics
await _eventPublisher.PublishAsync(new RequestReceivedEvent
{
    TenantId = channelRequest.TenantId,
    Channel = channelRequest.ChannelType,
    CorrelationId = correlationId,
    Timestamp = DateTimeOffset.UtcNow
});
```

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Retry Policy |
|---|---|---|---|---|
| TenantService (gRPC) | Tenant validation, quota check, rate-limit config | mTLS + API key | 5s | 3 retries, exponential backoff, circuit breaker (5 failures → 30s open) |
| AgentRuntimeService (gRPC) | Forward normalized request for agent processing | mTLS + API key | 120s | 2 retries on transient errors, circuit breaker |
| Redis | Rate-limit counters, cached tenant data | Connection string (Key Vault) | 3s | 2 retries, 500ms delay |
| Azure Service Bus | Event publishing | Connection string (Key Vault) | 10s | 5 retries, exponential backoff |
| Azure Key Vault | Secret retrieval at startup | Managed Identity | 10s | Built-in SDK retry |
| Twilio API | Outbound response delivery (TwiML) | Auth Token (Key Vault) | 10s | 2 retries |
| WhatsApp Business API | Outbound message delivery | Bearer token (Key Vault) | 10s | 2 retries |

### gRPC Client Resilience Configuration

```csharp
// Resilience pipeline for TenantService gRPC client
builder.Services.AddGrpcClient<TenantGrpc.TenantGrpcClient>(options =>
{
    options.Address = new Uri(builder.Configuration["GrpcClients:TenantService"]!);
})
.AddStandardResilienceHandler(options =>
{
    options.Retry.MaxRetryAttempts = 3;
    options.Retry.Delay = TimeSpan.FromMilliseconds(500);
    options.CircuitBreaker.FailureRatio = 0.5;
    options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
    options.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(30);
    options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(5);
});

// Longer timeout for AgentRuntime (LLM calls)
builder.Services.AddGrpcClient<AgentRuntimeGrpc.AgentRuntimeGrpcClient>(options =>
{
    options.Address = new Uri(builder.Configuration["GrpcClients:AgentRuntimeService"]!);
})
.AddStandardResilienceHandler(options =>
{
    options.Retry.MaxRetryAttempts = 2;
    options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(120);
    options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(300);
});
```

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "GrpcClients": {
    "TenantService": "https://tenant-service:5001",
    "AgentRuntimeService": "https://agent-runtime:5001"
  },
  "ConnectionStrings": {
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "GatewayEventsTopic": "gateway-events"
  },
  "Channels": {
    "Twilio": {
      "AuthToken": "{{from-keyvault}}",
      "WebhookBasePath": "/webhooks/twilio",
      "EnableSignatureValidation": true
    },
    "WhatsApp": {
      "AppSecret": "{{from-keyvault}}",
      "VerifyToken": "{{from-keyvault}}",
      "WebhookBasePath": "/webhooks/whatsapp",
      "ApiBaseUrl": "https://graph.facebook.com/v21.0"
    },
    "WebChat": {
      "AzureAd": {
        "Instance": "https://login.microsoftonline.com/",
        "TenantId": "{{AZURE_AD_TENANT_ID}}",
        "ClientId": "{{AZURE_AD_CLIENT_ID}}",
        "Audience": "api://smartsphere-channel-gateway"
      }
    }
  },
  "RateLimiting": {
    "DefaultRequestsPerMinute": 60,
    "DefaultRequestsPerHour": 1000,
    "SlidingWindowSegments": 6,
    "CacheConfigTtlMinutes": 5
  },
  "Redis": {
    "InstanceName": "ChannelGateway:",
    "RateLimitKeyPrefix": "ratelimit:",
    "TenantCacheKeyPrefix": "tenantcache:"
  },
  "FeatureFlags": {
    "EnableWhatsAppChannel": true,
    "EnableTwilioVoiceChannel": true,
    "EnableTwilioSmsChannel": true,
    "EnableWebChatChannel": true,
    "EnableStrictQuotaEnforcement": true
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Grpc": "Information",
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

### Request Pipeline Error Handling

Each step in the pipeline returns `Result<T>`. Failures short-circuit the pipeline and return an appropriate channel-specific error response.

```csharp
public class RequestPipeline
{
    public async Task<IResult> ProcessAsync(HttpContext context, IChannelAdapter adapter)
    {
        // Step 1: Authenticate channel webhook
        var authResult = await adapter.AuthenticateAsync(context);
        if (!authResult.IsSuccess)
            return Results.Unauthorized();

        // Step 2: Normalize to ChannelRequest
        var normalizeResult = await adapter.NormalizeAsync(context);
        if (!normalizeResult.IsSuccess)
            return Results.BadRequest(new ApiError { Code = "INVALID_PAYLOAD", Message = normalizeResult.Error });

        var request = normalizeResult.Value;
        var correlationId = CorrelationIdGenerator.Generate();

        // Step 3: Validate tenant
        var tenantResult = await _tenantClient.ValidateTenantAsync(request.TenantId, correlationId);
        if (!tenantResult.IsValid)
        {
            await _eventPublisher.PublishAsync(new RequestRejectedEvent
            {
                TenantId = request.TenantId,
                Reason = "InvalidTenant",
                CorrelationId = correlationId
            });
            return Results.StatusCode(403);
        }

        // Step 4: Check quota
        var quotaResult = await _tenantClient.CheckQuotaAsync(request.TenantId, request.EstimatedCost, correlationId);
        if (!quotaResult.IsAllowed)
        {
            await _eventPublisher.PublishAsync(new RequestRejectedEvent
            {
                TenantId = request.TenantId,
                Reason = "QuotaExceeded",
                CorrelationId = correlationId
            });
            return Results.Json(new { error = "Quota exceeded" }, statusCode: 429);
        }

        // Step 5: Rate limit check
        var rateLimitResult = await _rateLimiter.CheckAsync(request.TenantId);
        if (!rateLimitResult.IsAllowed)
        {
            await _eventPublisher.PublishAsync(new RequestRejectedEvent
            {
                TenantId = request.TenantId,
                Reason = "RateLimited",
                CorrelationId = correlationId
            });
            return Results.Json(
                new { error = "Rate limit exceeded", retryAfter = rateLimitResult.RetryAfterSeconds },
                statusCode: 429);
        }

        // Step 6: Route to AgentRuntimeService
        var agentResponse = await _agentRuntimeClient.ProcessRequestAsync(request, correlationId);

        // Step 7: Publish success event
        await _eventPublisher.PublishAsync(new RequestReceivedEvent
        {
            TenantId = request.TenantId,
            Channel = request.ChannelType,
            CorrelationId = correlationId
        });

        // Step 8: Format channel-specific response
        return await adapter.FormatResponseAsync(agentResponse, context);
    }
}
```

### Validation

```csharp
public class ChannelRequestValidator : AbstractValidator<ChannelRequest>
{
    public ChannelRequestValidator()
    {
        RuleFor(x => x.TenantId)
            .NotEmpty().WithMessage("Tenant ID is required.");

        RuleFor(x => x.ChannelType)
            .NotEmpty()
            .Must(ct => ChannelTypes.All.Contains(ct))
            .WithMessage("Unsupported channel type.");

        RuleFor(x => x.Content)
            .NotEmpty().WithMessage("Message content is required.")
            .MaximumLength(10000).WithMessage("Message content must not exceed 10,000 characters.");

        RuleFor(x => x.SenderIdentifier)
            .NotEmpty().WithMessage("Sender identifier is required.");
    }
}
```

### Standardized Error Response

```csharp
public record ApiError
{
    public string Code { get; init; } = string.Empty;
    public string Message { get; init; } = string.Empty;
    public string? TraceId { get; init; }
    public int? RetryAfterSeconds { get; init; }
}
// HTTP 400 → invalid payload
// HTTP 401 → webhook signature invalid / JWT expired
// HTTP 403 → invalid or inactive tenant
// HTTP 429 → quota exceeded or rate limited (includes RetryAfter)
// HTTP 502 → downstream service unavailable (AgentRuntime / TenantService)
// HTTP 500 → unexpected error (logged, generic message returned)
```

---

## 11. Logging & Monitoring

### Health Checks

Register all health checks in a single extension method.

```csharp
/// <summary>
/// Registers all ChannelGatewayService health checks: Redis, TenantService gRPC, AgentRuntime gRPC.
/// Call this once in Program.cs via builder.Services.AddChannelGatewayHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddChannelGatewayHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddCheck<TenantServiceGrpcHealthCheck>(
                "tenant-service-grpc",
                tags: ["grpc", "ready"])
            .AddCheck<AgentRuntimeGrpcHealthCheck>(
                "agent-runtime-grpc",
                tags: ["grpc", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "gateway-events",
                name: "servicebus",
                tags: ["messaging", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddChannelGatewayHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // liveness
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // readiness
```

### Structured Logging

```csharp
Log.Information("Request received: Channel={Channel} TenantId={TenantId} CorrelationId={CorrelationId}",
    channelType, tenantId, correlationId);

Log.Warning("Quota exceeded for tenant {TenantId}: Usage={Usage} Limit={Limit} CorrelationId={CorrelationId}",
    tenantId, usage, limit, correlationId);

Log.Warning("Rate limit hit for tenant {TenantId}: {RequestsPerMinute} RPM exceeded CorrelationId={CorrelationId}",
    tenantId, rpm, correlationId);

Log.Error(ex, "AgentRuntimeService call failed for CorrelationId={CorrelationId}", correlationId);
```

### Dashboard Alerts

- Request rejection rate > 10% → Alert
- gRPC client P99 latency to TenantService > 100ms → Alert
- gRPC client P99 latency to AgentRuntimeService > 60s → Alert
- Circuit breaker open on any downstream service → PagerDuty
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Caching Strategy

```csharp
// Cache keys
"tenantcache:{tenantId}:valid"       → Tenant validation result (15 min TTL)
"tenantcache:{tenantId}:ratelimit"   → Rate limit config (5 min TTL)
"ratelimit:{tenantId}:rpm"           → Sliding window counter — requests per minute
"ratelimit:{tenantId}:rph"           → Sliding window counter — requests per hour
"ratelimit:{tenantId}:concurrent"    → Active request counter (INCR on entry, DECR on exit)
```

### Rate Limiting Implementation

```csharp
public class RedisSlidingWindowRateLimiter : IRateLimiter
{
    /// <summary>
    /// Sliding window rate limit using Redis sorted sets.
    /// Key: ratelimit:{tenantId}:rpm
    /// Members: request timestamps (score = Unix timestamp in ms)
    /// On each request: ZREMRANGEBYSCORE to remove expired, ZCARD to count, ZADD to add.
    /// </summary>
    public async Task<RateLimitResult> CheckAsync(Guid tenantId)
    {
        var key = $"ratelimit:{tenantId}:rpm";
        var now = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
        var windowStart = now - 60_000; // 1 minute window

        var batch = _redis.CreateBatch();
        batch.SortedSetRemoveRangeByScoreAsync(key, 0, windowStart);
        var countTask = batch.SortedSetLengthAsync(key);
        batch.Execute();

        var currentCount = await countTask;
        var config = await _configCache.GetRateLimitConfigAsync(tenantId);

        if (currentCount >= config.RequestsPerMinute)
            return RateLimitResult.Denied(retryAfterSeconds: 60 - (int)((now - windowStart) / 1000));

        await _redis.SortedSetAddAsync(key, now.ToString(), now);
        await _redis.KeyExpireAsync(key, TimeSpan.FromMinutes(2));

        return RateLimitResult.Allowed((int)(config.RequestsPerMinute - currentCount - 1));
    }
}
```

### Scaling Considerations

- **Horizontal scaling** — Service is stateless; add replicas behind a load balancer.
- **Connection pooling** — gRPC channels are reused across requests (singleton per target service).
- **Async response streaming** — For voice channels, AgentRuntimeService can stream tokens; ChannelGateway forwards the stream.
- **Request timeout** — Default 120s for AgentRuntime calls (LLM inference can be slow); 5s for TenantService calls.
- **Redis connection multiplexing** — Single `ConnectionMultiplexer` shared across the application.

---

## 13. Security Best Practices

1. **Webhook signature verification** — Every incoming webhook is cryptographically verified before processing. Never trust unverified payloads.
2. **Never store secrets in appsettings** — All secrets (Twilio auth token, WhatsApp app secret, API keys) come from Azure Key Vault.
3. **Input sanitization** — All incoming payloads are validated via FluentValidation before entering the pipeline.
4. **No sensitive data in logs** — Phone numbers, message content, and user identifiers are masked in structured logs.
5. **HTTPS only** — All webhook endpoints require HTTPS. HSTS headers enforced.
6. **Tenant isolation** — Each request is scoped to a tenant. Cross-tenant data access is impossible at this layer.
7. **Rate limiting** — Protects downstream services from abuse. Per-tenant, per-channel limits.
8. **DDoS protection** — Rely on Azure Front Door / Application Gateway for L7 DDoS protection. Service-level rate limiting provides application-layer protection.
9. **mTLS for service-to-service** — All gRPC calls use mutual TLS.
10. **Correlation IDs** — Every request gets a unique correlation ID propagated through all downstream calls for tracing.

---

## 14. Testing Strategy

### Unit Tests (ChannelGateway.UnitTests)

- Test each `IChannelAdapter` implementation (authentication, normalization, response formatting).
- Test `RequestPipeline` with mocked gRPC clients and Redis.
- Test rate-limiter logic with mocked Redis.
- Test channel-specific payload parsing (Twilio form data, WhatsApp JSON, WebChat JWT).

```csharp
[Fact]
public async Task TwilioAdapter_ValidSignature_ReturnsSuccess()
{
    // Arrange
    var adapter = new TwilioChannelAdapter(_twilioConfig);
    var context = CreateMockHttpContext(
        signature: GenerateValidSignature(url, formData, authToken),
        formData: new Dictionary<string, string> { ["Body"] = "Hello", ["From"] = "+1234567890" }
    );

    // Act
    var result = await adapter.AuthenticateAsync(context);

    // Assert
    result.IsSuccess.Should().BeTrue();
}

[Fact]
public async Task Pipeline_QuotaExceeded_ReturnsHttp429AndPublishesEvent()
{
    // Arrange
    _tenantClient.ValidateTenantAsync(Arg.Any<Guid>(), Arg.Any<string>())
        .Returns(new ValidateTenantResponse { IsValid = true, IsActive = true });
    _tenantClient.CheckQuotaAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<string>())
        .Returns(new CheckQuotaResponse { IsAllowed = false, DenialReason = "Monthly quota exceeded" });

    // Act
    var result = await _pipeline.ProcessAsync(context, adapter);

    // Assert
    result.Should().BeOfType<JsonHttpResult>(); // 429
    await _eventPublisher.Received(1).PublishAsync(
        Arg.Is<RequestRejectedEvent>(e => e.Reason == "QuotaExceeded"));
}
```

### Integration Tests (ChannelGateway.IntegrationTests)

- Use WireMock.Net to mock Twilio/WhatsApp webhook payloads.
- Use Testcontainers for Redis.
- Test full webhook → pipeline → gRPC mock → response flow.
- Test rate limiting with realistic Redis operations.

### Contract Tests (ChannelGateway.ContractTests)

- Verify gRPC proto compatibility with TenantService and AgentRuntimeService.
- Verify event schema compatibility for `gateway-events` topic.

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Core (Adapters, Pipeline) | 90% |
| Infrastructure (gRPC clients, Redis) | 75% |
| API (Endpoints, Middleware) | 80% (integration tests) |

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
| Namespace | `SmartSphere.GenAgent.ChannelGateway.{Layer}` | `SmartSphere.GenAgent.ChannelGateway.Core` |
| Channel Adapter | `{Channel}ChannelAdapter` | `TwilioChannelAdapter`, `WhatsAppChannelAdapter` |
| Interface | `I` prefix | `IChannelAdapter`, `IRateLimiter` |
| Event | `{Noun}{Verb}Event` | `RequestReceivedEvent`, `RequestRejectedEvent` |
| Configuration | `{Feature}Options` | `TwilioOptions`, `RateLimitingOptions` |
| gRPC Client Wrapper | `I{Service}Client` | `ITenantServiceClient`, `IAgentRuntimeClient` |

### Project Structure (Core layer)

```
ChannelGateway.Core/
├── Channels/
│   ├── IChannelAdapter.cs
│   ├── IChannelAdapterFactory.cs
│   ├── Twilio/
│   │   ├── TwilioVoiceAdapter.cs
│   │   ├── TwilioSmsAdapter.cs
│   │   └── TwilioSignatureValidator.cs
│   ├── WhatsApp/
│   │   ├── WhatsAppAdapter.cs
│   │   └── WhatsAppSignatureValidator.cs
│   └── WebChat/
│       └── WebChatAdapter.cs
├── Models/
│   ├── ChannelRequest.cs
│   ├── AgentResponse.cs
│   └── RateLimitResult.cs
├── Pipeline/
│   ├── RequestPipeline.cs
│   └── PipelineStep.cs
├── RateLimiting/
│   ├── IRateLimiter.cs
│   └── RedisSlidingWindowRateLimiter.cs
└── Interfaces/
    ├── ITenantServiceClient.cs
    ├── IAgentRuntimeClient.cs
    └── IEventPublisher.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| Twilio webhooks return 401 | Signature validation failing | Verify Twilio Auth Token in Key Vault matches Twilio console; ensure URL matches exactly (no trailing slash differences) |
| WhatsApp webhooks not arriving | Webhook URL not registered or verification token mismatch | Re-register webhook URL in Meta Business Manager; verify `VerifyToken` in config |
| Web chat 401 errors | JWT token expired or audience mismatch | Check Azure AD `ClientId` and `Audience` in config; verify token issuer |
| Requests rejected with 429 (quota) | Tenant quota exceeded | Check tenant usage in TenantService; increase quota or wait for billing period reset |
| Requests rejected with 429 (rate limit) | Per-tenant rate limit exceeded | Check rate limit config via TenantService; verify Redis sliding window is working |
| Slow responses (>30s) | AgentRuntimeService LLM calls slow | Check AgentRuntime logs; consider increasing timeout; verify model endpoint health |
| gRPC `UNAVAILABLE` errors | Downstream service not reachable | Check TenantService/AgentRuntimeService pod health; verify DNS resolution; check circuit breaker state |
| Events not published | Service Bus connection lost | Check Service Bus connection string; review dead-letter queue for failed messages |
| Redis connection timeout | Redis instance overloaded or unreachable | Check Redis metrics; verify connection string; review connection multiplexer health |

---

## 18. Notes for AI Agents

### When generating code for ChannelGatewayService:

1. **This service has NO database** — Do not create EF Core DbContext, migrations, or repository classes.
2. **Strategy pattern for channels** — Every new channel must implement `IChannelAdapter`. Register it in DI and `ChannelAdapterFactory`.
3. **Always verify webhook signatures** — Never skip authentication. Each channel's adapter handles its own verification.
4. **Always propagate correlation ID** — Generate at entry, pass via gRPC metadata (`x-correlation-id`), include in events, include in all log messages.
5. **Use Result pattern** — Pipeline steps return `Result<T>`. Never throw exceptions for expected failures (invalid tenant, quota exceeded, rate limited).
6. **Rate limiting uses Redis** — Sliding window via sorted sets. Never implement rate limiting in-memory (doesn't work across instances).
7. **gRPC clients are resilient** — Always configure Polly retry + circuit breaker via `AddStandardResilienceHandler()`.
8. **Publish events fire-and-forget** — Gateway events are for analytics; don't block the request pipeline on event publishing.
9. **Always include cost tracking** — Use `Platform.CostTracking` to attach estimated cost to the correlation context.
10. **Format responses per channel** — Twilio expects TwiML XML, WhatsApp expects JSON, WebChat expects JSON. Never return a generic format.
11. **Timeout awareness** — TenantService calls: 5s timeout. AgentRuntime calls: 120s timeout. Set these in resilience configuration, not ad-hoc.
12. **Health checks** — Use the single `AddChannelGatewayHealthChecks()` extension method. Never scatter health checks across `Program.cs`.
13. **No background workers** — This is a pure request/response API. No long-running `BackgroundService` processes.
14. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.

### Common pitfalls:

- **Do NOT** create a database for this service — it is intentionally stateless.
- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode Twilio/WhatsApp URLs — Use configuration for all external endpoints.
- **Do NOT** cache tenant validation indefinitely — Use short TTL (15 min) so deactivated tenants are blocked quickly.
- **Do NOT** log message content — Log channel type, tenant ID, and correlation ID only. Message content is PII.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.

# SmartSphere.GenAgent.TenantService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the TenantService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**TenantService** is the foundational administration service of the SmartSphere.GenAgent Multi-Agent Platform. It owns the concept of a **tenant** — an organizational boundary (e.g., "Salon A", "Salon B") that scopes all platform resources.

### Core Responsibilities

| Capability | Description |
|---|---|
| Tenant CRUD | Create, read, update, soft-delete tenants |
| Tenant Settings | Per-tenant feature flags and configuration (e.g., max agents, allowed models) |
| Quota Management | Cost quotas for runtime usage — monthly/daily limits, threshold alerts |
| Billing Contact Management | Store billing contacts; email notifications when quota thresholds are reached or exceeded |
| Quota Enforcement API | gRPC endpoint consumed by `ChannelGatewayService` to check quota before allowing runtime requests |
| Rate Limit Configuration | Per-tenant rate-limit settings consumed by runtime services |
| Event Publishing | Publishes domain events (`TenantCreated`, `TenantUpdated`, `QuotaChanged`, `QuotaExceeded`) to Azure Service Bus |
| Audit Logging | Every admin mutation is audit-logged via `Platform.AuditLog` |

### Consumers

- **AdminPortal** — HTTP REST API for UI-driven management
- **ChannelGatewayService** — gRPC API to validate tenant status, check quota, and get rate-limit config
- **AgentRuntimeService** — gRPC API to resolve tenant context
- **All Admin Services** — Subscribe to tenant events for cache invalidation

---

## 2. Architecture & Design Patterns

### Clean Architecture Layers

```
SmartSphere.GenAgent.TenantService/
├── src/
│   ├── TenantService.Domain/            # Entities, Value Objects, Domain Events, Interfaces
│   ├── TenantService.Application/       # CQRS Handlers, Validators, DTOs, Mapping Profiles
│   ├── TenantService.Infrastructure/    # EF Core DbContext, Repositories, Service Bus Publisher, Email
│   ├── TenantService.API/              # gRPC + REST Controllers, Middleware, Program.cs
│   └── TenantService.Contracts/        # Shared Protobuf definitions, Event contracts
├── tests/
│   ├── TenantService.UnitTests/
│   ├── TenantService.IntegrationTests/
│   └── TenantService.ContractTests/
├── Dockerfile
├── deployment.yaml
└── TenantService.sln
```

### Key Patterns

- **CQRS** via MediatR — Commands mutate state; Queries are read-only.
- **Domain Events** — Raised in the domain layer, dispatched after `SaveChanges`.
- **Repository Pattern** — Abstracted data access behind `ITenantRepository`, `IQuotaRepository`.
- **Unit of Work** — EF Core `DbContext` acts as the Unit of Work.
- **Outbox Pattern** — Domain events are persisted to an `OutboxMessages` table in the same transaction, then published to Service Bus by a background worker. This guarantees at-least-once delivery.
- **Result Pattern** — Commands/Queries return `Result<T>` to avoid exceptions for expected failures.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| API Framework | ASP.NET Core (Minimal APIs + gRPC) | 10.0 |
| ORM | Entity Framework Core | 10.0 |
| Database | Azure SQL / SQL Server | 2022 |
| Caching | StackExchange.Redis | 2.8.x |
| Messaging | Azure.Messaging.ServiceBus | 7.18.x |
| Secrets | Azure.Security.KeyVault.Secrets | 4.7.x |
| Mediator | MediatR | 12.4.x |
| Validation | FluentValidation | 11.10.x |
| Mapping | Mapster | 7.4.x |
| gRPC | Grpc.AspNetCore | 2.67.x |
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
| AdminPortal → TenantService | HTTP REST | See [`HTTP_API.md`](./HTTP_API.md) for full endpoint reference |
| Runtime Services → TenantService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions and contracts |
| TenantService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas and Service Bus configuration |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Full REST API endpoint table with methods, routes, descriptions, and request/response examples |
| [`GRPC_API.md`](./GRPC_API.md) | Complete Protobuf definitions for all gRPC services, request/response messages |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic/subscription config, event contracts (C# records), retry policies, outbox pattern |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Full SQL schema, entity definitions, indexes, migration strategy |

### Communication Flow Summary

```
AdminPortal ──HTTP REST──► TenantService ──Service Bus──► AgentCatalogService
                                  │                       SkillRegistryService
                                  │                       KnowledgeService
                                  │                       ChannelGatewayService
                                  │
ChannelGatewayService ──gRPC──► TenantService (ValidateTenant, CheckQuota, GetRateLimitConfig)
AgentRuntimeService   ──gRPC──► TenantService (RecordUsage, GetTenantContext)
```

---

## 5. Authentication & Authorization

### REST API (AdminPortal → TenantService)

- **Azure AD / Entra ID** bearer token authentication.
- JWT validated via `Microsoft.Identity.Web`.
- Role-based authorization:

| Role | Permissions |
|---|---|
| `SuperAdmin` | Full CRUD on all tenants |
| `TenantAdmin` | Read/Update own tenant, manage own billing contacts |
| `Viewer` | Read-only access to own tenant |

```csharp
// Program.cs — Authentication setup
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("SuperAdmin", policy => policy.RequireRole("SuperAdmin"));
    options.AddPolicy("TenantAdmin", policy => policy.RequireRole("SuperAdmin", "TenantAdmin"));
    options.AddPolicy("ReadOnly", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "Viewer"));
});

// Endpoint usage
app.MapGet("/api/v1/tenants", GetTenantsHandler)
   .RequireAuthorization("ReadOnly");

app.MapPost("/api/v1/tenants", CreateTenantHandler)
   .RequireAuthorization("SuperAdmin");
```

### gRPC API (Runtime Services → TenantService)

- **mTLS** for service-to-service authentication.
- **API key** passed via gRPC metadata as a secondary check.
- `Platform.Security` provides the `ServiceAuthInterceptor`.

```csharp
// gRPC service auth interceptor
services.AddGrpc(options =>
{
    options.Interceptors.Add<ServiceAuthInterceptor>();
    options.Interceptors.Add<CorrelationIdInterceptor>();
});
```

---

## 6. Database Schema

> Full database schema, entity definitions, indexes, and migration strategy are documented in [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md).

### Summary

| Table | Purpose |
|---|---|
| `Tenants` | Core tenant entity with name, slug, tier, active status |
| `TenantSettings` | Key-value settings per tenant |
| `TenantQuotas` | Monthly/daily budget limits, rate limit config, alert thresholds |
| `TenantBillingContacts` | Billing email contacts for quota notifications |
| `UsageRecords` | Granular cost records per agent/skill/model invocation |
| `OutboxMessages` | Transactional outbox for reliable event publishing |

---

## 7. Message Queues & Events

> Full event contracts, C# record definitions, and Service Bus configuration are documented in [`EVENTS.md`](./EVENTS.md).

### Outbox Worker

The `OutboxPublisherWorker` (BackgroundService) polls `OutboxMessages` every 5 seconds, publishes to Service Bus, and marks as processed. On failure, it increments `RetryCount` and applies exponential backoff.

### Retry Policy

```csharp
// Service Bus sender retry
var clientOptions = new ServiceBusClientOptions
{
    RetryOptions = new ServiceBusRetryOptions
    {
        Mode = ServiceBusRetryMode.Exponential,
        MaxRetries = 5,
        Delay = TimeSpan.FromSeconds(1),
        MaxDelay = TimeSpan.FromSeconds(30)
    }
};
```

---

## 8. External Service Integrations

| Service | Purpose | Auth | Timeout | Rate Limit |
|---|---|---|---|---|
| Azure SQL | Primary data store | Connection string (Key Vault) | 30s | N/A |
| Redis | Caching tenant data, quota counters | Connection string (Key Vault) | 5s | N/A |
| Azure Service Bus | Event publishing | Connection string (Key Vault) | 30s | N/A |
| Azure Key Vault | Secret retrieval | Managed Identity | 10s | 25 req/s |
| SendGrid / Azure Communication Services | Email notifications for quota alerts | API key (Key Vault) | 15s | 100 emails/day |

### Email Notification Integration

```csharp
public interface IEmailNotificationService
{
    Task SendQuotaWarningAsync(string tenantName, List<string> emails, decimal usage, decimal limit);
    Task SendQuotaExceededAsync(string tenantName, List<string> emails, decimal usage, decimal limit);
}
```

---

## 9. Configuration Management

### appsettings.json Structure

```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "{{AZURE_AD_TENANT_ID}}",
    "ClientId": "{{AZURE_AD_CLIENT_ID}}",
    "Audience": "api://smartsphere-tenant-service"
  },
  "ConnectionStrings": {
    "TenantDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "TenantEventsTopic": "tenant-events",
    "OutboxPollingIntervalSeconds": 5
  },
  "Quota": {
    "DefaultMonthlyLimit": 100.00,
    "DefaultAlertThresholdPercent": 80,
    "DefaultRequestsPerMinute": 60,
    "UsageAggregationIntervalSeconds": 60
  },
  "Redis": {
    "InstanceName": "TenantService:",
    "DefaultExpirationMinutes": 15
  },
  "Email": {
    "Provider": "SendGrid",
    "FromAddress": "noreply@smartsphere.io",
    "FromName": "SmartSphere Platform"
  },
  "FeatureFlags": {
    "EnableHardQuotaEnforcement": true,
    "EnableEmailNotifications": true,
    "EnableUsageAggregation": true
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore": "Warning",
      "Grpc": "Information"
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

### Validation (FluentValidation)

```csharp
public class CreateTenantCommandValidator : AbstractValidator<CreateTenantCommand>
{
    public CreateTenantCommandValidator(ITenantRepository repository)
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Tenant name is required.")
            .MaximumLength(200).WithMessage("Tenant name must not exceed 200 characters.");

        RuleFor(x => x.Slug)
            .NotEmpty()
            .MaximumLength(100)
            .Matches(@"^[a-z0-9\-]+$").WithMessage("Slug must contain only lowercase letters, numbers, and hyphens.")
            .MustAsync(async (slug, ct) => !await repository.SlugExistsAsync(slug, ct))
            .WithMessage("A tenant with this slug already exists.");

        RuleFor(x => x.Tier)
            .IsInEnum().WithMessage("Invalid tier. Allowed: Free, Standard, Premium, Enterprise.");
    }
}
```

### Standardized HTTP Error Response

```csharp
public record ApiError
{
    public string Code { get; init; } = string.Empty;
    public string Message { get; init; } = string.Empty;
    public Dictionary<string, string[]>? ValidationErrors { get; init; }
    public string? TraceId { get; init; }
}
// HTTP 400 → validation errors
// HTTP 404 → tenant not found
// HTTP 409 → slug conflict
// HTTP 429 → rate limit exceeded
// HTTP 500 → unexpected error (logged, generic message returned)
```

### Standardized gRPC Error Handling

```csharp
// gRPC errors use standard status codes
// NOT_FOUND → tenant not found
// PERMISSION_DENIED → invalid API key
// RESOURCE_EXHAUSTED → quota exceeded
// UNAVAILABLE → downstream service failure
// INTERNAL → unexpected error

catch (TenantNotFoundException ex)
{
    throw new RpcException(new Status(StatusCode.NotFound, ex.Message));
}
catch (QuotaExceededException ex)
{
    throw new RpcException(new Status(StatusCode.ResourceExhausted, ex.Message));
}
```

---

## 11. Logging & Monitoring

### Health Checks

Register all health checks in a single extension method. This keeps `Program.cs` clean and makes health check configuration centralized and testable.

```csharp
/// <summary>
/// Registers all TenantService health checks: SQL Server, Redis, and Azure Service Bus.
/// Call this once in Program.cs via builder.Services.AddTenantServiceHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddTenantServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("TenantDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "tenant-events",
                name: "servicebus",
                tags: ["messaging", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddTenantServiceHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // liveness — always OK if process is up
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // readiness
```

### Structured Logging

```csharp
Log.Information("Tenant created: {TenantId} {TenantName} by {UserId}", tenant.Id, tenant.Name, userId);
Log.Warning("Quota threshold reached for tenant {TenantId}: {Usage}/{Limit} ({Percent}%)",
    tenantId, currentUsage, monthlyLimit, percentUsed);
```

### Dashboard Alerts

- Quota exceeded events > 5/hour → Alert
- gRPC P99 latency > 200ms → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Caching Strategy

```csharp
// Cache keys
"tenant:{tenantId}"                  → Tenant details (15 min TTL)
"tenant:{tenantId}:settings"         → Tenant settings (15 min TTL)
"tenant:{tenantId}:quota"            → Quota config (5 min TTL)
"tenant:{tenantId}:usage:monthly"    → Current month usage (Redis INCRBYFLOAT, reset monthly)
"tenant:{tenantId}:usage:daily"      → Current day usage (Redis INCRBYFLOAT, TTL 25h)
"tenant:{tenantId}:ratelimit"        → Rate limit counters (sliding window)
```

- **Quota checks** use Redis counters for real-time cost tracking. `RecordUsage` increments the counter atomically.
- **Cache invalidation** is event-driven: when `TenantUpdated` or `QuotaChanged` events are published, the cache entries are evicted.
- **Read-through cache**: gRPC `GetTenantContext` first checks Redis, falls back to SQL.

### Rate Limiting

- Implemented at ChannelGatewayService using config from TenantService.
- TenantService stores the config; does not enforce at the API level itself (except for its own REST API via `AspNetCoreRateLimit`).

### Optimization Notes

- Batch `RecordUsage`: In high-throughput scenarios, buffer usage records in Redis and flush to SQL every 60 seconds via a background worker.
- Connection pooling: EF Core uses `MaxPoolSize=100` in the connection string.
- gRPC: Enable response compression for `GetTenantContext`.

---

## 13. Security Best Practices

1. **Never store secrets in appsettings** — All secrets come from Azure Key Vault.
2. **Input sanitization** — All string inputs are trimmed and validated via FluentValidation.
3. **SQL injection prevention** — EF Core parameterized queries only; no raw SQL without parameters.
4. **Tenant isolation** — Every query includes a `TenantId` filter. Global queries are restricted to `SuperAdmin`.
5. **Audit trail** — Every mutation is logged with who (user ID), what (operation), when (timestamp), and the before/after state.
6. **Concurrency control** — EF Core `RowVersion` prevents lost updates.
7. **HTTPS only** — HSTS headers enforced; gRPC uses TLS.
8. **CORS** — Restricted to AdminPortal origin.
9. **Rate limiting on REST API** — Prevents abuse of admin endpoints.
10. **Sensitive data masking** — Email addresses are masked in logs.

---

## 14. Testing Strategy

### Unit Tests (TenantService.UnitTests)

- Test all MediatR handlers (Commands + Queries).
- Test validators with valid and invalid inputs.
- Test domain logic (quota calculations, threshold detection).
- Mock: `ITenantRepository`, `IEventPublisher`, `IEmailNotificationService`.

```csharp
[Fact]
public async Task CreateTenant_ValidCommand_ReturnsTenantId()
{
    // Arrange
    var repository = Substitute.For<ITenantRepository>();
    repository.SlugExistsAsync(Arg.Any<string>(), Arg.Any<CancellationToken>()).Returns(false);
    var handler = new CreateTenantCommandHandler(repository, _mapper, _publisher, _auditLogger);

    // Act
    var result = await handler.Handle(new CreateTenantCommand { Name = "Test", Slug = "test" }, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeEmpty();
    await repository.Received(1).AddAsync(Arg.Any<Tenant>(), Arg.Any<CancellationToken>());
}
```

### Integration Tests (TenantService.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Test full request pipelines (HTTP → Handler → DB → Event).
- Test gRPC endpoints with `Grpc.Net.Client`.
- Test outbox publishing flow.

### Contract Tests (TenantService.ContractTests)

- Verify gRPC proto compatibility with consumer expectations.
- Verify event schema compatibility (JSON schema validation).

### Coverage Targets

| Layer | Minimum Coverage |
|---|---|
| Domain | 90% |
| Application (Handlers) | 85% |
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
| Namespace | `SmartSphere.GenAgent.TenantService.{Layer}` | `SmartSphere.GenAgent.TenantService.Domain` |
| Entity | PascalCase, singular | `Tenant`, `TenantQuota` |
| Interface | `I` prefix | `ITenantRepository` |
| Command | `{Verb}{Noun}Command` | `CreateTenantCommand` |
| Query | `Get{Noun}Query` | `GetTenantByIdQuery` |
| Handler | `{CommandName}Handler` | `CreateTenantCommandHandler` |
| Validator | `{CommandName}Validator` | `CreateTenantCommandValidator` |
| Event | `{Noun}{Verb}Event` | `TenantCreatedEvent` |
| DTO | `{Noun}Dto` / `{Noun}Response` | `TenantDto`, `TenantListResponse` |

### Project Structure (per layer)

```
TenantService.Domain/
├── Entities/
│   ├── Tenant.cs
│   ├── TenantSetting.cs
│   ├── TenantQuota.cs
│   └── TenantBillingContact.cs
├── ValueObjects/
│   └── TenantTier.cs
├── Events/
│   ├── TenantCreatedDomainEvent.cs
│   └── QuotaExceededDomainEvent.cs
├── Interfaces/
│   ├── ITenantRepository.cs
│   └── IQuotaRepository.cs
└── Exceptions/
    ├── TenantNotFoundException.cs
    └── QuotaExceededException.cs

TenantService.Application/
├── Tenants/
│   ├── Commands/
│   │   ├── CreateTenant/
│   │   │   ├── CreateTenantCommand.cs
│   │   │   ├── CreateTenantCommandHandler.cs
│   │   │   └── CreateTenantCommandValidator.cs
│   │   └── UpdateTenant/
│   │       └── ...
│   ├── Queries/
│   │   ├── GetTenantById/
│   │   │   ├── GetTenantByIdQuery.cs
│   │   │   └── GetTenantByIdQueryHandler.cs
│   │   └── GetTenants/
│   │       └── ...
│   └── DTOs/
│       ├── TenantDto.cs
│       └── TenantListResponse.cs
├── Quotas/
│   ├── Commands/ ...
│   └── Queries/ ...
├── Common/
│   ├── Behaviours/
│   │   ├── ValidationBehaviour.cs
│   │   ├── LoggingBehaviour.cs
│   │   └── AuditBehaviour.cs
│   └── Mappings/
│       └── TenantMappingConfig.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| gRPC calls return `UNAVAILABLE` | TenantService pod not ready | Check health endpoint, verify DB connectivity |
| Quota not enforced | Redis cache stale or connection lost | Check Redis connectivity; verify cache invalidation events |
| Events not published | Outbox worker stopped or Service Bus connection lost | Check outbox table for unprocessed rows; verify SB connection string |
| 401 on REST API | Expired/invalid JWT token | Verify Azure AD configuration; check token audience |
| Slow quota checks | High usage record volume | Check `UsageRecords` index; verify Redis counter is being used |
| Email notifications not sent | Email provider misconfigured or quota for emails exceeded | Check email provider API key; review SendGrid dashboard |
| Concurrent update failures | Optimistic concurrency (RowVersion mismatch) | Retry the operation; inform user of conflict |
| Migration failures | Schema drift between environments | Run `dotnet ef migrations script --idempotent` and review |

---

## 18. Notes for AI Agents

### When generating code for TenantService:

1. **Always use CQRS** — Every operation is either a `Command` or `Query` handled by MediatR.
2. **Always include audit logging** — Use `Platform.AuditLog` in every command handler: `_auditLogger.LogAsync(action, entityType, entityId, userId, oldValue, newValue)`.
3. **Always include correlation ID** — Extract from `HttpContext` or gRPC metadata and propagate.
4. **Always validate** — Every command must have a FluentValidation validator. The `ValidationBehaviour` pipeline runs validators automatically.
5. **Prefer async/await** — All I/O operations must be async. Use `CancellationToken` everywhere.
6. **Use Result pattern** — Return `Result<T>` from handlers, not exceptions for expected failures.
7. **Tenant isolation** — Never return data across tenant boundaries unless the user has `SuperAdmin` role.
8. **Cache-first for gRPC reads** — Check Redis before SQL for frequently-read data. Cache with appropriate TTL.
9. **Outbox for events** — Never publish directly to Service Bus from a command handler. Always write to the outbox table in the same DB transaction.
10. **Soft delete only** — Never hard-delete tenants. Set `IsActive = false` and `DeactivatedAt`.
11. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.
12. **Follow the folder structure** — Commands in `Commands/{Name}/`, Queries in `Queries/{Name}/`, one file per class.
13. **Use Mapster for mapping** — Do not write manual mapping code. Configure in `TenantMappingConfig.cs`.
14. **Cost tracking on RecordUsage** — When implementing `RecordUsage`, atomically increment Redis counter AND write to SQL. If Redis is down, write to SQL and log a warning.
15. **gRPC response caching** — For `GetTenantContext` and `GetRateLimitConfig`, cache responses in Redis with 5-minute TTL.
16. **Health checks** — Use the single `AddTenantServiceHealthChecks()` extension method. Never scatter health checks across `Program.cs`.

### Common pitfalls:

- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode connection strings — Everything comes from Key Vault via configuration.
- **Do NOT** catch generic `Exception` — Catch specific exceptions; let the global handler manage unexpected ones.
- **Do NOT** return EF entities from API endpoints — Always map to DTOs.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.

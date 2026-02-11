# SmartSphere.GenAgent.SkillRegistryService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the SkillRegistryService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**SkillRegistryService** is the administration service responsible for managing skill definitions within the SmartSphere.GenAgent Multi-Agent Platform. It owns the concept of a **skill** — a callable capability (API endpoint, function, or composite workflow) that agents can be assigned and invoke at runtime. Skills can be **global** (platform-wide, available to all tenants) or **tenant-scoped** (private to a specific tenant).

### Core Responsibilities

| Capability | Description |
|---|---|
| Skill CRUD | Create, read, update, soft-deactivate skills — globally or within a tenant boundary |
| Skill Versioning | Version management for skill API schemas and connection configurations |
| Parameter Management | Define typed parameters for each skill (name, type, required, default value) |
| API Schema Storage | Store OpenAPI specs or custom schema JSON defining the skill's API contract |
| Connection Secret Management | Store Azure Key Vault secret name references for API keys and credentials (never store secrets directly) |
| Skill Validation | Test skill connectivity endpoint to verify connection health |
| Runtime Resolution | gRPC endpoint consumed by `AgentRuntimeService` to fetch skill metadata + connection info |
| Event Publishing | Publishes domain events (`SkillRegistered`, `SkillUpdated`, `SkillDeactivated`, `SkillVersionPublished`) to Azure Service Bus |
| Event Subscription | Subscribes to `TenantDeactivated` events to cascade-deactivate tenant-scoped skills |
| Audit Logging | Every admin mutation is audit-logged via `Platform.AuditLog` |

### Consumers

- **AdminPortal** — HTTP REST API for UI-driven skill management
- **AgentRuntimeService** — gRPC API to fetch skill metadata, parameters, and connection info at runtime
- **AgentCatalogService** — References skill IDs when assigning skills to agents; subscribes to skill events for availability awareness

---

## 2. Architecture & Design Patterns

### Clean Architecture Layers

```
SmartSphere.GenAgent.SkillRegistryService/
├── src/
│   ├── SkillRegistryService.Domain/            # Entities, Value Objects, Domain Events, Interfaces
│   ├── SkillRegistryService.Application/       # CQRS Handlers, Validators, DTOs, Mapping Profiles
│   ├── SkillRegistryService.Infrastructure/    # EF Core DbContext, Repositories, Service Bus Publisher, Event Handlers
│   ├── SkillRegistryService.API/              # gRPC + REST Controllers, Middleware, Program.cs
│   └── SkillRegistryService.Contracts/        # Shared Protobuf definitions, Event contracts
├── tests/
│   ├── SkillRegistryService.UnitTests/
│   ├── SkillRegistryService.IntegrationTests/
│   └── SkillRegistryService.ContractTests/
├── Dockerfile
├── deployment.yaml
└── SkillRegistryService.sln
```

### Key Patterns

- **CQRS** via MediatR — Commands mutate state; Queries are read-only.
- **Domain Events** — Raised in the domain layer, dispatched after `SaveChanges`.
- **Repository Pattern** — Abstracted data access behind `ISkillRepository`, `ISkillVersionRepository`, `ISkillParameterRepository`.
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
| AdminPortal → SkillRegistryService | HTTP REST | See [`HTTP_API.md`](./HTTP_API.md) for full endpoint reference |
| AgentRuntimeService → SkillRegistryService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions and contracts |
| SkillRegistryService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas and Service Bus configuration |
| SkillRegistryService ← Azure Service Bus | Subscription | Subscribes to `tenant-events` topic for `TenantDeactivated` |
| SkillRegistryService → Azure Key Vault | Secret Name Resolution | Resolves `ConnectionSecretName` to validate secret existence (does NOT read secret values — runtime does that) |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Full REST API endpoint table with methods, routes, descriptions, and request/response examples |
| [`GRPC_API.md`](./GRPC_API.md) | Complete Protobuf definitions for all gRPC services, request/response messages |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic/subscription config, event contracts (C# records), retry policies, outbox pattern |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Full SQL schema, entity definitions, indexes, migration strategy |

### Communication Flow Summary

```
AdminPortal ──HTTP REST──► SkillRegistryService ──Service Bus──► AgentRuntimeService (cache invalidation)
                                    │                            AgentCatalogService (skill availability)
                                    │
AgentRuntimeService ──gRPC──► SkillRegistryService (GetSkillMetadata, GetSkillsByIds, ValidateSkillAvailability)
                                    │
TenantService ──Service Bus──► SkillRegistryService (TenantDeactivated → cascade deactivate tenant skills)
                                    │
SkillRegistryService ──HTTPS──► Azure Key Vault (validate secret name existence for connectivity test)
```

---

## 5. Authentication & Authorization

### REST API (AdminPortal → SkillRegistryService)

- **Azure AD / Entra ID** bearer token authentication.
- JWT validated via `Microsoft.Identity.Web`.
- Role-based authorization:

| Role | Permissions |
|---|---|
| `SuperAdmin` | Full CRUD on all skills (global + tenant-scoped across all tenants) |
| `TenantAdmin` | Full CRUD on tenant-scoped skills within own tenant; read-only for global skills |
| `SkillEditor` | Create/update tenant-scoped skills; cannot delete or manage global skills |
| `Viewer` | Read-only access to skills visible to own tenant |

```csharp
// Program.cs — Authentication setup
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("SuperAdmin", policy => policy.RequireRole("SuperAdmin"));
    options.AddPolicy("TenantAdmin", policy => policy.RequireRole("SuperAdmin", "TenantAdmin"));
    options.AddPolicy("SkillEditor", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "SkillEditor"));
    options.AddPolicy("ReadOnly", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "SkillEditor", "Viewer"));
});

// Endpoint usage
app.MapGet("/api/v1/skills", ListSkillsHandler)
   .RequireAuthorization("ReadOnly");

app.MapPost("/api/v1/skills", RegisterSkillHandler)
   .RequireAuthorization("SkillEditor");

app.MapPost("/api/v1/skills/global", RegisterGlobalSkillHandler)
   .RequireAuthorization("SuperAdmin");
```

### gRPC API (Runtime Services → SkillRegistryService)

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
| `Skills` | Core skill entity with name, type, API schema, connection reference, tenant scope |
| `SkillVersions` | Immutable version snapshots for published skill configurations |
| `SkillParameters` | Typed parameter definitions for each skill (name, type, required, default) |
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
| Redis | Caching skill metadata, schema data | Connection string (Key Vault) | 5s | N/A |
| Azure Service Bus | Event publishing + tenant event subscription | Connection string (Key Vault) | 30s | N/A |
| Azure Key Vault | Secret name validation + secret retrieval for connectivity tests | Managed Identity | 10s | 25 req/s |

### Connectivity Test Integration

```csharp
public interface ISkillConnectivityService
{
    /// <summary>
    /// Tests connectivity to a skill's external API by resolving the connection secret
    /// from Key Vault and making a lightweight health/ping request.
    /// Returns a connectivity result with latency and status.
    /// </summary>
    Task<ConnectivityTestResult> TestConnectivityAsync(Guid skillId, CancellationToken ct);
}

public record ConnectivityTestResult
{
    public bool IsReachable { get; init; }
    public int LatencyMs { get; init; }
    public string? ErrorMessage { get; init; }
    public DateTimeOffset TestedAt { get; init; }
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
    "Audience": "api://smartsphere-skill-registry-service"
  },
  "ConnectionStrings": {
    "SkillRegistryDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "SkillEventsTopic": "skill-events",
    "TenantEventsSubscription": "skill-registry-sub",
    "OutboxPollingIntervalSeconds": 5
  },
  "Skill": {
    "MaxApiSchemaSize": 1048576,
    "MaxParametersPerSkill": 50,
    "MaxVersionsRetained": 30,
    "ConnectivityTestTimeoutSeconds": 10
  },
  "Redis": {
    "InstanceName": "SkillRegistryService:",
    "DefaultExpirationMinutes": 15,
    "SkillMetadataCacheMinutes": 10
  },
  "FeatureFlags": {
    "EnableConnectivityTesting": true,
    "EnableGlobalSkills": true,
    "EnableCompositeSkills": false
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
public class RegisterSkillCommandValidator : AbstractValidator<RegisterSkillCommand>
{
    public RegisterSkillCommandValidator(ISkillRepository repository)
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Skill name is required.")
            .MaximumLength(200).WithMessage("Skill name must not exceed 200 characters.")
            .MustAsync(async (cmd, name, ct) =>
                !await repository.NameExistsAsync(cmd.TenantId, name, ct))
            .WithMessage("A skill with this name already exists.");

        RuleFor(x => x.SkillType)
            .IsInEnum().WithMessage("Invalid skill type. Allowed: API, Function, Composite.");

        RuleFor(x => x.ApiSchemaJson)
            .NotEmpty().When(x => x.SkillType == SkillType.API)
            .WithMessage("API schema is required for API-type skills.")
            .Must(BeValidJson).When(x => !string.IsNullOrEmpty(x.ApiSchemaJson))
            .WithMessage("API schema must be valid JSON.");

        RuleFor(x => x.ConnectionSecretName)
            .NotEmpty().When(x => x.SkillType == SkillType.API)
            .WithMessage("Connection secret name is required for API-type skills.")
            .MaximumLength(200)
            .Matches(@"^[a-zA-Z0-9\-]+$").WithMessage("Secret name must contain only letters, numbers, and hyphens.");
    }

    private static bool BeValidJson(string? json)
    {
        if (string.IsNullOrWhiteSpace(json)) return false;
        try { JsonDocument.Parse(json); return true; }
        catch { return false; }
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
// HTTP 400 → validation errors (invalid name, schema, secret name)
// HTTP 404 → skill not found
// HTTP 409 → skill name conflict within scope (tenant or global)
// HTTP 422 → invalid API schema JSON, connectivity test failed
// HTTP 429 → rate limit exceeded
// HTTP 500 → unexpected error (logged, generic message returned)
```

### Standardized gRPC Error Handling

```csharp
// gRPC errors use standard status codes
// NOT_FOUND → skill not found
// PERMISSION_DENIED → invalid API key
// FAILED_PRECONDITION → skill is deactivated
// INVALID_ARGUMENT → invalid skill IDs in batch request
// UNAVAILABLE → downstream service failure
// INTERNAL → unexpected error

catch (SkillNotFoundException ex)
{
    throw new RpcException(new Status(StatusCode.NotFound, ex.Message));
}
catch (SkillDeactivatedException ex)
{
    throw new RpcException(new Status(StatusCode.FailedPrecondition, ex.Message));
}
```

---

## 11. Logging & Monitoring

### Health Checks

Register all health checks in a single extension method. This keeps `Program.cs` clean and makes health check configuration centralized and testable.

```csharp
/// <summary>
/// Registers all SkillRegistryService health checks: SQL Server, Redis, Azure Service Bus, and Azure Key Vault.
/// Call this once in Program.cs via builder.Services.AddSkillRegistryServiceHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddSkillRegistryServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("SkillRegistryDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "skill-events",
                name: "servicebus-publisher",
                tags: ["messaging", "ready"])
            .AddAzureServiceBusSubscription(
                configuration.GetConnectionString("ServiceBus")!,
                "tenant-events",
                "skill-registry-sub",
                name: "servicebus-subscriber",
                tags: ["messaging", "ready"])
            .AddAzureKeyVault(
                new Uri(configuration["AZURE_KEY_VAULT_URI"]!),
                new DefaultAzureCredential(),
                _ => { },
                name: "keyvault",
                tags: ["secrets", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddSkillRegistryServiceHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // liveness — always OK if process is up
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // readiness
```

### Structured Logging

```csharp
Log.Information("Skill registered: {SkillId} {SkillName} type {SkillType} for tenant {TenantId} by {UserId}",
    skill.Id, skill.Name, skill.SkillType, skill.TenantId ?? "global", userId);
Log.Information("Skill version published: {SkillId} version {Version} by {UserId}",
    skillId, versionNumber, userId);
Log.Warning("Connectivity test failed for skill {SkillId}: {Error}",
    skillId, errorMessage);
Log.Warning("Tenant {TenantId} deactivated — deactivating {SkillCount} tenant-scoped skills",
    tenantId, skillCount);
```

### Dashboard Alerts

- Skill connectivity test failures > 5/hour → Alert
- gRPC P99 latency > 200ms → Alert
- Outbox unprocessed messages > 100 → Alert
- Key Vault access failures → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Caching Strategy

```csharp
// Cache keys
"skill:{skillId}"                          → Skill metadata (15 min TTL)
"skill:{skillId}:schema"                   → API schema JSON (15 min TTL)
"skill:{skillId}:params"                   → Skill parameters list (15 min TTL)
"skill:{skillId}:metadata"                 → Full skill metadata for runtime (10 min TTL)
"skills:batch:{hash}"                      → Batch skill fetch result (10 min TTL, hash of sorted skill IDs)
"tenant:{tenantId}:skills"                 → Tenant-scoped skill list (10 min TTL)
"skills:global"                            → Global skill list (15 min TTL)
```

- **Runtime reads are cache-first**: gRPC `GetSkillMetadata` and `GetSkillsByIds` check Redis before SQL.
- **Cache invalidation** is event-driven: when `SkillUpdated`, `SkillDeactivated`, or `SkillVersionPublished` events are published, relevant cache entries are evicted.
- **Read-through cache**: gRPC endpoints first check Redis, fall back to SQL, then populate cache.
- **Batch cache**: `GetSkillsByIds` uses a hash of sorted IDs as cache key for multi-skill fetches.

### Optimization Notes

- **Batch skill fetch**: `GetSkillsByIds` executes a single SQL query with `WHERE Id IN (...)` rather than N individual queries.
- **Schema size**: API schemas can be large; they are stored as `NVARCHAR(MAX)` but only loaded when explicitly requested (not in list endpoints).
- Connection pooling: EF Core uses `MaxPoolSize=100` in the connection string.
- gRPC: Enable response compression for `GetSkillMetadata` and `GetSkillsByIds`.
- Key Vault calls are minimized — secret names are stored in SQL; actual secret resolution happens at AgentRuntimeService.

---

## 13. Security Best Practices

1. **Never store secrets in appsettings** — All secrets come from Azure Key Vault.
2. **Never store actual API keys/credentials** — Only store the Key Vault secret *name* (`ConnectionSecretName`). The actual secret is resolved at runtime by AgentRuntimeService.
3. **Input sanitization** — All string inputs are trimmed and validated via FluentValidation.
4. **SQL injection prevention** — EF Core parameterized queries only; no raw SQL without parameters.
5. **Tenant isolation** — Tenant-scoped queries always include a `TenantId` filter. Global skills are read-only for non-SuperAdmin users.
6. **Audit trail** — Every mutation is logged with who (user ID), what (operation), when (timestamp), and the before/after state.
7. **Concurrency control** — EF Core `RowVersion` prevents lost updates.
8. **HTTPS only** — HSTS headers enforced; gRPC uses TLS.
9. **CORS** — Restricted to AdminPortal origin.
10. **Rate limiting on REST API** — Prevents abuse of admin endpoints.
11. **API schema validation** — Schemas are validated as well-formed JSON before storage. Malformed JSON is rejected.
12. **Secret name validation** — `ConnectionSecretName` is validated against a safe character pattern (`^[a-zA-Z0-9\-]+$`) to prevent injection.

---

## 14. Testing Strategy

### Unit Tests (SkillRegistryService.UnitTests)

- Test all MediatR handlers (Commands + Queries).
- Test validators with valid and invalid inputs.
- Test domain logic (skill type validation, parameter type checking, version lifecycle).
- Mock: `ISkillRepository`, `ISkillVersionRepository`, `IEventPublisher`, `ISkillConnectivityService`.

```csharp
[Fact]
public async Task RegisterSkill_ValidCommand_ReturnsSkillId()
{
    // Arrange
    var repository = Substitute.For<ISkillRepository>();
    repository.NameExistsAsync(Arg.Any<Guid?>(), Arg.Any<string>(), Arg.Any<CancellationToken>())
        .Returns(false);
    var handler = new RegisterSkillCommandHandler(repository, _mapper, _publisher, _auditLogger);

    // Act
    var result = await handler.Handle(new RegisterSkillCommand
    {
        TenantId = Guid.NewGuid(),
        Name = "Booking API",
        SkillType = SkillType.API,
        ApiSchemaJson = "{\"openapi\": \"3.0.0\"}",
        ConnectionSecretName = "booking-api-key"
    }, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeEmpty();
    await repository.Received(1).AddAsync(Arg.Any<Skill>(), Arg.Any<CancellationToken>());
}

[Fact]
public async Task RegisterSkill_ApiTypeWithoutSchema_ReturnsValidationError()
{
    // Arrange
    var validator = new RegisterSkillCommandValidator(Substitute.For<ISkillRepository>());

    // Act
    var result = await validator.ValidateAsync(new RegisterSkillCommand
    {
        Name = "Test Skill",
        SkillType = SkillType.API,
        ApiSchemaJson = null, // Missing schema
        ConnectionSecretName = "test-key"
    });

    // Assert
    result.IsValid.Should().BeFalse();
    result.Errors.Should().Contain(e => e.PropertyName == "ApiSchemaJson");
}
```

### Integration Tests (SkillRegistryService.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Test full request pipelines (HTTP → Handler → DB → Event).
- Test gRPC endpoints with `Grpc.Net.Client`.
- Test outbox publishing flow.
- Test tenant deactivation cascade via Service Bus message.
- Test connectivity endpoint (mock external API).

### Contract Tests (SkillRegistryService.ContractTests)

- Verify gRPC proto compatibility with consumer expectations (AgentRuntimeService).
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
| Namespace | `SmartSphere.GenAgent.SkillRegistryService.{Layer}` | `SmartSphere.GenAgent.SkillRegistryService.Domain` |
| Entity | PascalCase, singular | `Skill`, `SkillVersion`, `SkillParameter` |
| Interface | `I` prefix | `ISkillRepository` |
| Command | `{Verb}{Noun}Command` | `RegisterSkillCommand` |
| Query | `Get{Noun}Query` | `GetSkillByIdQuery` |
| Handler | `{CommandName}Handler` | `RegisterSkillCommandHandler` |
| Validator | `{CommandName}Validator` | `RegisterSkillCommandValidator` |
| Event | `{Noun}{Verb}Event` | `SkillRegisteredEvent` |
| DTO | `{Noun}Dto` / `{Noun}Response` | `SkillDto`, `SkillListResponse` |

### Project Structure (per layer)

```
SkillRegistryService.Domain/
├── Entities/
│   ├── Skill.cs
│   ├── SkillVersion.cs
│   └── SkillParameter.cs
├── ValueObjects/
│   └── SkillType.cs              # API, Function, Composite
├── Events/
│   ├── SkillRegisteredDomainEvent.cs
│   ├── SkillUpdatedDomainEvent.cs
│   └── SkillDeactivatedDomainEvent.cs
├── Interfaces/
│   ├── ISkillRepository.cs
│   ├── ISkillVersionRepository.cs
│   └── ISkillParameterRepository.cs
└── Exceptions/
    ├── SkillNotFoundException.cs
    ├── SkillDeactivatedException.cs
    └── DuplicateSkillNameException.cs

SkillRegistryService.Application/
├── Skills/
│   ├── Commands/
│   │   ├── RegisterSkill/
│   │   │   ├── RegisterSkillCommand.cs
│   │   │   ├── RegisterSkillCommandHandler.cs
│   │   │   └── RegisterSkillCommandValidator.cs
│   │   ├── UpdateSkill/
│   │   │   └── ...
│   │   ├── DeactivateSkill/
│   │   │   └── ...
│   │   ├── PublishSkillVersion/
│   │   │   └── ...
│   │   └── TestConnectivity/
│   │       └── ...
│   ├── Queries/
│   │   ├── GetSkillById/
│   │   │   ├── GetSkillByIdQuery.cs
│   │   │   └── GetSkillByIdQueryHandler.cs
│   │   ├── GetSkills/
│   │   │   └── ...
│   │   └── GetSkillVersions/
│   │       └── ...
│   └── DTOs/
│       ├── SkillDto.cs
│       ├── SkillDetailDto.cs
│       ├── SkillVersionDto.cs
│       ├── SkillParameterDto.cs
│       └── SkillListResponse.cs
├── Parameters/
│   ├── Commands/
│   │   ├── AddParameter/
│   │   │   └── ...
│   │   ├── UpdateParameter/
│   │   │   └── ...
│   │   └── RemoveParameter/
│   │       └── ...
│   └── Queries/
│       └── GetParametersBySkill/
│           └── ...
├── Common/
│   ├── Behaviours/
│   │   ├── ValidationBehaviour.cs
│   │   ├── LoggingBehaviour.cs
│   │   └── AuditBehaviour.cs
│   └── Mappings/
│       └── SkillMappingConfig.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| gRPC calls return `NOT_FOUND` | Skill does not exist or has been deactivated | Verify skill ID exists and `IsActive = true` in database |
| gRPC calls return `UNAVAILABLE` | SkillRegistryService pod not ready | Check health endpoint, verify DB connectivity |
| Connectivity test fails | External API unreachable or Key Vault secret missing | Check Key Vault for secret existence; verify external API health |
| Events not published | Outbox worker stopped or Service Bus connection lost | Check outbox table for unprocessed rows; verify SB connection string |
| 401 on REST API | Expired/invalid JWT token | Verify Azure AD configuration; check token audience |
| Stale skill metadata at runtime | Cache not invalidated after update | Check event publishing; verify Redis cache eviction logic |
| Global skill not visible to tenant | Feature flag `EnableGlobalSkills` is disabled | Check feature flag configuration |
| API schema validation fails | Malformed JSON in `ApiSchemaJson` field | Validate JSON structure before submission; check for encoding issues |
| Tenant deactivation not cascading | Subscription filter misconfigured | Verify `skill-registry-sub` filter includes `TenantDeactivated` |
| Concurrent update failures | Optimistic concurrency (RowVersion mismatch) | Retry the operation; inform user of conflict |
| Migration failures | Schema drift between environments | Run `dotnet ef migrations script --idempotent` and review |
| Key Vault throttling | Too many secret validation requests | Implement caching for secret name existence checks; respect 25 req/s limit |

---

## 18. Notes for AI Agents

### When generating code for SkillRegistryService:

1. **Always use CQRS** — Every operation is either a `Command` or `Query` handled by MediatR.
2. **Always include audit logging** — Use `Platform.AuditLog` in every command handler: `_auditLogger.LogAsync(action, entityType, entityId, userId, oldValue, newValue)`.
3. **Always include correlation ID** — Extract from `HttpContext` or gRPC metadata and propagate.
4. **Always validate** — Every command must have a FluentValidation validator. The `ValidationBehaviour` pipeline runs validators automatically.
5. **Prefer async/await** — All I/O operations must be async. Use `CancellationToken` everywhere.
6. **Use Result pattern** — Return `Result<T>` from handlers, not exceptions for expected failures.
7. **Tenant + global scope** — Skills with `TenantId = null` are global. Queries must handle both scopes: return tenant-scoped skills AND global skills for a given tenant.
8. **Cache-first for gRPC reads** — Check Redis before SQL for skill metadata. Cache with appropriate TTL.
9. **Outbox for events** — Never publish directly to Service Bus from a command handler. Always write to the outbox table in the same DB transaction.
10. **Soft deactivate only** — Never hard-delete skills. Set `IsActive = false`.
11. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.
12. **Follow the folder structure** — Commands in `Commands/{Name}/`, Queries in `Queries/{Name}/`, one file per class.
13. **Use Mapster for mapping** — Do not write manual mapping code. Configure in `SkillMappingConfig.cs`.
14. **Never store actual secrets** — Only store the Key Vault secret *name* in `ConnectionSecretName`. Actual secret resolution is done by AgentRuntimeService at execution time.
15. **Validate JSON schemas** — All `ApiSchemaJson` values must be validated as well-formed JSON before persistence.
16. **Parameter type safety** — Validate `SkillParameter.Type` against allowed types: `String`, `Int`, `Bool`, `Float`, `DateTime`, `Json`.
17. **Health checks** — Use the single `AddSkillRegistryServiceHealthChecks()` extension method. Never scatter health checks across `Program.cs`.
18. **Cost tracking awareness** — Skills are invoked at runtime and contribute to tenant cost. Ensure skill metadata includes enough info for the runtime to calculate cost.

### Common pitfalls:

- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode connection strings — Everything comes from Key Vault via configuration.
- **Do NOT** catch generic `Exception` — Catch specific exceptions; let the global handler manage unexpected ones.
- **Do NOT** return EF entities from API endpoints — Always map to DTOs.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.
- **Do NOT** store actual API keys or credentials in the database — Only Key Vault secret names.
- **Do NOT** load API schemas in list endpoints — Only load schemas in detail views and gRPC metadata responses to avoid performance issues.
- **Do NOT** forget global skill scope — When querying skills for a tenant, always include `WHERE TenantId = @tenantId OR TenantId IS NULL`.

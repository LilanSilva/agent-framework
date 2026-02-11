# SmartSphere.GenAgent.AgentCatalogService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the AgentCatalogService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**AgentCatalogService** is the administration service responsible for managing AI agent definitions within the SmartSphere.GenAgent Multi-Agent Platform. It owns the concept of an **agent** — a configured AI persona with a system prompt, model settings, and assigned skills — scoped to a tenant.

### Core Responsibilities

| Capability | Description |
|---|---|
| Agent CRUD | Create, read, update, soft-delete (archive) agents within a tenant boundary |
| Agent Versioning | Draft → Published → Archived lifecycle; immutable version snapshots for rollback |
| Skill Assignment | Many-to-many relationship between agents and skills with priority ordering |
| Published Agent Resolution | gRPC endpoint consumed by `AgentRuntimeService` to fetch the active published agent configuration |
| Event Publishing | Publishes domain events (`AgentCreated`, `AgentUpdated`, `AgentPublished`, `AgentArchived`, `AgentSkillsChanged`) to Azure Service Bus |
| Event Subscription | Subscribes to `TenantDeactivated` events to cascade-deactivate all agents for a tenant |
| Audit Logging | Every admin mutation is audit-logged via `Platform.AuditLog` |

### Consumers

- **AdminPortal** — HTTP REST API for UI-driven agent management
- **AgentRuntimeService** — gRPC API to fetch published agent configuration and skill list at runtime
- **ChannelGatewayService** — Subscribes to agent events for agent availability awareness

---

## 2. Architecture & Design Patterns

### Clean Architecture Layers

```
SmartSphere.GenAgent.AgentCatalogService/
├── src/
│   ├── AgentCatalogService.Domain/            # Entities, Value Objects, Domain Events, Interfaces
│   ├── AgentCatalogService.Application/       # CQRS Handlers, Validators, DTOs, Mapping Profiles
│   ├── AgentCatalogService.Infrastructure/    # EF Core DbContext, Repositories, Service Bus Publisher, Event Handlers
│   ├── AgentCatalogService.API/              # gRPC + REST Controllers, Middleware, Program.cs
│   └── AgentCatalogService.Contracts/        # Shared Protobuf definitions, Event contracts
├── tests/
│   ├── AgentCatalogService.UnitTests/
│   ├── AgentCatalogService.IntegrationTests/
│   └── AgentCatalogService.ContractTests/
├── Dockerfile
├── deployment.yaml
└── AgentCatalogService.sln
```

### Key Patterns

- **CQRS** via MediatR — Commands mutate state; Queries are read-only.
- **Domain Events** — Raised in the domain layer, dispatched after `SaveChanges`.
- **Repository Pattern** — Abstracted data access behind `IAgentRepository`, `IAgentVersionRepository`, `IAgentSkillRepository`.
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
| AdminPortal → AgentCatalogService | HTTP REST | See [`HTTP_API.md`](./HTTP_API.md) for full endpoint reference |
| AgentRuntimeService → AgentCatalogService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions and contracts |
| AgentCatalogService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas and Service Bus configuration |
| AgentCatalogService ← Azure Service Bus | Subscription | Subscribes to `tenant-events` topic for `TenantDeactivated` |
| AgentCatalogService → SkillRegistryService | gRPC (optional) | Validate skill IDs exist when assigning skills to agents |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Full REST API endpoint table with methods, routes, descriptions, and request/response examples |
| [`GRPC_API.md`](./GRPC_API.md) | Complete Protobuf definitions for all gRPC services, request/response messages |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic/subscription config, event contracts (C# records), retry policies, outbox pattern |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Full SQL schema, entity definitions, indexes, migration strategy |

### Communication Flow Summary

```
AdminPortal ──HTTP REST──► AgentCatalogService ──Service Bus──► AgentRuntimeService (cache invalidation)
                                    │                           ChannelGatewayService (agent availability)
                                    │
AgentRuntimeService ──gRPC──► AgentCatalogService (GetAgentConfig, ListAgentsByTenant, GetAgentSkills)
                                    │
TenantService ──Service Bus──► AgentCatalogService (TenantDeactivated → cascade deactivate agents)
```

---

## 5. Authentication & Authorization

### REST API (AdminPortal → AgentCatalogService)

- **Azure AD / Entra ID** bearer token authentication.
- JWT validated via `Microsoft.Identity.Web`.
- Role-based authorization:

| Role | Permissions |
|---|---|
| `SuperAdmin` | Full CRUD on all agents across all tenants |
| `TenantAdmin` | Full CRUD on agents within own tenant |
| `AgentEditor` | Create/update agents within own tenant; cannot delete or publish |
| `Viewer` | Read-only access to agents within own tenant |

```csharp
// Program.cs — Authentication setup
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("SuperAdmin", policy => policy.RequireRole("SuperAdmin"));
    options.AddPolicy("TenantAdmin", policy => policy.RequireRole("SuperAdmin", "TenantAdmin"));
    options.AddPolicy("AgentEditor", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "AgentEditor"));
    options.AddPolicy("ReadOnly", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "AgentEditor", "Viewer"));
});

// Endpoint usage
app.MapGet("/api/v1/tenants/{tenantId}/agents", ListAgentsHandler)
   .RequireAuthorization("ReadOnly");

app.MapPost("/api/v1/tenants/{tenantId}/agents", CreateAgentHandler)
   .RequireAuthorization("AgentEditor");

app.MapPost("/api/v1/tenants/{tenantId}/agents/{agentId}/publish", PublishAgentHandler)
   .RequireAuthorization("TenantAdmin");
```

### gRPC API (Runtime Services → AgentCatalogService)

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
| `Agents` | Core agent entity with name, system prompt, model config, tenant scope, status |
| `AgentVersions` | Immutable version snapshots for published agent configurations |
| `AgentSkills` | Junction table linking agents to skills with priority ordering |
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
| Redis | Caching agent configs, published agent data | Connection string (Key Vault) | 5s | N/A |
| Azure Service Bus | Event publishing + tenant event subscription | Connection string (Key Vault) | 30s | N/A |
| Azure Key Vault | Secret retrieval | Managed Identity | 10s | 25 req/s |
| SkillRegistryService | Validate skill IDs during assignment (optional gRPC call) | mTLS + API key | 5s | N/A |

### SkillRegistryService Integration

```csharp
public interface ISkillValidationService
{
    /// <summary>
    /// Validates that all skill IDs exist and are active before assigning to an agent.
    /// Falls back to local cache if SkillRegistryService is unavailable.
    /// </summary>
    Task<Result<List<Guid>>> ValidateSkillIdsAsync(List<Guid> skillIds, CancellationToken ct);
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
    "Audience": "api://smartsphere-agent-catalog-service"
  },
  "ConnectionStrings": {
    "AgentCatalogDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "AgentEventsTopic": "agent-events",
    "TenantEventsSubscription": "agent-catalog-sub",
    "OutboxPollingIntervalSeconds": 5
  },
  "Agent": {
    "DefaultTemperature": 0.7,
    "DefaultMaxTokens": 4096,
    "DefaultModelName": "gpt-4o",
    "MaxSkillsPerAgent": 20,
    "MaxVersionsRetained": 50
  },
  "Redis": {
    "InstanceName": "AgentCatalogService:",
    "DefaultExpirationMinutes": 15,
    "PublishedAgentCacheMinutes": 10
  },
  "FeatureFlags": {
    "EnableSkillValidation": true,
    "EnableVersionAutoArchive": true,
    "EnableAgentCloning": true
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
public class CreateAgentCommandValidator : AbstractValidator<CreateAgentCommand>
{
    public CreateAgentCommandValidator(IAgentRepository repository)
    {
        RuleFor(x => x.TenantId)
            .NotEmpty().WithMessage("Tenant ID is required.");

        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Agent name is required.")
            .MaximumLength(200).WithMessage("Agent name must not exceed 200 characters.")
            .MustAsync(async (cmd, name, ct) =>
                !await repository.NameExistsForTenantAsync(cmd.TenantId, name, ct))
            .WithMessage("An agent with this name already exists in this tenant.");

        RuleFor(x => x.SystemPrompt)
            .NotEmpty().WithMessage("System prompt is required.")
            .MaximumLength(10000).WithMessage("System prompt must not exceed 10,000 characters.");

        RuleFor(x => x.ModelName)
            .NotEmpty().WithMessage("Model name is required.")
            .MaximumLength(100);

        RuleFor(x => x.Temperature)
            .InclusiveBetween(0.0, 2.0).WithMessage("Temperature must be between 0.0 and 2.0.");

        RuleFor(x => x.MaxTokens)
            .InclusiveBetween(1, 128000).WithMessage("MaxTokens must be between 1 and 128,000.");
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
// HTTP 404 → agent not found
// HTTP 409 → agent name conflict within tenant
// HTTP 422 → cannot publish agent (e.g., no skills assigned, invalid config)
// HTTP 429 → rate limit exceeded
// HTTP 500 → unexpected error (logged, generic message returned)
```

### Standardized gRPC Error Handling

```csharp
// gRPC errors use standard status codes
// NOT_FOUND → agent not found or not published
// PERMISSION_DENIED → invalid API key
// FAILED_PRECONDITION → agent is archived or tenant is deactivated
// UNAVAILABLE → downstream service failure
// INTERNAL → unexpected error

catch (AgentNotFoundException ex)
{
    throw new RpcException(new Status(StatusCode.NotFound, ex.Message));
}
catch (AgentNotPublishedException ex)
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
/// Registers all AgentCatalogService health checks: SQL Server, Redis, and Azure Service Bus.
/// Call this once in Program.cs via builder.Services.AddAgentCatalogServiceHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddAgentCatalogServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("AgentCatalogDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "agent-events",
                name: "servicebus-publisher",
                tags: ["messaging", "ready"])
            .AddAzureServiceBusSubscription(
                configuration.GetConnectionString("ServiceBus")!,
                "tenant-events",
                "agent-catalog-sub",
                name: "servicebus-subscriber",
                tags: ["messaging", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddAgentCatalogServiceHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // liveness — always OK if process is up
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // readiness
```

### Structured Logging

```csharp
Log.Information("Agent created: {AgentId} {AgentName} for tenant {TenantId} by {UserId}",
    agent.Id, agent.Name, agent.TenantId, userId);
Log.Information("Agent published: {AgentId} version {Version} by {UserId}",
    agentId, versionNumber, userId);
Log.Warning("Tenant {TenantId} deactivated — archiving {AgentCount} agents",
    tenantId, agentCount);
```

### Dashboard Alerts

- Agent publish failures > 3/hour → Alert
- gRPC P99 latency > 200ms → Alert
- Outbox unprocessed messages > 100 → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Caching Strategy

```csharp
// Cache keys
"agent:{agentId}"                         → Agent details (15 min TTL)
"agent:{agentId}:config"                  → Published agent config for runtime (10 min TTL)
"agent:{agentId}:skills"                  → Agent skill list with priorities (10 min TTL)
"tenant:{tenantId}:agents"                → List of published agents for tenant (10 min TTL)
"tenant:{tenantId}:agents:published"      → Published agent IDs for quick lookup (10 min TTL)
```

- **Runtime reads are cache-first**: gRPC `GetAgentConfig` and `GetAgentSkills` check Redis before SQL.
- **Cache invalidation** is event-driven: when `AgentUpdated`, `AgentPublished`, or `AgentSkillsChanged` events are published, relevant cache entries are evicted.
- **Read-through cache**: gRPC endpoints first check Redis, fall back to SQL, then populate cache.

### Optimization Notes

- **Batch skill fetch**: `GetAgentConfig` returns skills in a single query using an `INCLUDE` (eager load) rather than N+1.
- **Version pagination**: Only the latest N versions are returned by default; older versions require explicit pagination.
- Connection pooling: EF Core uses `MaxPoolSize=100` in the connection string.
- gRPC: Enable response compression for `GetAgentConfig` and `ListAgentsByTenant`.

---

## 13. Security Best Practices

1. **Never store secrets in appsettings** — All secrets come from Azure Key Vault.
2. **Input sanitization** — All string inputs are trimmed and validated via FluentValidation.
3. **SQL injection prevention** — EF Core parameterized queries only; no raw SQL without parameters.
4. **Tenant isolation** — Every query includes a `TenantId` filter. Cross-tenant queries are restricted to `SuperAdmin`.
5. **Audit trail** — Every mutation is logged with who (user ID), what (operation), when (timestamp), and the before/after state.
6. **Concurrency control** — EF Core `RowVersion` prevents lost updates.
7. **HTTPS only** — HSTS headers enforced; gRPC uses TLS.
8. **CORS** — Restricted to AdminPortal origin.
9. **Rate limiting on REST API** — Prevents abuse of admin endpoints.
10. **System prompt protection** — System prompts are never exposed in list endpoints; only returned in detail and gRPC config endpoints.

---

## 14. Testing Strategy

### Unit Tests (AgentCatalogService.UnitTests)

- Test all MediatR handlers (Commands + Queries).
- Test validators with valid and invalid inputs.
- Test domain logic (version lifecycle, skill assignment ordering, status transitions).
- Mock: `IAgentRepository`, `IAgentVersionRepository`, `IEventPublisher`, `ISkillValidationService`.

```csharp
[Fact]
public async Task CreateAgent_ValidCommand_ReturnsAgentId()
{
    // Arrange
    var repository = Substitute.For<IAgentRepository>();
    repository.NameExistsForTenantAsync(Arg.Any<Guid>(), Arg.Any<string>(), Arg.Any<CancellationToken>())
        .Returns(false);
    var handler = new CreateAgentCommandHandler(repository, _mapper, _publisher, _auditLogger);

    // Act
    var result = await handler.Handle(new CreateAgentCommand
    {
        TenantId = Guid.NewGuid(),
        Name = "Booking Agent",
        SystemPrompt = "You are a booking assistant.",
        ModelName = "gpt-4o",
        Temperature = 0.7,
        MaxTokens = 4096
    }, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeEmpty();
    await repository.Received(1).AddAsync(Arg.Any<Agent>(), Arg.Any<CancellationToken>());
}

[Fact]
public async Task PublishAgent_NoSkillsAssigned_ReturnsFailure()
{
    // Arrange
    var agent = AgentTestFactory.CreateDraftAgent(skillCount: 0);
    var repository = Substitute.For<IAgentRepository>();
    repository.GetByIdAsync(agent.Id, Arg.Any<CancellationToken>()).Returns(agent);
    var handler = new PublishAgentCommandHandler(repository, _versionRepo, _publisher, _auditLogger);

    // Act
    var result = await handler.Handle(new PublishAgentCommand { AgentId = agent.Id }, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeFalse();
    result.Error.Should().Contain("at least one skill");
}
```

### Integration Tests (AgentCatalogService.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Test full request pipelines (HTTP → Handler → DB → Event).
- Test gRPC endpoints with `Grpc.Net.Client`.
- Test outbox publishing flow.
- Test tenant deactivation cascade via Service Bus message.

### Contract Tests (AgentCatalogService.ContractTests)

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
| Namespace | `SmartSphere.GenAgent.AgentCatalogService.{Layer}` | `SmartSphere.GenAgent.AgentCatalogService.Domain` |
| Entity | PascalCase, singular | `Agent`, `AgentVersion` |
| Interface | `I` prefix | `IAgentRepository` |
| Command | `{Verb}{Noun}Command` | `CreateAgentCommand` |
| Query | `Get{Noun}Query` | `GetAgentByIdQuery` |
| Handler | `{CommandName}Handler` | `CreateAgentCommandHandler` |
| Validator | `{CommandName}Validator` | `CreateAgentCommandValidator` |
| Event | `{Noun}{Verb}Event` | `AgentCreatedEvent` |
| DTO | `{Noun}Dto` / `{Noun}Response` | `AgentDto`, `AgentListResponse` |

### Project Structure (per layer)

```
AgentCatalogService.Domain/
├── Entities/
│   ├── Agent.cs
│   ├── AgentVersion.cs
│   └── AgentSkill.cs
├── ValueObjects/
│   └── AgentStatus.cs              # Draft, Published, Archived
├── Events/
│   ├── AgentCreatedDomainEvent.cs
│   ├── AgentPublishedDomainEvent.cs
│   └── AgentSkillsChangedDomainEvent.cs
├── Interfaces/
│   ├── IAgentRepository.cs
│   ├── IAgentVersionRepository.cs
│   └── IAgentSkillRepository.cs
└── Exceptions/
    ├── AgentNotFoundException.cs
    ├── AgentNotPublishedException.cs
    └── DuplicateAgentNameException.cs

AgentCatalogService.Application/
├── Agents/
│   ├── Commands/
│   │   ├── CreateAgent/
│   │   │   ├── CreateAgentCommand.cs
│   │   │   ├── CreateAgentCommandHandler.cs
│   │   │   └── CreateAgentCommandValidator.cs
│   │   ├── UpdateAgent/
│   │   │   └── ...
│   │   ├── PublishAgent/
│   │   │   └── ...
│   │   ├── ArchiveAgent/
│   │   │   └── ...
│   │   └── AssignSkills/
│   │       └── ...
│   ├── Queries/
│   │   ├── GetAgentById/
│   │   │   ├── GetAgentByIdQuery.cs
│   │   │   └── GetAgentByIdQueryHandler.cs
│   │   ├── GetAgentsByTenant/
│   │   │   └── ...
│   │   └── GetAgentVersions/
│   │       └── ...
│   └── DTOs/
│       ├── AgentDto.cs
│       ├── AgentDetailDto.cs
│       ├── AgentVersionDto.cs
│       ├── AgentSkillDto.cs
│       └── AgentListResponse.cs
├── Common/
│   ├── Behaviours/
│   │   ├── ValidationBehaviour.cs
│   │   ├── LoggingBehaviour.cs
│   │   └── AuditBehaviour.cs
│   └── Mappings/
│       └── AgentMappingConfig.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| gRPC calls return `NOT_FOUND` | Agent exists but is not published | Verify agent status is `Published`; check `AgentVersions` table |
| gRPC calls return `UNAVAILABLE` | AgentCatalogService pod not ready | Check health endpoint, verify DB connectivity |
| Agent publish fails with 422 | No skills assigned to agent | Assign at least one skill before publishing |
| Events not published | Outbox worker stopped or Service Bus connection lost | Check outbox table for unprocessed rows; verify SB connection string |
| 401 on REST API | Expired/invalid JWT token | Verify Azure AD configuration; check token audience |
| Stale agent config at runtime | Cache not invalidated after update | Check event publishing; verify Redis cache eviction logic |
| Skill assignment fails | SkillRegistryService unavailable or skill ID invalid | Check SkillRegistryService health; verify skill IDs exist |
| Tenant deactivation not cascading | Subscription filter misconfigured | Verify `agent-catalog-sub` filter includes `TenantDeactivated` |
| Concurrent update failures | Optimistic concurrency (RowVersion mismatch) | Retry the operation; inform user of conflict |
| Migration failures | Schema drift between environments | Run `dotnet ef migrations script --idempotent` and review |

---

## 18. Notes for AI Agents

### When generating code for AgentCatalogService:

1. **Always use CQRS** — Every operation is either a `Command` or `Query` handled by MediatR.
2. **Always include audit logging** — Use `Platform.AuditLog` in every command handler: `_auditLogger.LogAsync(action, entityType, entityId, userId, oldValue, newValue)`.
3. **Always include correlation ID** — Extract from `HttpContext` or gRPC metadata and propagate.
4. **Always validate** — Every command must have a FluentValidation validator. The `ValidationBehaviour` pipeline runs validators automatically.
5. **Prefer async/await** — All I/O operations must be async. Use `CancellationToken` everywhere.
6. **Use Result pattern** — Return `Result<T>` from handlers, not exceptions for expected failures.
7. **Tenant isolation** — Never return data across tenant boundaries unless the user has `SuperAdmin` role.
8. **Cache-first for gRPC reads** — Check Redis before SQL for published agent configs. Cache with appropriate TTL.
9. **Outbox for events** — Never publish directly to Service Bus from a command handler. Always write to the outbox table in the same DB transaction.
10. **Soft delete only** — Never hard-delete agents. Set `Status = Archived` and `UpdatedAt`.
11. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.
12. **Follow the folder structure** — Commands in `Commands/{Name}/`, Queries in `Queries/{Name}/`, one file per class.
13. **Use Mapster for mapping** — Do not write manual mapping code. Configure in `AgentMappingConfig.cs`.
14. **Version immutability** — Once an `AgentVersion` is created (published), it must never be modified. Create a new version instead.
15. **Skill priority ordering** — When assigning skills, always persist the `Priority` field. Skills are ordered by priority during agent execution.
16. **Health checks** — Use the single `AddAgentCatalogServiceHealthChecks()` extension method. Never scatter health checks across `Program.cs`.
17. **Cost tracking awareness** — Agent configs include `ModelName` and `MaxTokens` which affect runtime cost. Ensure these are validated and bounded.

### Common pitfalls:

- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode connection strings — Everything comes from Key Vault via configuration.
- **Do NOT** catch generic `Exception` — Catch specific exceptions; let the global handler manage unexpected ones.
- **Do NOT** return EF entities from API endpoints — Always map to DTOs.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.
- **Do NOT** expose system prompts in list/search endpoints — Only in detail views and gRPC config responses.
- **Do NOT** allow publishing an agent with zero skills — The publish command must validate at least one skill is assigned.

# SmartSphere.GenAgent.Platform.AuditLog — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.AuditLog package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.AuditLog** provides comprehensive audit logging for **all admin operations** across the SmartSphere.GenAgent Multi-Agent Platform. Every mutation (create, update, delete) on any managed entity is recorded with full context: who performed the action, what changed (before/after state), when, and from where.

### Core Responsibilities

| Capability | Description |
|---|---|
| Audit Logger Interface | `IAuditLogger` for explicit audit log recording |
| MediatR Pipeline Behavior | Auto-captures audit for commands decorated with `[Audited]` |
| EF Core Interceptor | Automatic change-tracking audit on SaveChanges |
| Audit Log Storage | Each service stores audit entries in its own database (`AuditLogs` table) |
| Audit Log Querying | `IAuditLogRepository` with filtering by user, entity, date range, action |
| Audit Entry Model | Rich model with before/after JSON snapshots, IP address, correlation ID |

### Audit Philosophy

- **Every admin mutation is audited** — no exceptions.
- **Before/after state captured** — enables full reconstructability.
- **Stored per-service** — each microservice owns its audit log table (no centralized audit DB).
- **Immutable** — audit entries are append-only; never updated or deleted.

---

## 2. Architecture & Design Patterns

### Audit Capture Flow

```
Admin Request
    │
    ├─► [MediatR Pipeline] AuditBehavior<TCommand, TResponse>
    │       │
    │       ├── Captures command "before state" via IAuditSnapshotProvider
    │       ├── Executes handler
    │       ├── Captures "after state"
    │       └── Writes AuditLogEntry via IAuditLogger
    │
    └─► [EF Core Interceptor] AuditSaveChangesInterceptor
            │
            ├── Detects Added/Modified/Deleted entities on SaveChanges
            ├── Serializes before/after values
            └── Writes AuditLogEntry to AuditLogs table in same transaction
```

### Dual Audit Strategy

| Mechanism | When Used | Granularity |
|---|---|---|
| **MediatR Behavior** | Command-level audit (business operations) | One entry per command — captures business intent |
| **EF Core Interceptor** | Entity-level audit (property changes) | One entry per changed entity — captures data changes |

Services can use one or both mechanisms depending on needs. The MediatR behavior is recommended for business-level audit trails; the EF interceptor for data-level compliance.

### Audit Entry Lifecycle

```
1. Command received → MediatR pipeline triggers
2. "Before state" snapshot captured (query current entity)
3. Command handler executes
4. "After state" snapshot captured (from handler result or re-query)
5. AuditLogEntry created with full context
6. Entry persisted to AuditLogs table
7. Entry is IMMUTABLE from this point forward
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
    <PackageId>SmartSphere.GenAgent.Platform.AuditLog</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="MediatR" Version="12.4.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="10.0.0" />
    <PackageReference Include="System.Text.Json" Version="10.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\SmartSphere.GenAgent.Platform.Common.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Observability\SmartSphere.GenAgent.Platform.Observability.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Security\SmartSphere.GenAgent.Platform.Security.csproj" />
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| MediatR | 12.4.1 | Pipeline behavior for command-level audit |
| Microsoft.EntityFrameworkCore | 10.0.0 | EF Core interceptor for entity-level audit |
| System.Text.Json | 10.0.0 | Serialization of before/after snapshots |
| **Platform.Common** | (project ref) | `AuditableEntity`, `ISystemClock`, `ErrorCodes`, `Guard` |
| **Platform.Observability** | (project ref) | `ICorrelationIdAccessor` for correlation ID in audit entries |
| **Platform.Security** | (project ref) | `ICurrentUserAccessor` for user context in audit entries |

---

## 4. Public API Surface

### 4.1 IAuditLogger Interface

```csharp
public interface IAuditLogger
{
    /// <summary>
    /// Records an audit log entry for a specific action.
    /// </summary>
    Task LogAsync(
        string action,
        string entityType,
        string entityId,
        string? oldValue = null,
        string? newValue = null,
        Dictionary<string, string>? metadata = null,
        CancellationToken ct = default);

    /// <summary>
    /// Records an audit log entry with typed before/after values (auto-serialized to JSON).
    /// </summary>
    Task LogAsync<T>(
        string action,
        string entityType,
        string entityId,
        T? oldValue = default,
        T? newValue = default,
        Dictionary<string, string>? metadata = null,
        CancellationToken ct = default);
}
```

### 4.2 AuditLogEntry Model

```csharp
public sealed class AuditLogEntry
{
    public Guid Id { get; init; } = Guid.NewGuid();
    public required Guid TenantId { get; init; }
    public required string UserId { get; init; }
    public required string UserEmail { get; init; }
    public required string Action { get; init; }          // "Created", "Updated", "Deleted", "Enabled", "Disabled"
    public required string EntityType { get; init; }       // "Agent", "Skill", "Tenant", etc.
    public required string EntityId { get; init; }
    public string? OldValue { get; init; }                 // JSON snapshot of previous state
    public string? NewValue { get; init; }                 // JSON snapshot of new state
    public string? IpAddress { get; init; }
    public required string CorrelationId { get; init; }
    public required string ServiceName { get; init; }
    public Dictionary<string, string> Metadata { get; init; } = [];
    public DateTimeOffset Timestamp { get; init; }
}
```

### 4.3 Audit Actions Constants

```csharp
public static class AuditActions
{
    public const string Created = "Created";
    public const string Updated = "Updated";
    public const string Deleted = "Deleted";
    public const string Enabled = "Enabled";
    public const string Disabled = "Disabled";
    public const string Assigned = "Assigned";
    public const string Unassigned = "Unassigned";
    public const string ConfigChanged = "ConfigChanged";
    public const string RoleChanged = "RoleChanged";
    public const string ApiKeyRotated = "ApiKeyRotated";
    public const string QuotaUpdated = "QuotaUpdated";
}
```

### 4.4 MediatR Audit Behavior

```csharp
/// <summary>
/// Marker attribute to enable automatic audit logging for a command.
/// </summary>
[AttributeUsage(AttributeTargets.Class)]
public sealed class AuditedAttribute : Attribute
{
    public string Action { get; }
    public string EntityType { get; }

    public AuditedAttribute(string action, string entityType)
    {
        Action = action;
        EntityType = entityType;
    }
}

/// <summary>
/// MediatR pipeline behavior that auto-captures audit for commands decorated with [Audited].
/// </summary>
public sealed class AuditBehavior<TCommand, TResponse> : IPipelineBehavior<TCommand, TResponse>
    where TCommand : IRequest<TResponse>
{
    private readonly IAuditLogger _auditLogger;
    private readonly IAuditSnapshotProvider<TCommand>? _snapshotProvider;

    // Checks if TCommand has [Audited] attribute
    // If yes: captures before state, executes handler, captures after state, logs audit
    // If no: passes through to next behavior
    public async Task<TResponse> Handle(
        TCommand request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct);
}

/// <summary>
/// Optional interface to provide before/after snapshots for audit.
/// Implement per-command for custom snapshot logic.
/// </summary>
public interface IAuditSnapshotProvider<in TCommand>
{
    Task<string?> GetBeforeSnapshotAsync(TCommand command, CancellationToken ct);
    Task<string?> GetAfterSnapshotAsync(TCommand command, CancellationToken ct);
    string GetEntityId(TCommand command);
}
```

### 4.5 EF Core Audit Interceptor

```csharp
/// <summary>
/// EF Core SaveChanges interceptor that auto-records audit log entries
/// for all Added, Modified, and Deleted entities that extend AuditableEntity.
/// </summary>
public sealed class AuditSaveChangesInterceptor : SaveChangesInterceptor
{
    // On SaveChanges:
    // 1. Scans ChangeTracker for modified AuditableEntity instances
    // 2. Serializes original values (before) and current values (after)
    // 3. Creates AuditLogEntry for each changed entity
    // 4. Adds entries to the same DbContext (same transaction)
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default);
}
```

### 4.6 IAuditLogRepository

```csharp
public interface IAuditLogRepository
{
    Task<AuditLogEntry?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<PagedResponse<AuditLogEntry>> GetPagedAsync(AuditLogQuery query, CancellationToken ct = default);
    Task<IReadOnlyList<AuditLogEntry>> GetByEntityAsync(string entityType, string entityId, CancellationToken ct = default);
    Task<IReadOnlyList<AuditLogEntry>> GetByUserAsync(string userId, DateTimeOffset? from, DateTimeOffset? to, CancellationToken ct = default);
    Task<IReadOnlyList<AuditLogEntry>> GetByCorrelationIdAsync(string correlationId, CancellationToken ct = default);
}

public sealed record AuditLogQuery
{
    public Guid? TenantId { get; init; }
    public string? UserId { get; init; }
    public string? EntityType { get; init; }
    public string? EntityId { get; init; }
    public string? Action { get; init; }
    public DateTimeOffset? FromDate { get; init; }
    public DateTimeOffset? ToDate { get; init; }
    public string? CorrelationId { get; init; }
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 50;
}
```

### 4.7 Extension Method

```csharp
public static class AuditLogServiceCollectionExtensions
{
    /// <summary>
    /// Registers audit logging services: IAuditLogger, IAuditLogRepository,
    /// MediatR AuditBehavior, and EF Core AuditSaveChangesInterceptor.
    /// </summary>
    public static IServiceCollection AddPlatformAuditLog(
        this IServiceCollection services,
        string serviceName);
}
```

---

## 5. Configuration & Registration

### Service Registration

```csharp
// Program.cs of consuming service
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddPlatformAuditLog("agent-service");

// The AuditSaveChangesInterceptor is automatically added to any DbContext
// registered with AddPlatformData<TContext>()
```

### What AddPlatformAuditLog Registers

```csharp
public static IServiceCollection AddPlatformAuditLog(
    this IServiceCollection services,
    string serviceName)
{
    services.AddScoped<IAuditLogger, AuditLogger>();
    services.AddScoped<IAuditLogRepository, AuditLogRepository>();
    services.AddScoped<AuditSaveChangesInterceptor>();
    services.AddSingleton(new AuditLogOptions { ServiceName = serviceName });

    // Register MediatR pipeline behavior
    services.AddTransient(typeof(IPipelineBehavior<,>), typeof(AuditBehavior<,>));

    return services;
}
```

### Database Table (created by EF Core migration in each service)

```sql
CREATE TABLE [dbo].[AuditLogs] (
    [Id]            UNIQUEIDENTIFIER NOT NULL DEFAULT NEWSEQUENTIALID(),
    [TenantId]      UNIQUEIDENTIFIER NOT NULL,
    [UserId]        NVARCHAR(256)    NOT NULL,
    [UserEmail]     NVARCHAR(256)    NOT NULL,
    [Action]        NVARCHAR(64)     NOT NULL,
    [EntityType]    NVARCHAR(128)    NOT NULL,
    [EntityId]      NVARCHAR(256)    NOT NULL,
    [OldValue]      NVARCHAR(MAX)    NULL,
    [NewValue]      NVARCHAR(MAX)    NULL,
    [IpAddress]     NVARCHAR(64)     NULL,
    [CorrelationId] NVARCHAR(128)    NOT NULL,
    [ServiceName]   NVARCHAR(64)     NOT NULL,
    [Metadata]      NVARCHAR(MAX)    NULL,
    [Timestamp]     DATETIMEOFFSET   NOT NULL,
    CONSTRAINT [PK_AuditLogs] PRIMARY KEY CLUSTERED ([Id])
);

CREATE INDEX [IX_AuditLogs_TenantId_Timestamp] ON [dbo].[AuditLogs] ([TenantId], [Timestamp] DESC);
CREATE INDEX [IX_AuditLogs_EntityType_EntityId] ON [dbo].[AuditLogs] ([EntityType], [EntityId]);
CREATE INDEX [IX_AuditLogs_UserId] ON [dbo].[AuditLogs] ([UserId]);
CREATE INDEX [IX_AuditLogs_CorrelationId] ON [dbo].[AuditLogs] ([CorrelationId]);
```

### EF Core Configuration (in each service's DbContext)

```csharp
public sealed class AuditLogEntityConfiguration : IEntityTypeConfiguration<AuditLogEntry>
{
    public void Configure(EntityTypeBuilder<AuditLogEntry> builder)
    {
        builder.ToTable("AuditLogs");
        builder.HasKey(x => x.Id);
        builder.Property(x => x.UserId).HasMaxLength(256).IsRequired();
        builder.Property(x => x.UserEmail).HasMaxLength(256).IsRequired();
        builder.Property(x => x.Action).HasMaxLength(64).IsRequired();
        builder.Property(x => x.EntityType).HasMaxLength(128).IsRequired();
        builder.Property(x => x.EntityId).HasMaxLength(256).IsRequired();
        builder.Property(x => x.OldValue).HasColumnType("nvarchar(max)");
        builder.Property(x => x.NewValue).HasColumnType("nvarchar(max)");
        builder.Property(x => x.IpAddress).HasMaxLength(64);
        builder.Property(x => x.CorrelationId).HasMaxLength(128).IsRequired();
        builder.Property(x => x.ServiceName).HasMaxLength(64).IsRequired();
        builder.Property(x => x.Metadata)
            .HasConversion(
                v => JsonSerializer.Serialize(v, JsonSerializerOptions.Default),
                v => JsonSerializer.Deserialize<Dictionary<string, string>>(v, JsonSerializerOptions.Default) ?? []);

        builder.HasIndex(x => new { x.TenantId, x.Timestamp }).IsDescending(false, true);
        builder.HasIndex(x => new { x.EntityType, x.EntityId });
        builder.HasIndex(x => x.UserId);
        builder.HasIndex(x => x.CorrelationId);
    }
}
```

---

## 6. Usage Examples

### 6.1 Explicit Audit Logging

```csharp
public class TenantService(IAuditLogger auditLogger)
{
    public async Task<Result<Tenant>> UpdateTenantAsync(UpdateTenantCommand command, CancellationToken ct)
    {
        var tenant = await _repository.GetByIdAsync(command.TenantId, ct);
        if (tenant is null)
            return Result<Tenant>.Failure(Error.NotFound("Tenant", command.TenantId));

        var oldValue = tenant;   // capture before state

        tenant.Name = command.Name;
        tenant.MaxAgents = command.MaxAgents;
        await _unitOfWork.SaveChangesAsync(ct);

        await auditLogger.LogAsync(
            action: AuditActions.Updated,
            entityType: "Tenant",
            entityId: tenant.Id.ToString(),
            oldValue: oldValue,
            newValue: tenant,
            metadata: new Dictionary<string, string>
            {
                ["ChangedFields"] = "Name,MaxAgents"
            },
            ct: ct);

        return Result<Tenant>.Success(tenant);
    }
}
```

### 6.2 Automatic Audit via MediatR [Audited] Attribute

```csharp
// Command definition
[Audited(AuditActions.Created, "Agent")]
public sealed record CreateAgentCommand(
    Guid TenantId,
    string Name,
    string? Description) : IRequest<Result<AgentResponse>>;

// Snapshot provider (optional — for custom before/after logic)
public sealed class CreateAgentSnapshotProvider : IAuditSnapshotProvider<CreateAgentCommand>
{
    public Task<string?> GetBeforeSnapshotAsync(CreateAgentCommand command, CancellationToken ct)
        => Task.FromResult<string?>(null); // no "before" for creates

    public async Task<string?> GetAfterSnapshotAsync(CreateAgentCommand command, CancellationToken ct)
    {
        // The behavior will auto-serialize the response if no provider is registered
        return null;
    }

    public string GetEntityId(CreateAgentCommand command) => command.Name;
}
```

### 6.3 Automatic Audit via EF Core Interceptor

```csharp
// No code needed in the service — the interceptor auto-detects changes.
// When SaveChangesAsync is called, the interceptor:
// 1. Scans ChangeTracker for Modified/Added/Deleted AuditableEntity instances
// 2. Creates AuditLogEntry for each changed entity
// 3. Persists entries in the same transaction

// To exclude an entity from EF interceptor audit, apply:
[ExcludeFromAudit]
public class TransientCacheEntry : BaseEntity { /* ... */ }
```

### 6.4 Querying Audit Logs

```csharp
public class AuditController(IAuditLogRepository auditLogRepository)
{
    [HttpGet("audit-logs")]
    public async Task<IActionResult> GetAuditLogs([FromQuery] AuditLogQuery query)
    {
        var result = await auditLogRepository.GetPagedAsync(query);
        return Ok(result);
    }

    [HttpGet("audit-logs/entity/{entityType}/{entityId}")]
    public async Task<IActionResult> GetEntityHistory(string entityType, string entityId)
    {
        var entries = await auditLogRepository.GetByEntityAsync(entityType, entityId);
        return Ok(entries);
    }
}
```

### 6.5 Audit Log for Delete Operations

```csharp
[Audited(AuditActions.Deleted, "Skill")]
public sealed record DeleteSkillCommand(Guid SkillId) : IRequest<Result>;

public sealed class DeleteSkillHandler(
    IRepository<Skill> repository,
    IUnitOfWork unitOfWork) : IRequestHandler<DeleteSkillCommand, Result>
{
    public async Task<Result> Handle(DeleteSkillCommand request, CancellationToken ct)
    {
        var skill = await repository.GetByIdAsync(request.SkillId, ct);
        if (skill is null) return Result.Failure(Error.NotFound("Skill", request.SkillId));

        // Soft delete
        skill.IsActive = false;
        skill.DeletedAt = DateTimeOffset.UtcNow;
        await unitOfWork.SaveChangesAsync(ct);

        // AuditBehavior auto-captures the before state (active skill) and after state (soft-deleted)
        return Result.Success();
    }
}
```

---

## 7. Integration with Other Platform Packages

| Package | Integration |
|---|---|
| **Platform.Common** | Uses `AuditableEntity` for detecting auditable entities, `ISystemClock`, `Guard`, `PagedResponse<T>` |
| **Platform.Observability** | Uses `ICorrelationIdAccessor` to include correlation ID in every audit entry |
| **Platform.Security** | Uses `ICurrentUserAccessor` to auto-populate UserId, UserEmail, TenantId, IpAddress |
| **Platform.Data** | `AuditSaveChangesInterceptor` hooks into EF Core DbContext registered via Platform.Data |
| **Platform.Messaging** | Audit entries could trigger integration events for centralized audit aggregation (optional) |
| **Platform.gRPC** | N/A — audit is captured at the service/command level, not the transport level |
| **Platform.CostTracking** | N/A — cost tracking and audit are independent cross-cutting concerns |

### Dependency Direction

```
Platform.Common
    ↑
Platform.Observability + Platform.Security
    ↑
Platform.AuditLog  (depends on Common, Observability, Security)
    ↑
All admin-facing services
```

---

## 8. Error Handling

### Audit Logging Failures

| Scenario | Behavior |
|---|---|
| Audit persistence fails | Logs error via `ILogger`, does NOT fail the original request |
| User context unavailable | Uses "system" as default UserId/UserEmail |
| Serialization of old/new value fails | Stores `"[Serialization Error]"` in OldValue/NewValue field |
| Database connection failure | Logs critical error, buffers entries for retry (configurable) |

### Design Principle: Audit Failures Must Not Block Business Operations

```csharp
// Inside AuditLogger.LogAsync
try
{
    var entry = BuildAuditEntry(action, entityType, entityId, oldValue, newValue, metadata);
    _dbContext.Set<AuditLogEntry>().Add(entry);
    await _dbContext.SaveChangesAsync(ct);
}
catch (Exception ex)
{
    _logger.LogError(ex,
        "Failed to persist audit log for {Action} on {EntityType}/{EntityId}",
        action, entityType, entityId);
    // Do NOT re-throw — audit failure must not break the business operation
}
```

---

## 9. Testing Strategy

### 9.1 Testing Explicit Audit Logging

```csharp
[Fact]
public async Task AuditLogger_LogAsync_ShouldPersistEntry()
{
    var dbContext = CreateInMemoryDbContext();
    var userAccessor = Mock.Of<ICurrentUserAccessor>(x =>
        x.UserId == "user-1" &&
        x.Email == "admin@test.com" &&
        x.TenantId == Guid.NewGuid());
    var correlationAccessor = Mock.Of<ICorrelationIdAccessor>(x =>
        x.CorrelationId == "corr-123");

    var logger = new AuditLogger(dbContext, userAccessor, correlationAccessor,
        new AuditLogOptions { ServiceName = "test-service" },
        Mock.Of<ILogger<AuditLogger>>());

    await logger.LogAsync(
        AuditActions.Created, "Agent", "agent-1",
        oldValue: (string?)null, newValue: "{\"name\":\"TestAgent\"}");

    var entries = await dbContext.Set<AuditLogEntry>().ToListAsync();
    entries.Should().HaveCount(1);
    entries[0].Action.Should().Be("Created");
    entries[0].EntityType.Should().Be("Agent");
    entries[0].NewValue.Should().Contain("TestAgent");
}
```

### 9.2 Testing MediatR Audit Behavior

```csharp
[Fact]
public async Task AuditBehavior_ForAuditedCommand_ShouldLogAudit()
{
    var mockAuditLogger = new Mock<IAuditLogger>();
    var behavior = new AuditBehavior<CreateAgentCommand, Result<AgentResponse>>(
        mockAuditLogger.Object, snapshotProvider: null);

    var command = new CreateAgentCommand(Guid.NewGuid(), "TestAgent", "desc");
    var expectedResponse = Result<AgentResponse>.Success(new AgentResponse { Id = Guid.NewGuid() });

    await behavior.Handle(command, () => Task.FromResult(expectedResponse), CancellationToken.None);

    mockAuditLogger.Verify(x => x.LogAsync(
        AuditActions.Created,
        "Agent",
        It.IsAny<string>(),
        It.IsAny<string?>(),
        It.IsAny<string?>(),
        It.IsAny<Dictionary<string, string>?>(),
        It.IsAny<CancellationToken>()), Times.Once);
}
```

### 9.3 Testing EF Core Interceptor

```csharp
[Fact]
public async Task AuditInterceptor_OnModify_ShouldCreateAuditEntry()
{
    var dbContext = CreateDbContextWithInterceptor();

    var agent = new Agent("Test", tenantId, "description");
    dbContext.Agents.Add(agent);
    await dbContext.SaveChangesAsync();

    agent.Name = "Updated Name";
    await dbContext.SaveChangesAsync(); // interceptor fires

    var auditEntries = await dbContext.Set<AuditLogEntry>().ToListAsync();
    auditEntries.Should().Contain(e =>
        e.Action == AuditActions.Updated &&
        e.EntityType == "Agent" &&
        e.OldValue!.Contains("Test") &&
        e.NewValue!.Contains("Updated Name"));
}
```

### 9.4 Testing Audit Query Repository

```csharp
[Fact]
public async Task AuditLogRepository_GetPaged_ShouldFilterByTenant()
{
    var dbContext = await SeedAuditEntries(tenantA: 5, tenantB: 3);
    var repo = new AuditLogRepository(dbContext);

    var query = new AuditLogQuery { TenantId = tenantAId, Page = 1, PageSize = 10 };
    var result = await repo.GetPagedAsync(query);

    result.TotalCount.Should().Be(5);
    result.Items.Should().AllSatisfy(e => e.TenantId.Should().Be(tenantAId));
}
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.AuditLog</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Audit logging infrastructure for SmartSphere.GenAgent admin operations</Description>
  <PackageTags>smartsphere;genagent;audit;logging;compliance</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Bug fix in serialization | Patch | 1.0.0 → 1.0.1 |
| New AuditActions constant | Minor | 1.0.1 → 1.1.0 |
| Breaking change to IAuditLogger | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
dotnet pack src/packages/SmartSphere.GenAgent.Platform.AuditLog -c Release -o ./artifacts
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.AuditLog.*.nupkg --source "SmartSphereFeed"
```

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.AuditLog/
├── Attributes/
│   ├── AuditedAttribute.cs
│   └── ExcludeFromAuditAttribute.cs
├── Behaviors/
│   └── AuditBehavior.cs
├── Constants/
│   └── AuditActions.cs
├── Interceptors/
│   └── AuditSaveChangesInterceptor.cs
├── Interfaces/
│   ├── IAuditLogger.cs
│   ├── IAuditLogRepository.cs
│   └── IAuditSnapshotProvider.cs
├── Models/
│   ├── AuditLogEntry.cs
│   └── AuditLogQuery.cs
├── Persistence/
│   ├── AuditLogEntityConfiguration.cs
│   └── AuditLogRepository.cs
├── Services/
│   └── AuditLogger.cs
├── AuditLogOptions.cs
└── AuditLogServiceCollectionExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Interfaces | `I` prefix | `IAuditLogger`, `IAuditLogRepository` |
| Behaviors | `*Behavior` | `AuditBehavior<TCommand, TResponse>` |
| Interceptors | `*Interceptor` | `AuditSaveChangesInterceptor` |
| Attributes | `*Attribute` | `AuditedAttribute` |
| Constants | Static class | `AuditActions.Created` |

### Coding Rules

- Audit entries are **immutable** — no update or delete operations.
- All timestamps use `DateTimeOffset` in UTC.
- JSON serialization uses `System.Text.Json` with camelCase.
- The `AuditLogs` table must be included in each service's EF Core migrations.
- Audit logging failures are logged but never propagated to callers.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Immutability contract** — audit entries must never be updatable or deletable. Do not add Update/Delete methods to `IAuditLogRepository`.
2. **Backward compatibility** — changes to `AuditLogEntry` schema require careful migration. Adding new nullable columns is safe; renaming or removing is not.
3. **Performance** — the EF Core interceptor runs on every `SaveChangesAsync`. Keep serialization fast and avoid deep object graphs.
4. **Transaction boundary** — the interceptor writes audit entries in the same transaction as business data. Do not change this — it ensures consistency.

### When Using This Package from a Service

1. **Call `AddPlatformAuditLog(serviceName)` in Program.cs**.
2. **Decorate commands with `[Audited]`** for automatic MediatR-level audit.
3. **Include `AuditLogEntry` in your DbContext** — apply `AuditLogEntityConfiguration`.
4. **Use `IAuditLogger` directly** for operations outside MediatR (e.g., background jobs).
5. **Query audit logs via `IAuditLogRepository`** — never query the `AuditLogs` table directly with raw SQL.

### Common Mistakes to Avoid

- Do NOT make audit entries mutable.
- Do NOT log sensitive data (passwords, API keys) in OldValue/NewValue — redact or exclude.
- Do NOT throw from IAuditLogger — audit failures must be swallowed with error logging.
- Do NOT create a separate audit database — each service owns its audit table.
- Do NOT skip the `[Audited]` attribute on admin mutation commands.

# SmartSphere.GenAgent.ToolExecutionService — DATABASE_SCHEMA.md

> **Phase 2 Service** — Schema designed now for future implementation.

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `ToolExecutionDb`

### Table: `ExecutionLogs`

```sql
CREATE TABLE ExecutionLogs (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    SkillId         UNIQUEIDENTIFIER NOT NULL,
    SkillName       NVARCHAR(200)    NOT NULL,
    FunctionName    NVARCHAR(200)    NOT NULL,
    CorrelationId   NVARCHAR(100)    NOT NULL,
    SessionId       UNIQUEIDENTIFIER NULL,
    AgentId         UNIQUEIDENTIFIER NULL,

    -- Input/Output
    InputJson       NVARCHAR(MAX)    NULL,                 -- Sanitized input (no secrets)
    OutputJson      NVARCHAR(MAX)    NULL,                 -- Sanitized output
    OutputSizeBytes INT              NOT NULL DEFAULT 0,

    -- Execution Details
    HttpMethod      NVARCHAR(10)     NULL,                 -- GET, POST, PUT, DELETE
    ExternalUrl     NVARCHAR(2000)   NULL,                 -- Target API URL (no query params with secrets)
    HttpStatusCode  INT              NULL,
    Status          NVARCHAR(50)     NOT NULL,              -- Success, Failed, Timeout, CircuitBreakerOpen, ValidationFailed
    ErrorMessage    NVARCHAR(MAX)    NULL,
    ErrorType       NVARCHAR(200)    NULL,                 -- Exception type or HTTP error category

    -- Performance
    DurationMs      BIGINT           NOT NULL DEFAULT 0,
    RetryCount      INT              NOT NULL DEFAULT 0,

    -- Cost
    Cost            DECIMAL(18,6)    NOT NULL DEFAULT 0,

    -- Timestamps
    ExecutedAt      DATETIMEOFFSET   NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_ExecutionLogs_TenantId_ExecutedAt ON ExecutionLogs (TenantId, ExecutedAt DESC);
CREATE INDEX IX_ExecutionLogs_SkillId_ExecutedAt ON ExecutionLogs (SkillId, ExecutedAt DESC);
CREATE INDEX IX_ExecutionLogs_CorrelationId ON ExecutionLogs (CorrelationId);
CREATE INDEX IX_ExecutionLogs_SessionId ON ExecutionLogs (SessionId) WHERE SessionId IS NOT NULL;
CREATE INDEX IX_ExecutionLogs_Status ON ExecutionLogs (Status, ExecutedAt DESC);
```

### Table: `CircuitBreakerState`

```sql
CREATE TABLE CircuitBreakerState (
    Id                      UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    SkillId                 UNIQUEIDENTIFIER NOT NULL UNIQUE,
    State                   NVARCHAR(20)     NOT NULL DEFAULT 'Closed',  -- Closed, Open, HalfOpen
    ConsecutiveFailures     INT              NOT NULL DEFAULT 0,
    LastFailureAt           DATETIMEOFFSET   NULL,
    LastSuccessAt           DATETIMEOFFSET   NULL,
    OpenedAt                DATETIMEOFFSET   NULL,
    HalfOpenAt              DATETIMEOFFSET   NULL,
    BreakDurationSeconds    INT              NOT NULL DEFAULT 60,
    UpdatedAt               DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_CircuitBreakerState_State ON CircuitBreakerState (State) WHERE State != 'Closed';
```

---

## Entity Relationship Summary

```
ExecutionLogs — standalone (no FK to other tables; references are logical)
CircuitBreakerState — one per skill
```

> **Note:** ExecutionLogs reference `TenantId`, `SkillId`, `AgentId`, `SessionId` logically but do not have foreign keys to other databases. These are cross-service references used for querying and correlation.

---

## Data Retention Policy

- **ExecutionLogs**: Retain for 30 days. Older records archived to cold storage or deleted.
- **CircuitBreakerState**: No retention policy — persistent state per skill.

### Cleanup Job

```sql
-- Run daily via SQL Agent Job or background worker
DELETE FROM ExecutionLogs
WHERE CreatedAt < DATEADD(DAY, -30, SYSDATETIMEOFFSET());
```

---

## Migration Strategy

- Use EF Core Migrations.
- Applied automatically in Development; via CI/CD pipeline in Production.
- Use idempotent migrations: `dotnet ef database update --idempotent`.
- Index tuning: Monitor slow queries and add indexes based on actual query patterns.

---

## EF Core Entity Configuration Example

```csharp
public class ExecutionLogEntityConfiguration : IEntityTypeConfiguration<ExecutionLog>
{
    public void Configure(EntityTypeBuilder<ExecutionLog> builder)
    {
        builder.ToTable("ExecutionLogs");
        builder.HasKey(e => e.Id);
        builder.Property(e => e.SkillName).HasMaxLength(200).IsRequired();
        builder.Property(e => e.FunctionName).HasMaxLength(200).IsRequired();
        builder.Property(e => e.CorrelationId).HasMaxLength(100).IsRequired();
        builder.Property(e => e.Status).HasMaxLength(50).IsRequired();
        builder.Property(e => e.HttpMethod).HasMaxLength(10);
        builder.Property(e => e.ExternalUrl).HasMaxLength(2000);
        builder.Property(e => e.Cost).HasPrecision(18, 6);

        builder.HasIndex(e => new { e.TenantId, e.ExecutedAt }).IsDescending(false, true);
        builder.HasIndex(e => e.CorrelationId);
    }
}
```

# SmartSphere.GenAgent.TenantService — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `TenantServiceDb`

### Table: `Tenants`

```sql
CREATE TABLE Tenants (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    Name            NVARCHAR(200)    NOT NULL,
    Slug            NVARCHAR(100)    NOT NULL UNIQUE,
    Description     NVARCHAR(1000)   NULL,
    Tier            NVARCHAR(50)     NOT NULL DEFAULT 'Standard', -- Free, Standard, Premium, Enterprise
    IsActive        BIT              NOT NULL DEFAULT 1,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CreatedBy       NVARCHAR(200)    NOT NULL,
    UpdatedAt       DATETIMEOFFSET   NULL,
    UpdatedBy       NVARCHAR(200)    NULL,
    DeactivatedAt   DATETIMEOFFSET   NULL,
    ConcurrencyToken ROWVERSION      NOT NULL
);

CREATE INDEX IX_Tenants_Slug ON Tenants (Slug);
CREATE INDEX IX_Tenants_IsActive ON Tenants (IsActive) INCLUDE (Id, Name, Tier);
```

### Table: `TenantSettings`

```sql
CREATE TABLE TenantSettings (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(Id),
    SettingKey      NVARCHAR(200)    NOT NULL,
    SettingValue    NVARCHAR(MAX)    NOT NULL,
    ValueType       NVARCHAR(50)     NOT NULL, -- String, Int, Bool, Json
    Description     NVARCHAR(500)    NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    UpdatedAt       DATETIMEOFFSET   NULL,
    CONSTRAINT UQ_TenantSettings_Key UNIQUE (TenantId, SettingKey)
);

CREATE INDEX IX_TenantSettings_TenantId ON TenantSettings (TenantId);
```

### Table: `TenantQuotas`

```sql
CREATE TABLE TenantQuotas (
    Id                    UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId              UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(Id),
    MonthlyBudgetLimit    DECIMAL(18,4)    NOT NULL DEFAULT 0, -- USD
    DailyBudgetLimit      DECIMAL(18,4)    NULL,
    CurrentMonthUsage     DECIMAL(18,4)    NOT NULL DEFAULT 0,
    CurrentDayUsage       DECIMAL(18,4)    NOT NULL DEFAULT 0,
    AlertThresholdPercent INT              NOT NULL DEFAULT 80, -- Send alert at this %
    HardLimitEnabled      BIT              NOT NULL DEFAULT 1,  -- Block requests when exceeded
    BillingPeriodStart    DATETIMEOFFSET   NOT NULL,
    RequestsPerMinute     INT              NOT NULL DEFAULT 60,
    RequestsPerHour       INT              NOT NULL DEFAULT 1000,
    ConcurrentRequests    INT              NOT NULL DEFAULT 10,
    MaxTokensPerRequest   INT              NOT NULL DEFAULT 4096,
    CreatedAt             DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    UpdatedAt             DATETIMEOFFSET   NULL,
    CONSTRAINT UQ_TenantQuotas_TenantId UNIQUE (TenantId)
);
```

### Table: `TenantBillingContacts`

```sql
CREATE TABLE TenantBillingContacts (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(Id),
    Email           NVARCHAR(320)    NOT NULL,
    FullName        NVARCHAR(200)    NOT NULL,
    IsPrimary       BIT              NOT NULL DEFAULT 0,
    NotifyOnQuota   BIT              NOT NULL DEFAULT 1,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_BillingContacts_TenantId ON TenantBillingContacts (TenantId);
```

### Table: `UsageRecords`

```sql
CREATE TABLE UsageRecords (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL REFERENCES Tenants(Id),
    AgentId         UNIQUEIDENTIFIER NULL,
    SkillId         UNIQUEIDENTIFIER NULL,
    CorrelationId   NVARCHAR(100)    NOT NULL,
    Cost            DECIMAL(18,6)    NOT NULL,
    InputTokens     INT              NOT NULL DEFAULT 0,
    OutputTokens    INT              NOT NULL DEFAULT 0,
    ModelName       NVARCHAR(100)    NULL,
    RecordedAt      DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_UsageRecords_TenantId_RecordedAt ON UsageRecords (TenantId, RecordedAt);
CREATE INDEX IX_UsageRecords_CorrelationId ON UsageRecords (CorrelationId);
```

### Table: `OutboxMessages`

```sql
CREATE TABLE OutboxMessages (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    EventType       NVARCHAR(200)    NOT NULL,
    Payload         NVARCHAR(MAX)    NOT NULL, -- JSON
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    ProcessedAt     DATETIMEOFFSET   NULL,
    RetryCount      INT              NOT NULL DEFAULT 0,
    Error           NVARCHAR(MAX)    NULL
);

CREATE INDEX IX_OutboxMessages_Unprocessed ON OutboxMessages (CreatedAt) WHERE ProcessedAt IS NULL;
```

---

## Entity Relationship Summary

```
Tenants (1) ──► (N) TenantSettings
Tenants (1) ──► (1) TenantQuotas
Tenants (1) ──► (N) TenantBillingContacts
Tenants (1) ──► (N) UsageRecords
```

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations are applied automatically in Development; via CI/CD pipeline in Staging/Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- Include seed data for default settings in the initial migration.
- Never use `EnsureCreated()` in production — always use migrations.
- For schema changes that may cause data loss, create a separate data migration step.

---

## EF Core Entity Configuration Example

```csharp
public class TenantEntityConfiguration : IEntityTypeConfiguration<Tenant>
{
    public void Configure(EntityTypeBuilder<Tenant> builder)
    {
        builder.ToTable("Tenants");
        builder.HasKey(t => t.Id);
        builder.Property(t => t.Name).HasMaxLength(200).IsRequired();
        builder.Property(t => t.Slug).HasMaxLength(100).IsRequired();
        builder.HasIndex(t => t.Slug).IsUnique();
        builder.Property(t => t.Tier).HasMaxLength(50).HasDefaultValue("Standard");
        builder.Property(t => t.ConcurrencyToken).IsRowVersion();

        builder.HasMany(t => t.Settings).WithOne().HasForeignKey(s => s.TenantId);
        builder.HasOne(t => t.Quota).WithOne().HasForeignKey<TenantQuota>(q => q.TenantId);
        builder.HasMany(t => t.BillingContacts).WithOne().HasForeignKey(b => b.TenantId);
    }
}
```

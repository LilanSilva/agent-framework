# SmartSphere.GenAgent.SkillRegistryService — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `SkillRegistryServiceDb`

### Table: `Skills`

```sql
CREATE TABLE Skills (
    Id                    UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId              UNIQUEIDENTIFIER NULL,           -- NULL = global (platform-wide) skill
    Name                  NVARCHAR(200)    NOT NULL,
    Description           NVARCHAR(2000)   NULL,
    SkillType             NVARCHAR(50)     NOT NULL,       -- API, Function, Composite
    ApiSchemaJson         NVARCHAR(MAX)    NULL,           -- OpenAPI spec or custom schema JSON
    ConnectionSecretName  NVARCHAR(200)    NULL,           -- Azure Key Vault secret name (NOT the secret itself)
    IsActive              BIT              NOT NULL DEFAULT 1,
    Version               INT              NOT NULL DEFAULT 1,
    CreatedAt             DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CreatedBy             NVARCHAR(200)    NOT NULL,
    UpdatedAt             DATETIMEOFFSET   NULL,
    UpdatedBy             NVARCHAR(200)    NULL,
    ConcurrencyToken      ROWVERSION       NOT NULL
);

CREATE INDEX IX_Skills_TenantId ON Skills (TenantId) INCLUDE (Name, SkillType, IsActive);
CREATE UNIQUE INDEX IX_Skills_TenantId_Name ON Skills (TenantId, Name) WHERE IsActive = 1;
CREATE INDEX IX_Skills_IsActive ON Skills (IsActive) INCLUDE (Id, TenantId, Name, SkillType);
CREATE INDEX IX_Skills_SkillType ON Skills (SkillType) INCLUDE (Id, TenantId, IsActive);
CREATE INDEX IX_Skills_Global ON Skills (TenantId) WHERE TenantId IS NULL;
```

### Table: `SkillVersions`

```sql
CREATE TABLE SkillVersions (
    Id                    UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    SkillId               UNIQUEIDENTIFIER NOT NULL REFERENCES Skills(Id),
    VersionNumber         INT              NOT NULL,
    ApiSchemaJson         NVARCHAR(MAX)    NULL,
    ConnectionSecretName  NVARCHAR(200)    NULL,
    Configuration         NVARCHAR(MAX)    NULL,           -- JSON blob for extended config
    PublishedAt           DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    PublishedBy           NVARCHAR(200)    NOT NULL,
    CONSTRAINT UQ_SkillVersions_Skill_Version UNIQUE (SkillId, VersionNumber)
);

CREATE INDEX IX_SkillVersions_SkillId ON SkillVersions (SkillId) INCLUDE (VersionNumber, PublishedAt);
CREATE INDEX IX_SkillVersions_SkillId_Latest ON SkillVersions (SkillId, VersionNumber DESC);
```

### Table: `SkillParameters`

```sql
CREATE TABLE SkillParameters (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    SkillId         UNIQUEIDENTIFIER NOT NULL REFERENCES Skills(Id),
    Name            NVARCHAR(200)    NOT NULL,
    Type            NVARCHAR(50)     NOT NULL,             -- String, Int, Bool, Float, DateTime, Json
    IsRequired      BIT              NOT NULL DEFAULT 0,
    Description     NVARCHAR(500)    NULL,
    DefaultValue    NVARCHAR(1000)   NULL,
    SortOrder       INT              NOT NULL DEFAULT 0,
    CONSTRAINT UQ_SkillParameters_Skill_Name UNIQUE (SkillId, Name)
);

CREATE INDEX IX_SkillParameters_SkillId ON SkillParameters (SkillId) INCLUDE (Name, Type, IsRequired);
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
Skills (1) ──► (N) SkillVersions       (version history)
Skills (1) ──► (N) SkillParameters     (typed parameter definitions)
Skills optionally belong to a Tenant   (TenantId FK enforced at application level — NULL = global)
```

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations are applied automatically in Development; via CI/CD pipeline in Staging/Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- Include seed data for common skill types and parameter types in the initial migration.
- Never use `EnsureCreated()` in production — always use migrations.
- For schema changes that may cause data loss, create a separate data migration step.
- The `TenantId` column references a tenant in the TenantService database. This is **not** a foreign key constraint across databases — tenant existence is validated at the application layer.
- The `TenantId` column is nullable: `NULL` represents a **global skill** available to all tenants.
- The unique index on `(TenantId, Name)` applies only to active skills (`WHERE IsActive = 1`) and correctly handles NULL `TenantId` for global skill uniqueness.

---

## EF Core Entity Configuration

### Skill Configuration

```csharp
public class SkillEntityConfiguration : IEntityTypeConfiguration<Skill>
{
    public void Configure(EntityTypeBuilder<Skill> builder)
    {
        builder.ToTable("Skills");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.Name).HasMaxLength(200).IsRequired();
        builder.Property(s => s.Description).HasMaxLength(2000);
        builder.Property(s => s.SkillType).HasMaxLength(50).IsRequired();
        builder.Property(s => s.ConnectionSecretName).HasMaxLength(200);
        builder.Property(s => s.CreatedBy).HasMaxLength(200).IsRequired();
        builder.Property(s => s.UpdatedBy).HasMaxLength(200);
        builder.Property(s => s.ConcurrencyToken).IsRowVersion();

        builder.HasIndex(s => new { s.TenantId, s.Name })
            .IsUnique()
            .HasFilter("[IsActive] = 1");

        builder.HasMany(s => s.Versions)
            .WithOne()
            .HasForeignKey(v => v.SkillId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasMany(s => s.Parameters)
            .WithOne()
            .HasForeignKey(p => p.SkillId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### SkillVersion Configuration

```csharp
public class SkillVersionEntityConfiguration : IEntityTypeConfiguration<SkillVersion>
{
    public void Configure(EntityTypeBuilder<SkillVersion> builder)
    {
        builder.ToTable("SkillVersions");
        builder.HasKey(v => v.Id);
        builder.Property(v => v.ConnectionSecretName).HasMaxLength(200);
        builder.Property(v => v.PublishedBy).HasMaxLength(200).IsRequired();

        builder.HasIndex(v => new { v.SkillId, v.VersionNumber }).IsUnique();
    }
}
```

### SkillParameter Configuration

```csharp
public class SkillParameterEntityConfiguration : IEntityTypeConfiguration<SkillParameter>
{
    public void Configure(EntityTypeBuilder<SkillParameter> builder)
    {
        builder.ToTable("SkillParameters");
        builder.HasKey(p => p.Id);
        builder.Property(p => p.Name).HasMaxLength(200).IsRequired();
        builder.Property(p => p.Type).HasMaxLength(50).IsRequired();
        builder.Property(p => p.Description).HasMaxLength(500);
        builder.Property(p => p.DefaultValue).HasMaxLength(1000);

        builder.HasIndex(p => new { p.SkillId, p.Name }).IsUnique();
    }
}
```

# SmartSphere.GenAgent.AgentCatalogService — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `AgentCatalogServiceDb`

### Table: `Agents`

```sql
CREATE TABLE Agents (
    Id                UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId          UNIQUEIDENTIFIER NOT NULL,
    Name              NVARCHAR(200)    NOT NULL,
    Description       NVARCHAR(2000)   NULL,
    SystemPrompt      NVARCHAR(MAX)    NOT NULL,
    ModelName         NVARCHAR(100)    NOT NULL DEFAULT 'gpt-4o',
    Temperature       DECIMAL(3,2)     NOT NULL DEFAULT 0.70,
    MaxTokens         INT              NOT NULL DEFAULT 4096,
    IsPublished       BIT              NOT NULL DEFAULT 0,
    Version           INT              NOT NULL DEFAULT 1,
    Status            NVARCHAR(50)     NOT NULL DEFAULT 'Draft', -- Draft, Published, Archived
    CreatedAt         DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CreatedBy         NVARCHAR(200)    NOT NULL,
    UpdatedAt         DATETIMEOFFSET   NULL,
    UpdatedBy         NVARCHAR(200)    NULL,
    ConcurrencyToken  ROWVERSION       NOT NULL
);

CREATE INDEX IX_Agents_TenantId ON Agents (TenantId) INCLUDE (Name, Status, IsPublished);
CREATE UNIQUE INDEX IX_Agents_TenantId_Name ON Agents (TenantId, Name) WHERE Status <> 'Archived';
CREATE INDEX IX_Agents_TenantId_IsPublished ON Agents (TenantId, IsPublished) INCLUDE (Id, Name, ModelName);
CREATE INDEX IX_Agents_Status ON Agents (Status) INCLUDE (Id, TenantId);
```

### Table: `AgentVersions`

```sql
CREATE TABLE AgentVersions (
    Id                UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    AgentId           UNIQUEIDENTIFIER NOT NULL REFERENCES Agents(Id),
    VersionNumber     INT              NOT NULL,
    SystemPrompt      NVARCHAR(MAX)    NOT NULL,
    ModelName         NVARCHAR(100)    NOT NULL,
    Temperature       DECIMAL(3,2)     NOT NULL,
    MaxTokens         INT              NOT NULL,
    Configuration     NVARCHAR(MAX)    NULL, -- JSON blob for extended config
    PublishedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    PublishedBy       NVARCHAR(200)    NOT NULL,
    CONSTRAINT UQ_AgentVersions_Agent_Version UNIQUE (AgentId, VersionNumber)
);

CREATE INDEX IX_AgentVersions_AgentId ON AgentVersions (AgentId) INCLUDE (VersionNumber, PublishedAt);
CREATE INDEX IX_AgentVersions_AgentId_Latest ON AgentVersions (AgentId, VersionNumber DESC);
```

### Table: `AgentSkills`

```sql
CREATE TABLE AgentSkills (
    AgentId           UNIQUEIDENTIFIER NOT NULL REFERENCES Agents(Id),
    SkillId           UNIQUEIDENTIFIER NOT NULL,
    Priority          INT              NOT NULL DEFAULT 0, -- Lower number = higher priority
    AddedAt           DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    AddedBy           NVARCHAR(200)    NULL,
    CONSTRAINT PK_AgentSkills PRIMARY KEY (AgentId, SkillId)
);

CREATE INDEX IX_AgentSkills_AgentId ON AgentSkills (AgentId) INCLUDE (SkillId, Priority);
CREATE INDEX IX_AgentSkills_SkillId ON AgentSkills (SkillId) INCLUDE (AgentId);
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
Agents (1) ──► (N) AgentVersions        (version history)
Agents (N) ◄──► (N) Skills              (via AgentSkills junction table)
Agents belong to a Tenant               (TenantId FK enforced at application level — Tenant lives in TenantServiceDb)
```

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations are applied automatically in Development; via CI/CD pipeline in Staging/Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- Include seed data for default model configurations in the initial migration.
- Never use `EnsureCreated()` in production — always use migrations.
- For schema changes that may cause data loss, create a separate data migration step.
- The `TenantId` column references a tenant in the TenantService database. This is **not** a foreign key constraint across databases — tenant existence is validated at the application layer (via gRPC call to TenantService or cached tenant data).

---

## EF Core Entity Configuration

### Agent Configuration

```csharp
public class AgentEntityConfiguration : IEntityTypeConfiguration<Agent>
{
    public void Configure(EntityTypeBuilder<Agent> builder)
    {
        builder.ToTable("Agents");
        builder.HasKey(a => a.Id);
        builder.Property(a => a.Name).HasMaxLength(200).IsRequired();
        builder.Property(a => a.Description).HasMaxLength(2000);
        builder.Property(a => a.SystemPrompt).IsRequired();
        builder.Property(a => a.ModelName).HasMaxLength(100).IsRequired().HasDefaultValue("gpt-4o");
        builder.Property(a => a.Temperature).HasPrecision(3, 2).HasDefaultValue(0.70m);
        builder.Property(a => a.MaxTokens).HasDefaultValue(4096);
        builder.Property(a => a.Status).HasMaxLength(50).HasDefaultValue("Draft");
        builder.Property(a => a.ConcurrencyToken).IsRowVersion();

        builder.HasIndex(a => new { a.TenantId, a.Name })
            .IsUnique()
            .HasFilter("[Status] <> 'Archived'");

        builder.HasMany(a => a.Versions)
            .WithOne()
            .HasForeignKey(v => v.AgentId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasMany(a => a.AgentSkills)
            .WithOne()
            .HasForeignKey(s => s.AgentId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### AgentVersion Configuration

```csharp
public class AgentVersionEntityConfiguration : IEntityTypeConfiguration<AgentVersion>
{
    public void Configure(EntityTypeBuilder<AgentVersion> builder)
    {
        builder.ToTable("AgentVersions");
        builder.HasKey(v => v.Id);
        builder.Property(v => v.SystemPrompt).IsRequired();
        builder.Property(v => v.ModelName).HasMaxLength(100).IsRequired();
        builder.Property(v => v.Temperature).HasPrecision(3, 2);
        builder.Property(v => v.PublishedBy).HasMaxLength(200).IsRequired();

        builder.HasIndex(v => new { v.AgentId, v.VersionNumber }).IsUnique();
    }
}
```

### AgentSkill Configuration

```csharp
public class AgentSkillEntityConfiguration : IEntityTypeConfiguration<AgentSkill>
{
    public void Configure(EntityTypeBuilder<AgentSkill> builder)
    {
        builder.ToTable("AgentSkills");
        builder.HasKey(s => new { s.AgentId, s.SkillId });
        builder.Property(s => s.Priority).HasDefaultValue(0);
        builder.Property(s => s.AddedBy).HasMaxLength(200);
    }
}
```

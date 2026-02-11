# SmartSphere.GenAgent.ModelGatewayService — DATABASE_SCHEMA.md

> **Phase 2 Service** — Schema designed now for future implementation.

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `ModelGatewayDb`

### Table: `ModelUsageLogs`

```sql
CREATE TABLE ModelUsageLogs (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    CorrelationId   NVARCHAR(100)    NOT NULL,
    SessionId       UNIQUEIDENTIFIER NULL,
    AgentId         UNIQUEIDENTIFIER NULL,

    -- Model Details
    ModelName       NVARCHAR(100)    NOT NULL,              -- gpt-4o, gpt-4o-mini, etc.
    DeploymentName  NVARCHAR(200)    NOT NULL,              -- Azure OpenAI deployment name
    Region          NVARCHAR(50)     NOT NULL,              -- EastUS, WestEurope, etc.
    Provider        NVARCHAR(50)     NOT NULL DEFAULT 'AzureOpenAI',

    -- Token Usage
    InputTokens     INT              NOT NULL DEFAULT 0,
    OutputTokens    INT              NOT NULL DEFAULT 0,
    TotalTokens     INT              NOT NULL DEFAULT 0,

    -- Cost
    InputCost       DECIMAL(18,8)    NOT NULL DEFAULT 0,    -- Higher precision for small costs
    OutputCost      DECIMAL(18,8)    NOT NULL DEFAULT 0,
    TotalCost       DECIMAL(18,8)    NOT NULL DEFAULT 0,

    -- Performance
    DurationMs      BIGINT           NOT NULL DEFAULT 0,
    TimeToFirstTokenMs BIGINT        NULL,                  -- For streaming requests

    -- Request Metadata
    IsStreaming      BIT              NOT NULL DEFAULT 0,
    IsCacheHit       BIT              NOT NULL DEFAULT 0,
    IsFallback       BIT              NOT NULL DEFAULT 0,
    FallbackFromModel NVARCHAR(100)  NULL,                  -- If this was a fallback, which model failed
    FinishReason     NVARCHAR(50)     NULL,                  -- stop, max_tokens, content_filter, tool_calls
    ToolCallCount    INT              NOT NULL DEFAULT 0,

    -- Status
    Status          NVARCHAR(50)     NOT NULL,               -- Success, Failed, RateLimited, ContentFiltered
    ErrorMessage    NVARCHAR(MAX)    NULL,

    -- Timestamps
    InvokedAt       DATETIMEOFFSET   NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_ModelUsageLogs_TenantId_InvokedAt ON ModelUsageLogs (TenantId, InvokedAt DESC);
CREATE INDEX IX_ModelUsageLogs_ModelName_InvokedAt ON ModelUsageLogs (ModelName, InvokedAt DESC);
CREATE INDEX IX_ModelUsageLogs_CorrelationId ON ModelUsageLogs (CorrelationId);
CREATE INDEX IX_ModelUsageLogs_SessionId ON ModelUsageLogs (SessionId) WHERE SessionId IS NOT NULL;
CREATE INDEX IX_ModelUsageLogs_Status ON ModelUsageLogs (Status, InvokedAt DESC);
CREATE INDEX IX_ModelUsageLogs_TenantId_ModelName ON ModelUsageLogs (TenantId, ModelName, InvokedAt DESC);
```

### Table: `ModelConfigurations`

```sql
CREATE TABLE ModelConfigurations (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    ModelName       NVARCHAR(100)    NOT NULL,              -- gpt-4o, gpt-4o-mini
    Provider        NVARCHAR(50)     NOT NULL DEFAULT 'AzureOpenAI',
    DeploymentName  NVARCHAR(200)    NOT NULL,
    Endpoint        NVARCHAR(500)    NOT NULL,
    Region          NVARCHAR(50)     NOT NULL,
    SecretName      NVARCHAR(200)    NOT NULL,              -- Key Vault secret name for API key

    -- Pricing (per 1K tokens)
    InputPricePer1KTokens   DECIMAL(18,8) NOT NULL,
    OutputPricePer1KTokens  DECIMAL(18,8) NOT NULL,

    -- Limits
    MaxContextTokens   INT           NOT NULL DEFAULT 128000,
    MaxOutputTokens    INT           NOT NULL DEFAULT 4096,
    RpmLimit           INT           NULL,                   -- Requests per minute (deployment-level)
    TpmLimit           INT           NULL,                   -- Tokens per minute (deployment-level)

    -- Routing
    Priority           INT           NOT NULL DEFAULT 1,     -- Lower = higher priority
    IsActive           BIT           NOT NULL DEFAULT 1,
    IsDefault          BIT           NOT NULL DEFAULT 0,     -- Default model when none specified

    -- Capabilities
    SupportsStreaming    BIT          NOT NULL DEFAULT 1,
    SupportsToolCalls    BIT          NOT NULL DEFAULT 1,
    SupportsVision       BIT          NOT NULL DEFAULT 0,

    -- Timestamps
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    UpdatedAt       DATETIMEOFFSET   NULL,

    CONSTRAINT UQ_ModelConfig UNIQUE (ModelName, Provider, Region)
);

CREATE INDEX IX_ModelConfigurations_Active ON ModelConfigurations (IsActive, Priority) WHERE IsActive = 1;
```

### Table: `ModelFallbackChains`

```sql
CREATE TABLE ModelFallbackChains (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    PrimaryModelId  UNIQUEIDENTIFIER NOT NULL REFERENCES ModelConfigurations(Id),
    FallbackModelId UNIQUEIDENTIFIER NOT NULL REFERENCES ModelConfigurations(Id),
    FallbackOrder   INT              NOT NULL,              -- 1 = first fallback, 2 = second, etc.
    IsActive        BIT              NOT NULL DEFAULT 1,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),

    CONSTRAINT UQ_FallbackChain UNIQUE (PrimaryModelId, FallbackOrder)
);

CREATE INDEX IX_FallbackChains_PrimaryModel ON ModelFallbackChains (PrimaryModelId, FallbackOrder)
    WHERE IsActive = 1;
```

---

## Entity Relationship Summary

```
ModelConfigurations (1) ──► (N) ModelFallbackChains (as PrimaryModel)
ModelConfigurations (1) ──► (N) ModelFallbackChains (as FallbackModel)
ModelUsageLogs — standalone (references TenantId, AgentId logically)
```

---

## Data Retention Policy

- **ModelUsageLogs**: Retain for 90 days. Older records archived to cold storage or aggregated into summary tables.
- **ModelConfigurations**: No retention — permanent configuration data.
- **ModelFallbackChains**: No retention — permanent configuration data.

### Cleanup Job

```sql
-- Run daily
DELETE FROM ModelUsageLogs
WHERE CreatedAt < DATEADD(DAY, -90, SYSDATETIMEOFFSET());
```

### Aggregation Job (for long-term analytics)

```sql
-- Run daily: aggregate previous day's usage into summary
INSERT INTO ModelUsageDailySummary (TenantId, ModelName, Date, TotalRequests, TotalInputTokens, TotalOutputTokens, TotalCost, AvgDurationMs)
SELECT
    TenantId,
    ModelName,
    CAST(InvokedAt AS DATE),
    COUNT(*),
    SUM(InputTokens),
    SUM(OutputTokens),
    SUM(TotalCost),
    AVG(DurationMs)
FROM ModelUsageLogs
WHERE InvokedAt >= DATEADD(DAY, -1, CAST(GETUTCDATE() AS DATE))
  AND InvokedAt < CAST(GETUTCDATE() AS DATE)
  AND Status = 'Success'
GROUP BY TenantId, ModelName, CAST(InvokedAt AS DATE);
```

---

## Seed Data — Model Configurations

```sql
-- Initial model configurations
INSERT INTO ModelConfigurations (Id, ModelName, Provider, DeploymentName, Endpoint, Region, SecretName, InputPricePer1KTokens, OutputPricePer1KTokens, MaxContextTokens, MaxOutputTokens, Priority, IsActive, IsDefault)
VALUES
    (NEWID(), 'gpt-4o', 'AzureOpenAI', 'gpt-4o', 'https://smartsphere-eastus.openai.azure.com/', 'EastUS', 'openai-eastus-key', 0.005, 0.015, 128000, 4096, 1, 1, 1),
    (NEWID(), 'gpt-4o', 'AzureOpenAI', 'gpt-4o', 'https://smartsphere-westeurope.openai.azure.com/', 'WestEurope', 'openai-westeurope-key', 0.005, 0.015, 128000, 4096, 2, 1, 0),
    (NEWID(), 'gpt-4o-mini', 'AzureOpenAI', 'gpt-4o-mini', 'https://smartsphere-eastus.openai.azure.com/', 'EastUS', 'openai-eastus-key', 0.00015, 0.0006, 128000, 4096, 3, 1, 0);
```

---

## Migration Strategy

- Use EF Core Migrations.
- Applied automatically in Development; via CI/CD pipeline in Production.
- Include seed data for initial model configurations.
- Pricing updates should be handled via data migrations, not code changes.

---

## EF Core Entity Configuration Example

```csharp
public class ModelUsageLogEntityConfiguration : IEntityTypeConfiguration<ModelUsageLog>
{
    public void Configure(EntityTypeBuilder<ModelUsageLog> builder)
    {
        builder.ToTable("ModelUsageLogs");
        builder.HasKey(m => m.Id);
        builder.Property(m => m.ModelName).HasMaxLength(100).IsRequired();
        builder.Property(m => m.DeploymentName).HasMaxLength(200).IsRequired();
        builder.Property(m => m.Region).HasMaxLength(50).IsRequired();
        builder.Property(m => m.CorrelationId).HasMaxLength(100).IsRequired();
        builder.Property(m => m.TotalCost).HasPrecision(18, 8);
        builder.Property(m => m.InputCost).HasPrecision(18, 8);
        builder.Property(m => m.OutputCost).HasPrecision(18, 8);

        builder.HasIndex(m => new { m.TenantId, m.InvokedAt }).IsDescending(false, true);
        builder.HasIndex(m => m.CorrelationId);
    }
}
```

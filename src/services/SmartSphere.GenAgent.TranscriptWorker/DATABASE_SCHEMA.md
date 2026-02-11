# SmartSphere.GenAgent.TranscriptWorker — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `TranscriptDb`

### Table: `Transcripts`

```sql
CREATE TABLE Transcripts (
    Id                UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    SessionId         UNIQUEIDENTIFIER NOT NULL UNIQUE,     -- Matches AgentRuntimeService session
    TenantId          UNIQUEIDENTIFIER NOT NULL,
    AgentId           UNIQUEIDENTIFIER NOT NULL,
    AgentName         NVARCHAR(200)    NOT NULL,
    Channel           NVARCHAR(50)     NOT NULL,            -- WebChat, Phone, WhatsApp, SMS
    ExternalUserId    NVARCHAR(200)    NULL,                -- Channel-specific user ID
    Status            NVARCHAR(50)     NOT NULL DEFAULT 'Active', -- Active, Completed, Abandoned
    MessageCount      INT              NOT NULL DEFAULT 0,
    TotalCost         DECIMAL(18,6)    NOT NULL DEFAULT 0,
    TotalInputTokens  INT              NOT NULL DEFAULT 0,
    TotalOutputTokens INT              NOT NULL DEFAULT 0,
    TotalDurationMs   BIGINT           NOT NULL DEFAULT 0,
    EndReason         NVARCHAR(100)    NULL,                -- UserEnded, AgentEnded, Timeout, Error
    CorrelationId     NVARCHAR(100)    NOT NULL,
    StartedAt         DATETIMEOFFSET   NOT NULL,
    LastActivityAt    DATETIMEOFFSET   NOT NULL,
    CompletedAt       DATETIMEOFFSET   NULL,
    CreatedAt         DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_Transcripts_TenantId_StartedAt ON Transcripts (TenantId, StartedAt DESC);
CREATE INDEX IX_Transcripts_SessionId ON Transcripts (SessionId);
CREATE INDEX IX_Transcripts_Status ON Transcripts (Status) WHERE Status = 'Active';
CREATE INDEX IX_Transcripts_TenantId_AgentId ON Transcripts (TenantId, AgentId);
```

### Table: `TranscriptMessages`

```sql
CREATE TABLE TranscriptMessages (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TranscriptId    UNIQUEIDENTIFIER NOT NULL REFERENCES Transcripts(Id),
    SessionId       UNIQUEIDENTIFIER NOT NULL,
    MessageIndex    INT              NOT NULL,              -- 0-based ordering
    Role            NVARCHAR(20)     NOT NULL,              -- user, assistant, system, tool
    Content         NVARCHAR(MAX)    NOT NULL,
    AgentId         UNIQUEIDENTIFIER NULL,                  -- Which agent generated this (for multi-agent)
    AgentName       NVARCHAR(200)    NULL,
    InputTokens     INT              NOT NULL DEFAULT 0,
    OutputTokens    INT              NOT NULL DEFAULT 0,
    ModelName       NVARCHAR(100)    NULL,
    Cost            DECIMAL(18,6)    NOT NULL DEFAULT 0,
    DurationMs      BIGINT           NOT NULL DEFAULT 0,
    Timestamp       DATETIMEOFFSET   NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_TranscriptMessages_TranscriptId ON TranscriptMessages (TranscriptId, MessageIndex);
CREATE INDEX IX_TranscriptMessages_SessionId ON TranscriptMessages (SessionId, MessageIndex);
```

### Table: `TranscriptToolCalls`

```sql
CREATE TABLE TranscriptToolCalls (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TranscriptId    UNIQUEIDENTIFIER NOT NULL REFERENCES Transcripts(Id),
    SessionId       UNIQUEIDENTIFIER NOT NULL,
    MessageId       UNIQUEIDENTIFIER NULL REFERENCES TranscriptMessages(Id), -- Linked to assistant message
    SkillId         UNIQUEIDENTIFIER NOT NULL,
    SkillName       NVARCHAR(200)    NOT NULL,
    FunctionName    NVARCHAR(200)    NOT NULL,
    InputJson       NVARCHAR(MAX)    NULL,                 -- Sanitized input (no secrets)
    OutputJson      NVARCHAR(MAX)    NULL,
    Success         BIT              NOT NULL,
    ErrorMessage    NVARCHAR(MAX)    NULL,
    DurationMs      BIGINT           NOT NULL DEFAULT 0,
    Cost            DECIMAL(18,6)    NOT NULL DEFAULT 0,
    ExecutedAt      DATETIMEOFFSET   NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_TranscriptToolCalls_TranscriptId ON TranscriptToolCalls (TranscriptId);
CREATE INDEX IX_TranscriptToolCalls_SkillId ON TranscriptToolCalls (SkillId);
```

### Table: `ConversationSummaries`

```sql
CREATE TABLE ConversationSummaries (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TranscriptId    UNIQUEIDENTIFIER NOT NULL UNIQUE REFERENCES Transcripts(Id),
    SessionId       UNIQUEIDENTIFIER NOT NULL,
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    Summary         NVARCHAR(2000)   NOT NULL,              -- 2-3 sentence summary
    Intent          NVARCHAR(200)    NOT NULL,              -- booking, cancellation, inquiry, complaint, etc.
    Sentiment       NVARCHAR(50)     NOT NULL,              -- positive, neutral, negative
    Resolved        BIT              NOT NULL DEFAULT 0,    -- Whether user's issue was resolved
    ModelName       NVARCHAR(100)    NOT NULL,
    InputTokens     INT              NOT NULL DEFAULT 0,
    OutputTokens    INT              NOT NULL DEFAULT 0,
    Cost            DECIMAL(18,6)    NOT NULL DEFAULT 0,
    GeneratedAt     DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_ConversationSummaries_TenantId ON ConversationSummaries (TenantId, GeneratedAt DESC);
CREATE INDEX IX_ConversationSummaries_Intent ON ConversationSummaries (TenantId, Intent);
```

### Table: `AgentHandoffs`

```sql
CREATE TABLE AgentHandoffs (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TranscriptId    UNIQUEIDENTIFIER NOT NULL REFERENCES Transcripts(Id),
    SessionId       UNIQUEIDENTIFIER NOT NULL,
    FromAgentId     UNIQUEIDENTIFIER NOT NULL,
    FromAgentName   NVARCHAR(200)    NOT NULL,
    ToAgentId       UNIQUEIDENTIFIER NOT NULL,
    ToAgentName     NVARCHAR(200)    NOT NULL,
    Reason          NVARCHAR(500)    NOT NULL,
    HandoffAt       DATETIMEOFFSET   NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

CREATE INDEX IX_AgentHandoffs_TranscriptId ON AgentHandoffs (TranscriptId);
```

### Table: `AnalyticsAggregates`

```sql
CREATE TABLE AnalyticsAggregates (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    AgentId         UNIQUEIDENTIFIER NULL,
    PeriodType      NVARCHAR(20)     NOT NULL,              -- Hourly, Daily
    PeriodStart     DATETIMEOFFSET   NOT NULL,
    ConversationCount INT            NOT NULL DEFAULT 0,
    MessageCount    INT              NOT NULL DEFAULT 0,
    TotalCost       DECIMAL(18,6)    NOT NULL DEFAULT 0,
    TotalInputTokens INT            NOT NULL DEFAULT 0,
    TotalOutputTokens INT           NOT NULL DEFAULT 0,
    AvgDurationMs   BIGINT           NOT NULL DEFAULT 0,
    ToolCallCount   INT              NOT NULL DEFAULT 0,
    ResolvedCount   INT              NOT NULL DEFAULT 0,
    AbandonedCount  INT              NOT NULL DEFAULT 0,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CONSTRAINT UQ_AnalyticsAggregates UNIQUE (TenantId, AgentId, PeriodType, PeriodStart)
);

CREATE INDEX IX_AnalyticsAggregates_Tenant_Period ON AnalyticsAggregates (TenantId, PeriodType, PeriodStart DESC);
```

### Table: `ProcessedEvents`

```sql
CREATE TABLE ProcessedEvents (
    EventId         UNIQUEIDENTIFIER NOT NULL PRIMARY KEY,
    EventType       NVARCHAR(200)    NOT NULL,
    ProcessedAt     DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

-- Cleanup: Delete records older than 7 days (scheduled job)
CREATE INDEX IX_ProcessedEvents_ProcessedAt ON ProcessedEvents (ProcessedAt);
```

---

## Entity Relationship Summary

```
Transcripts (1) ──► (N) TranscriptMessages
Transcripts (1) ──► (N) TranscriptToolCalls
Transcripts (1) ──► (1) ConversationSummaries
Transcripts (1) ──► (N) AgentHandoffs
```

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations applied automatically in Development; via CI/CD pipeline in Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- Partitioning strategy: Consider table partitioning on `TenantId` and `CreatedAt` for large-scale deployments.
- Archive strategy: Move transcripts older than 90 days to cold storage (Azure Table Storage or Blob).

---

## EF Core Entity Configuration Example

```csharp
public class TranscriptEntityConfiguration : IEntityTypeConfiguration<Transcript>
{
    public void Configure(EntityTypeBuilder<Transcript> builder)
    {
        builder.ToTable("Transcripts");
        builder.HasKey(t => t.Id);
        builder.HasIndex(t => t.SessionId).IsUnique();
        builder.Property(t => t.Channel).HasMaxLength(50).IsRequired();
        builder.Property(t => t.Status).HasMaxLength(50).HasDefaultValue("Active");

        builder.HasMany(t => t.Messages)
            .WithOne()
            .HasForeignKey(m => m.TranscriptId);

        builder.HasMany(t => t.ToolCalls)
            .WithOne()
            .HasForeignKey(tc => tc.TranscriptId);

        builder.HasOne(t => t.Summary)
            .WithOne()
            .HasForeignKey<ConversationSummary>(s => s.TranscriptId);

        builder.HasMany(t => t.Handoffs)
            .WithOne()
            .HasForeignKey(h => h.TranscriptId);
    }
}
```

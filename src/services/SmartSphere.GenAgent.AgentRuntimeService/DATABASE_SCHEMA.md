# SmartSphere.GenAgent.AgentRuntimeService — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `AgentRuntimeDb`

### Table: `Sessions`

```sql
CREATE TABLE Sessions (
    Id                UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId          UNIQUEIDENTIFIER NOT NULL,
    AgentId           UNIQUEIDENTIFIER NOT NULL,
    ChannelType       NVARCHAR(50)     NOT NULL,  -- "twilio-voice", "twilio-sms", "whatsapp", "webchat"
    SenderIdentifier  NVARCHAR(200)    NOT NULL,  -- phone number, user ID (hashed for PII)
    Status            NVARCHAR(50)     NOT NULL DEFAULT 'Active', -- Active, Completed, Abandoned, HandedOff
    CorrelationId     NVARCHAR(100)    NOT NULL,
    ParentSessionId   UNIQUEIDENTIFIER NULL,      -- set when session was created via agent handoff
    HandoffFromAgentId UNIQUEIDENTIFIER NULL,     -- agent that initiated the handoff
    MessageCount      INT              NOT NULL DEFAULT 0,
    TotalInputTokens  INT              NOT NULL DEFAULT 0,
    TotalOutputTokens INT              NOT NULL DEFAULT 0,
    TotalToolCalls    INT              NOT NULL DEFAULT 0,
    TotalCost         DECIMAL(18,6)    NOT NULL DEFAULT 0,
    StartedAt         DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    LastActivityAt    DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    EndedAt           DATETIMEOFFSET   NULL,
    EndReason         NVARCHAR(100)    NULL,      -- "UserDisconnect", "AgentDecision", "Timeout", "Handoff"
    ConcurrencyToken  ROWVERSION       NOT NULL
);

CREATE INDEX IX_Sessions_TenantId_Status ON Sessions (TenantId, Status) INCLUDE (AgentId, StartedAt);
CREATE INDEX IX_Sessions_SenderIdentifier ON Sessions (SenderIdentifier, Status) INCLUDE (Id, TenantId);
CREATE INDEX IX_Sessions_LastActivityAt ON Sessions (LastActivityAt) WHERE Status = 'Active';
CREATE INDEX IX_Sessions_TenantId_StartedAt ON Sessions (TenantId, StartedAt DESC) INCLUDE (AgentId, TotalCost);
```

### Table: `SessionMessages`

```sql
CREATE TABLE SessionMessages (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    SessionId       UNIQUEIDENTIFIER NOT NULL REFERENCES Sessions(Id),
    Role            NVARCHAR(50)     NOT NULL,  -- "user", "assistant", "system", "tool"
    Content         NVARCHAR(MAX)    NOT NULL,
    AgentId         UNIQUEIDENTIFIER NULL,      -- which agent generated this message
    ToolCallId      NVARCHAR(200)    NULL,      -- for tool role messages
    ToolName        NVARCHAR(200)    NULL,      -- for tool role messages
    InputTokens     INT              NOT NULL DEFAULT 0,
    OutputTokens    INT              NOT NULL DEFAULT 0,
    Cost            DECIMAL(18,6)    NOT NULL DEFAULT 0,
    ModelName       NVARCHAR(100)    NULL,
    CorrelationId   NVARCHAR(100)    NOT NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    SequenceNumber  INT              NOT NULL   -- ordering within session
);

CREATE INDEX IX_SessionMessages_SessionId_Seq ON SessionMessages (SessionId, SequenceNumber);
CREATE INDEX IX_SessionMessages_SessionId_CreatedAt ON SessionMessages (SessionId, CreatedAt);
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
Sessions (1) ──► (N) SessionMessages
Sessions (1) ──► (0..1) Sessions (ParentSessionId — handoff chain)
```

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations are applied automatically in Development; via CI/CD pipeline in Staging/Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- For high-volume `SessionMessages` table, consider partitioning by `CreatedAt` month in production.
- Never use `EnsureCreated()` in production — always use migrations.
- Archive completed sessions older than 90 days to a separate archive table or cold storage.

---

## Data Retention Policy

| Data | Retention | Action |
|---|---|---|
| Active sessions | Until completed/abandoned + 90 days | Archived after 90 days |
| Session messages | Same as parent session | Archived with session |
| Outbox messages (processed) | 7 days | Purged by scheduled job |
| Outbox messages (failed, max retries) | 30 days | Manual review, then purge |

---

## EF Core Entity Configuration

### Session Entity

```csharp
public class SessionEntityConfiguration : IEntityTypeConfiguration<Session>
{
    public void Configure(EntityTypeBuilder<Session> builder)
    {
        builder.ToTable("Sessions");
        builder.HasKey(s => s.Id);
        builder.Property(s => s.TenantId).IsRequired();
        builder.Property(s => s.AgentId).IsRequired();
        builder.Property(s => s.ChannelType).HasMaxLength(50).IsRequired();
        builder.Property(s => s.SenderIdentifier).HasMaxLength(200).IsRequired();
        builder.Property(s => s.Status).HasMaxLength(50).HasDefaultValue("Active");
        builder.Property(s => s.CorrelationId).HasMaxLength(100).IsRequired();
        builder.Property(s => s.TotalCost).HasPrecision(18, 6);
        builder.Property(s => s.ConcurrencyToken).IsRowVersion();

        builder.HasMany(s => s.Messages)
            .WithOne()
            .HasForeignKey(m => m.SessionId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasOne<Session>()
            .WithMany()
            .HasForeignKey(s => s.ParentSessionId)
            .OnDelete(DeleteBehavior.NoAction);
    }
}
```

### SessionMessage Entity

```csharp
public class SessionMessageEntityConfiguration : IEntityTypeConfiguration<SessionMessage>
{
    public void Configure(EntityTypeBuilder<SessionMessage> builder)
    {
        builder.ToTable("SessionMessages");
        builder.HasKey(m => m.Id);
        builder.Property(m => m.Role).HasMaxLength(50).IsRequired();
        builder.Property(m => m.Content).IsRequired();
        builder.Property(m => m.ToolCallId).HasMaxLength(200);
        builder.Property(m => m.ToolName).HasMaxLength(200);
        builder.Property(m => m.ModelName).HasMaxLength(100);
        builder.Property(m => m.Cost).HasPrecision(18, 6);
        builder.Property(m => m.CorrelationId).HasMaxLength(100).IsRequired();
    }
}
```

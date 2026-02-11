# SmartSphere.GenAgent.KnowledgeService — DATABASE_SCHEMA.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 6. Database Schema.

---

## Database: `KnowledgeServiceDb`

### Table: `Documents`

```sql
CREATE TABLE Documents (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    Title           NVARCHAR(500)    NOT NULL,
    Description     NVARCHAR(2000)   NULL,
    FileName        NVARCHAR(500)    NOT NULL,
    BlobPath        NVARCHAR(1000)   NOT NULL,
    ContentType     NVARCHAR(100)    NOT NULL, -- application/pdf, application/vnd.openxmlformats-officedocument.wordprocessingml.document, text/plain, text/markdown
    FileSizeBytes   BIGINT           NOT NULL,
    ChunkCount      INT              NOT NULL DEFAULT 0,
    TotalTokens     INT              NOT NULL DEFAULT 0,
    IndexStatus     NVARCHAR(50)     NOT NULL DEFAULT 'Pending', -- Pending, Indexing, Indexed, Failed, Deleted
    IndexError      NVARCHAR(MAX)    NULL,
    IndexedAt       DATETIMEOFFSET   NULL,
    IsDeleted       BIT              NOT NULL DEFAULT 0,
    DeletedAt       DATETIMEOFFSET   NULL,
    DeletedBy       NVARCHAR(200)    NULL,
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CreatedBy       NVARCHAR(200)    NOT NULL,
    UpdatedAt       DATETIMEOFFSET   NULL,
    UpdatedBy       NVARCHAR(200)    NULL,
    ConcurrencyToken ROWVERSION      NOT NULL
);

CREATE INDEX IX_Documents_TenantId ON Documents (TenantId) INCLUDE (Title, IndexStatus, IsDeleted);
CREATE INDEX IX_Documents_TenantId_IndexStatus ON Documents (TenantId, IndexStatus) WHERE IsDeleted = 0;
CREATE INDEX IX_Documents_IndexStatus ON Documents (IndexStatus) WHERE IndexStatus IN ('Pending', 'Indexing');
CREATE UNIQUE INDEX IX_Documents_TenantId_Title ON Documents (TenantId, Title) WHERE IsDeleted = 0;
```

### Table: `DocumentChunks`

```sql
CREATE TABLE DocumentChunks (
    Id              UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    DocumentId      UNIQUEIDENTIFIER NOT NULL REFERENCES Documents(Id),
    TenantId        UNIQUEIDENTIFIER NOT NULL,
    ChunkIndex      INT              NOT NULL,
    Content         NVARCHAR(MAX)    NOT NULL,
    TokenCount      INT              NOT NULL,
    EmbeddingModel  NVARCHAR(100)    NOT NULL, -- e.g., text-embedding-3-large
    CreatedAt       DATETIMEOFFSET   NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CONSTRAINT UQ_DocumentChunks_DocIndex UNIQUE (DocumentId, ChunkIndex)
);

CREATE INDEX IX_DocumentChunks_DocumentId ON DocumentChunks (DocumentId) INCLUDE (ChunkIndex, TokenCount);
CREATE INDEX IX_DocumentChunks_TenantId ON DocumentChunks (TenantId);
```

> **Note on Embedding Vectors:** Embedding vectors are NOT stored in SQL. They are indexed exclusively in Azure AI Search for efficient vector similarity queries. SQL stores the chunk text content for reference and retrieval after search results are returned.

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
Documents (1) ──► (N) DocumentChunks
```

---

## Azure AI Search Index Schema

The vector index is created per-tenant with prefix `knowledge-{tenantId}`:

```json
{
  "name": "knowledge-{tenantId}",
  "fields": [
    { "name": "id", "type": "Edm.String", "key": true, "filterable": true },
    { "name": "documentId", "type": "Edm.String", "filterable": true },
    { "name": "tenantId", "type": "Edm.String", "filterable": true },
    { "name": "chunkIndex", "type": "Edm.Int32", "sortable": true },
    { "name": "content", "type": "Edm.String", "searchable": true },
    { "name": "tokenCount", "type": "Edm.Int32" },
    { "name": "documentTitle", "type": "Edm.String", "filterable": true, "searchable": true },
    {
      "name": "contentVector",
      "type": "Collection(Edm.Single)",
      "dimensions": 3072,
      "vectorSearchProfile": "default-profile"
    }
  ],
  "vectorSearch": {
    "algorithms": [
      { "name": "hnsw-algo", "kind": "hnsw", "hnswParameters": { "m": 4, "efConstruction": 400, "efSearch": 500 } }
    ],
    "profiles": [
      { "name": "default-profile", "algorithm": "hnsw-algo" }
    ]
  }
}
```

---

## Azure Blob Storage Structure

```
knowledge-{tenantId}/                    ← Container per tenant
├── {documentId}/{originalFileName}      ← Raw uploaded file
```

- Containers are created on first upload for a tenant.
- When a tenant is deactivated, the entire container is deleted asynchronously.
- When a document is soft-deleted, the blob is deleted asynchronously after a 30-day retention period.

---

## Migration Strategy

- Use EF Core Migrations (`dotnet ef migrations add <Name>`).
- Migrations are applied automatically in Development; via CI/CD pipeline in Staging/Production.
- Always use idempotent migrations: `dotnet ef database update --idempotent`.
- Include seed data for default configuration in the initial migration.
- Never use `EnsureCreated()` in production — always use migrations.
- For schema changes that may cause data loss, create a separate data migration step.
- Azure AI Search indexes are managed programmatically by the `SearchIndexManager` — not by EF Core migrations.

---

## EF Core Entity Configuration

### DocumentEntityConfiguration

```csharp
public class DocumentEntityConfiguration : IEntityTypeConfiguration<Document>
{
    public void Configure(EntityTypeBuilder<Document> builder)
    {
        builder.ToTable("Documents");
        builder.HasKey(d => d.Id);
        builder.Property(d => d.Title).HasMaxLength(500).IsRequired();
        builder.Property(d => d.Description).HasMaxLength(2000);
        builder.Property(d => d.FileName).HasMaxLength(500).IsRequired();
        builder.Property(d => d.BlobPath).HasMaxLength(1000).IsRequired();
        builder.Property(d => d.ContentType).HasMaxLength(100).IsRequired();
        builder.Property(d => d.IndexStatus).HasMaxLength(50).HasDefaultValue("Pending");
        builder.Property(d => d.CreatedBy).HasMaxLength(200).IsRequired();
        builder.Property(d => d.UpdatedBy).HasMaxLength(200);
        builder.Property(d => d.DeletedBy).HasMaxLength(200);
        builder.Property(d => d.ConcurrencyToken).IsRowVersion();

        builder.HasIndex(d => d.TenantId);
        builder.HasIndex(d => new { d.TenantId, d.Title }).IsUnique().HasFilter("[IsDeleted] = 0");

        builder.HasMany(d => d.Chunks).WithOne().HasForeignKey(c => c.DocumentId);

        // Global query filter for soft delete
        builder.HasQueryFilter(d => !d.IsDeleted);
    }
}
```

### DocumentChunkEntityConfiguration

```csharp
public class DocumentChunkEntityConfiguration : IEntityTypeConfiguration<DocumentChunk>
{
    public void Configure(EntityTypeBuilder<DocumentChunk> builder)
    {
        builder.ToTable("DocumentChunks");
        builder.HasKey(c => c.Id);
        builder.Property(c => c.Content).IsRequired();
        builder.Property(c => c.EmbeddingModel).HasMaxLength(100).IsRequired();

        builder.HasIndex(c => c.DocumentId);
        builder.HasIndex(c => c.TenantId);
        builder.HasIndex(c => new { c.DocumentId, c.ChunkIndex }).IsUnique();
    }
}
```

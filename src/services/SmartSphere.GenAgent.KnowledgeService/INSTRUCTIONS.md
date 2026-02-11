# SmartSphere.GenAgent.KnowledgeService — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the KnowledgeService. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**KnowledgeService** is the document management and semantic search service of the SmartSphere.GenAgent Multi-Agent Platform. It owns the lifecycle of **knowledge documents** — files uploaded by tenant administrators that are chunked, embedded, and indexed for Retrieval Augmented Generation (RAG) at runtime.

### Core Responsibilities

| Capability | Description |
|---|---|
| Document CRUD | Upload, read, update, soft-delete knowledge documents per tenant |
| File Storage | Store raw document files (PDF, DOCX, TXT, MD) in Azure Blob Storage |
| Document Chunking | Split documents into token-limited chunks for embedding |
| Embedding Generation | Generate vector embeddings via Azure OpenAI embedding models |
| Vector Indexing | Index chunks + embeddings in Azure AI Search for semantic retrieval |
| Semantic Search API | gRPC endpoint consumed by `AgentRuntimeService` to find relevant context at runtime |
| Search Preview | HTTP endpoint for AdminPortal to preview search results before publishing |
| Re-indexing | Support on-demand re-indexing when embedding models or chunking strategies change |
| Event Publishing | Publishes domain events (`DocumentUploaded`, `DocumentIndexed`, `DocumentDeleted`, `IndexingFailed`) to Azure Service Bus |
| Audit Logging | Every admin mutation is audit-logged via `Platform.AuditLog` |

### Consumers

- **AdminPortal** — HTTP REST API for document upload, management, and search preview
- **AgentRuntimeService** — gRPC API for semantic search during agent execution
- **TenantService** — Subscribes to `TenantDeactivated` events to clean up tenant documents

---

## 2. Architecture & Design Patterns

### Clean Architecture Layers

```
SmartSphere.GenAgent.KnowledgeService/
├── src/
│   ├── KnowledgeService.Domain/            # Entities, Value Objects, Domain Events, Interfaces
│   ├── KnowledgeService.Application/       # CQRS Handlers, Validators, DTOs, Mapping Profiles
│   ├── KnowledgeService.Infrastructure/    # EF Core DbContext, Repositories, Blob Storage, AI Search, Embeddings
│   ├── KnowledgeService.API/              # gRPC + REST Controllers, Middleware, Program.cs
│   └── KnowledgeService.Contracts/        # Shared Protobuf definitions, Event contracts
├── tests/
│   ├── KnowledgeService.UnitTests/
│   ├── KnowledgeService.IntegrationTests/
│   └── KnowledgeService.ContractTests/
├── Dockerfile
├── deployment.yaml
└── KnowledgeService.sln
```

### Key Patterns

- **CQRS** via MediatR — Commands mutate state; Queries are read-only.
- **Domain Events** — Raised in the domain layer, dispatched after `SaveChanges`.
- **Repository Pattern** — Abstracted data access behind `IDocumentRepository`, `IDocumentChunkRepository`.
- **Unit of Work** — EF Core `DbContext` acts as the Unit of Work.
- **Outbox Pattern** — Domain events are persisted to an `OutboxMessages` table in the same transaction, then published to Service Bus by a background worker. This guarantees at-least-once delivery.
- **Result Pattern** — Commands/Queries return `Result<T>` to avoid exceptions for expected failures.
- **Background Processing** — Document indexing (chunking + embedding + AI Search upsert) runs asynchronously via a `BackgroundService` to avoid blocking the upload request.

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
| Blob Storage | Azure.Storage.Blobs | 12.22.x |
| AI / Embeddings | Azure.AI.OpenAI | 2.1.x |
| Vector Search | Azure.Search.Documents | 11.7.x |
| Document Parsing | DocumentFormat.OpenXml | 3.2.x |
| PDF Parsing | PdfPig | 0.1.x |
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
| AdminPortal → KnowledgeService | HTTP REST | See [`HTTP_API.md`](./HTTP_API.md) for full endpoint reference |
| AgentRuntimeService → KnowledgeService | gRPC | See [`GRPC_API.md`](./GRPC_API.md) for proto definitions and contracts |
| KnowledgeService → Azure Service Bus | Async Events | See [`EVENTS.md`](./EVENTS.md) for event schemas and Service Bus configuration |
| TenantService → KnowledgeService | Async Events | KnowledgeService subscribes to `TenantDeactivated` events |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Full REST API endpoint table with methods, routes, descriptions, and request/response examples |
| [`GRPC_API.md`](./GRPC_API.md) | Complete Protobuf definitions for all gRPC services, request/response messages |
| [`EVENTS.md`](./EVENTS.md) | Service Bus topic/subscription config, event contracts (C# records), retry policies, outbox pattern |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | Full SQL schema, entity definitions, indexes, migration strategy |

### Communication Flow Summary

```
AdminPortal ──HTTP REST──► KnowledgeService ──Service Bus──► (subscribers)
                                  │
                                  ├── Azure Blob Storage (raw files)
                                  ├── Azure OpenAI (embeddings)
                                  └── Azure AI Search (vector index)

AgentRuntimeService ──gRPC──► KnowledgeService (SearchKnowledge, GetDocumentContext)

TenantService ──Service Bus──► KnowledgeService (TenantDeactivated → cleanup)
```

---

## 5. Authentication & Authorization

### REST API (AdminPortal → KnowledgeService)

- **Azure AD / Entra ID** bearer token authentication.
- JWT validated via `Microsoft.Identity.Web`.
- Role-based authorization:

| Role | Permissions |
|---|---|
| `SuperAdmin` | Full CRUD on all tenant documents |
| `TenantAdmin` | CRUD documents within own tenant |
| `Viewer` | Read-only access to own tenant documents, search preview |

```csharp
// Program.cs — Authentication setup
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("SuperAdmin", policy => policy.RequireRole("SuperAdmin"));
    options.AddPolicy("TenantAdmin", policy => policy.RequireRole("SuperAdmin", "TenantAdmin"));
    options.AddPolicy("ReadOnly", policy => policy.RequireRole("SuperAdmin", "TenantAdmin", "Viewer"));
});

// Endpoint usage
app.MapGet("/api/v1/tenants/{tenantId}/documents", GetDocumentsHandler)
   .RequireAuthorization("ReadOnly");

app.MapPost("/api/v1/tenants/{tenantId}/documents", UploadDocumentHandler)
   .RequireAuthorization("TenantAdmin");
```

### gRPC API (AgentRuntimeService → KnowledgeService)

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
| `Documents` | Core document metadata — title, file info, index status, tenant scoping |
| `DocumentChunks` | Chunked text content with embedding vectors and token counts |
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
| Azure SQL | Document metadata + chunk storage | Connection string (Key Vault) | 30s | N/A |
| Redis | Caching search results, document metadata | Connection string (Key Vault) | 5s | N/A |
| Azure Service Bus | Event publishing | Connection string (Key Vault) | 30s | N/A |
| Azure Key Vault | Secret retrieval | Managed Identity | 10s | 25 req/s |
| Azure Blob Storage | Raw document file storage | Connection string (Key Vault) | 60s | N/A |
| Azure OpenAI | Embedding generation (text-embedding-3-large) | API key (Key Vault) | 30s | 1000 RPM |
| Azure AI Search | Vector index for semantic search | API key (Key Vault) | 15s | N/A |

### Blob Storage Integration

```csharp
public interface IBlobStorageService
{
    Task<string> UploadDocumentAsync(Guid tenantId, string fileName, Stream content, string contentType, CancellationToken ct);
    Task<Stream> DownloadDocumentAsync(string blobPath, CancellationToken ct);
    Task DeleteDocumentAsync(string blobPath, CancellationToken ct);
    Task DeleteTenantContainerAsync(Guid tenantId, CancellationToken ct);
}
```

### Embedding Service Integration

```csharp
public interface IEmbeddingService
{
    Task<ReadOnlyMemory<float>> GenerateEmbeddingAsync(string text, CancellationToken ct);
    Task<IReadOnlyList<ReadOnlyMemory<float>>> GenerateEmbeddingBatchAsync(IReadOnlyList<string> texts, CancellationToken ct);
}
```

### Vector Search Integration

```csharp
public interface IVectorSearchService
{
    Task IndexChunksAsync(Guid tenantId, IReadOnlyList<DocumentChunk> chunks, CancellationToken ct);
    Task<IReadOnlyList<SearchResult>> SearchAsync(Guid tenantId, string query, int topK, double minRelevanceScore, CancellationToken ct);
    Task DeleteDocumentChunksAsync(Guid tenantId, Guid documentId, CancellationToken ct);
    Task DeleteTenantIndexAsync(Guid tenantId, CancellationToken ct);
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
    "Audience": "api://smartsphere-knowledge-service"
  },
  "ConnectionStrings": {
    "KnowledgeDb": "{{from-keyvault}}",
    "Redis": "{{from-keyvault}}",
    "ServiceBus": "{{from-keyvault}}",
    "BlobStorage": "{{from-keyvault}}"
  },
  "ServiceBus": {
    "KnowledgeEventsTopic": "knowledge-events",
    "TenantEventsSubscription": "knowledge-tenant-sub",
    "OutboxPollingIntervalSeconds": 5
  },
  "BlobStorage": {
    "ContainerPrefix": "knowledge-",
    "MaxFileSizeMB": 50
  },
  "Embedding": {
    "Provider": "AzureOpenAI",
    "DeploymentName": "text-embedding-3-large",
    "Endpoint": "{{from-keyvault}}",
    "ModelDimensions": 3072,
    "MaxTokensPerChunk": 512,
    "ChunkOverlapTokens": 50,
    "BatchSize": 16
  },
  "Search": {
    "Provider": "AzureAISearch",
    "Endpoint": "{{from-keyvault}}",
    "IndexPrefix": "knowledge-",
    "DefaultTopK": 5,
    "DefaultMinRelevanceScore": 0.7
  },
  "Redis": {
    "InstanceName": "KnowledgeService:",
    "DefaultExpirationMinutes": 10
  },
  "Indexing": {
    "MaxConcurrentIndexingJobs": 5,
    "RetryMaxAttempts": 3,
    "RetryDelaySeconds": 30
  },
  "AllowedFileTypes": [".pdf", ".docx", ".txt", ".md"],
  "FeatureFlags": {
    "EnableSemanticSearch": true,
    "EnableReindexing": true,
    "EnableBatchEmbedding": true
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
public class UploadDocumentCommandValidator : AbstractValidator<UploadDocumentCommand>
{
    public UploadDocumentCommandValidator()
    {
        RuleFor(x => x.TenantId)
            .NotEmpty().WithMessage("Tenant ID is required.");

        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Document title is required.")
            .MaximumLength(500).WithMessage("Title must not exceed 500 characters.");

        RuleFor(x => x.Description)
            .MaximumLength(2000).WithMessage("Description must not exceed 2000 characters.");

        RuleFor(x => x.FileName)
            .NotEmpty().WithMessage("File name is required.")
            .Must(BeAllowedFileType).WithMessage("File type not allowed. Supported: PDF, DOCX, TXT, MD.");

        RuleFor(x => x.FileSize)
            .GreaterThan(0).WithMessage("File cannot be empty.")
            .LessThanOrEqualTo(50 * 1024 * 1024).WithMessage("File size must not exceed 50 MB.");
    }

    private static bool BeAllowedFileType(string fileName)
    {
        var ext = Path.GetExtension(fileName)?.ToLowerInvariant();
        return ext is ".pdf" or ".docx" or ".txt" or ".md";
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
// HTTP 400 → validation errors (invalid file type, size exceeded)
// HTTP 404 → document not found
// HTTP 409 → document with same title already exists for tenant
// HTTP 413 → file too large (pre-validation by middleware)
// HTTP 429 → rate limit exceeded
// HTTP 500 → unexpected error (logged, generic message returned)
```

### Standardized gRPC Error Handling

```csharp
// gRPC errors use standard status codes
// NOT_FOUND → document or tenant not found
// PERMISSION_DENIED → invalid API key
// INVALID_ARGUMENT → missing required fields, invalid top_k / min_relevance_score
// UNAVAILABLE → downstream service failure (AI Search, embedding service)
// INTERNAL → unexpected error

catch (DocumentNotFoundException ex)
{
    throw new RpcException(new Status(StatusCode.NotFound, ex.Message));
}
catch (SearchServiceUnavailableException ex)
{
    throw new RpcException(new Status(StatusCode.Unavailable, ex.Message));
}
```

---

## 11. Logging & Monitoring

### Health Checks

Register all health checks in a single extension method. This keeps `Program.cs` clean and makes health check configuration centralized and testable.

```csharp
/// <summary>
/// Registers all KnowledgeService health checks: SQL Server, Redis, Azure Service Bus, Blob Storage, and Azure AI Search.
/// Call this once in Program.cs via builder.Services.AddKnowledgeServiceHealthChecks(builder.Configuration).
/// </summary>
public static class HealthCheckExtensions
{
    public static IServiceCollection AddKnowledgeServiceHealthChecks(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddSqlServer(
                configuration.GetConnectionString("KnowledgeDb")!,
                name: "sqlserver",
                tags: ["db", "ready"])
            .AddRedis(
                configuration.GetConnectionString("Redis")!,
                name: "redis",
                tags: ["cache", "ready"])
            .AddAzureServiceBusTopic(
                configuration.GetConnectionString("ServiceBus")!,
                "knowledge-events",
                name: "servicebus",
                tags: ["messaging", "ready"])
            .AddAzureBlobStorage(
                configuration.GetConnectionString("BlobStorage")!,
                name: "blobstorage",
                tags: ["storage", "ready"])
            .AddCheck<AzureAISearchHealthCheck>(
                "azure-ai-search",
                tags: ["search", "ready"]);

        return services;
    }
}

// Program.cs usage:
builder.Services.AddKnowledgeServiceHealthChecks(builder.Configuration);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false }); // liveness — always OK if process is up
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") }); // readiness
```

### Structured Logging

```csharp
Log.Information("Document uploaded: {DocumentId} for tenant {TenantId} by {UserId}, size {FileSize} bytes",
    document.Id, document.TenantId, userId, fileSize);
Log.Information("Indexing completed: {DocumentId}, {ChunkCount} chunks, {Duration}ms",
    documentId, chunkCount, duration);
Log.Warning("Indexing failed for document {DocumentId}: {Error}",
    documentId, errorMessage);
Log.Information("Semantic search: tenant {TenantId}, query length {QueryLength}, returned {ResultCount} chunks in {Duration}ms",
    tenantId, query.Length, results.Count, duration);
```

### Dashboard Alerts

- Indexing failure rate > 5% → Alert
- Search P99 latency > 500ms → Alert
- Embedding API errors > 10/hour → Alert
- Health check failure → PagerDuty

---

## 12. Performance & Scalability

### Redis Caching Strategy

```csharp
// Cache keys
"knowledge:{tenantId}:doc:{documentId}"          → Document metadata (10 min TTL)
"knowledge:{tenantId}:docs:list:{hash}"           → Paginated document list (5 min TTL)
"knowledge:{tenantId}:search:{queryHash}"         → Search results (5 min TTL)
"knowledge:{tenantId}:doc:{documentId}:status"    → Indexing status (2 min TTL)
```

- **Search result caching**: Identical queries within the TTL window are served from Redis. Cache key is derived from `tenantId + query + topK + minRelevanceScore`.
- **Cache invalidation**: When a document is uploaded, deleted, or re-indexed, relevant cache entries are evicted using wildcard key deletion.
- **Read-through cache**: gRPC `SearchKnowledge` first checks Redis, falls back to Azure AI Search.

### Indexing Pipeline Optimization

- **Batch embedding**: Chunks are sent to Azure OpenAI in batches of 16 to reduce API calls.
- **Concurrent indexing**: Up to 5 documents can be indexed simultaneously via `SemaphoreSlim`.
- **Chunking strategy**: Documents are split into 512-token chunks with 50-token overlap to maintain context continuity.
- **Streaming upload**: Large files are streamed directly to Blob Storage without buffering in memory.

### Optimization Notes

- Connection pooling: EF Core uses `MaxPoolSize=100` in the connection string.
- gRPC: Enable response compression for `SearchKnowledge` results.
- Azure AI Search: Use index aliases for zero-downtime re-indexing.
- Blob Storage: Use `UploadStreamingAsync` for large files to avoid memory pressure.

---

## 13. Security Best Practices

1. **Never store secrets in appsettings** — All secrets come from Azure Key Vault.
2. **Input sanitization** — All string inputs are trimmed and validated via FluentValidation.
3. **SQL injection prevention** — EF Core parameterized queries only; no raw SQL without parameters.
4. **Tenant isolation** — Every query includes a `TenantId` filter. Global queries are restricted to `SuperAdmin`. Blob containers are per-tenant.
5. **Audit trail** — Every mutation is logged with who (user ID), what (operation), when (timestamp), and the before/after state.
6. **Concurrency control** — EF Core `RowVersion` prevents lost updates.
7. **HTTPS only** — HSTS headers enforced; gRPC uses TLS.
8. **CORS** — Restricted to AdminPortal origin.
9. **File validation** — Content-type sniffing validates actual file content, not just extension. Antivirus scanning via external service.
10. **File size limits** — Enforced at middleware level (50 MB max) to prevent DoS.
11. **Blob path isolation** — Each tenant's files are stored in separate Blob containers: `knowledge-{tenantId}/`.
12. **Sensitive data masking** — File paths and document content are never logged in full.

---

## 14. Testing Strategy

### Unit Tests (KnowledgeService.UnitTests)

- Test all MediatR handlers (Commands + Queries).
- Test validators with valid and invalid inputs (file types, sizes, titles).
- Test document chunking logic (correct split points, overlap, token counting).
- Test embedding batch logic.
- Mock: `IDocumentRepository`, `IBlobStorageService`, `IEmbeddingService`, `IVectorSearchService`, `IEventPublisher`.

```csharp
[Fact]
public async Task UploadDocument_ValidCommand_ReturnsDocumentId()
{
    // Arrange
    var blobService = Substitute.For<IBlobStorageService>();
    blobService.UploadDocumentAsync(Arg.Any<Guid>(), Arg.Any<string>(), Arg.Any<Stream>(), Arg.Any<string>(), Arg.Any<CancellationToken>())
        .Returns("knowledge-tenant1/doc.pdf");
    var repository = Substitute.For<IDocumentRepository>();
    var handler = new UploadDocumentCommandHandler(repository, blobService, _mapper, _publisher, _auditLogger);

    // Act
    var result = await handler.Handle(new UploadDocumentCommand
    {
        TenantId = Guid.NewGuid(),
        Title = "FAQ Document",
        FileName = "faq.pdf",
        FileSize = 1024,
        FileStream = new MemoryStream(new byte[1024])
    }, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeEmpty();
    await repository.Received(1).AddAsync(Arg.Any<Document>(), Arg.Any<CancellationToken>());
}
```

### Integration Tests (KnowledgeService.IntegrationTests)

- Use Testcontainers for SQL Server and Redis.
- Test full request pipelines (HTTP upload → DB → Blob → Event).
- Test gRPC endpoints with `Grpc.Net.Client`.
- Test outbox publishing flow.
- Test indexing pipeline end-to-end with mock embedding service.

### Contract Tests (KnowledgeService.ContractTests)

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
| Namespace | `SmartSphere.GenAgent.KnowledgeService.{Layer}` | `SmartSphere.GenAgent.KnowledgeService.Domain` |
| Entity | PascalCase, singular | `Document`, `DocumentChunk` |
| Interface | `I` prefix | `IDocumentRepository` |
| Command | `{Verb}{Noun}Command` | `UploadDocumentCommand` |
| Query | `Get{Noun}Query` | `GetDocumentByIdQuery` |
| Handler | `{CommandName}Handler` | `UploadDocumentCommandHandler` |
| Validator | `{CommandName}Validator` | `UploadDocumentCommandValidator` |
| Event | `{Noun}{Verb}Event` | `DocumentUploadedEvent` |
| DTO | `{Noun}Dto` / `{Noun}Response` | `DocumentDto`, `SearchResultResponse` |

### Project Structure (per layer)

```
KnowledgeService.Domain/
├── Entities/
│   ├── Document.cs
│   └── DocumentChunk.cs
├── ValueObjects/
│   ├── IndexStatus.cs
│   └── ContentType.cs
├── Events/
│   ├── DocumentUploadedDomainEvent.cs
│   ├── DocumentIndexedDomainEvent.cs
│   └── IndexingFailedDomainEvent.cs
├── Interfaces/
│   ├── IDocumentRepository.cs
│   ├── IDocumentChunkRepository.cs
│   ├── IBlobStorageService.cs
│   ├── IEmbeddingService.cs
│   └── IVectorSearchService.cs
└── Exceptions/
    ├── DocumentNotFoundException.cs
    ├── UnsupportedFileTypeException.cs
    └── SearchServiceUnavailableException.cs

KnowledgeService.Application/
├── Documents/
│   ├── Commands/
│   │   ├── UploadDocument/
│   │   │   ├── UploadDocumentCommand.cs
│   │   │   ├── UploadDocumentCommandHandler.cs
│   │   │   └── UploadDocumentCommandValidator.cs
│   │   ├── DeleteDocument/
│   │   │   └── ...
│   │   └── ReindexDocument/
│   │       └── ...
│   ├── Queries/
│   │   ├── GetDocumentById/
│   │   │   ├── GetDocumentByIdQuery.cs
│   │   │   └── GetDocumentByIdQueryHandler.cs
│   │   ├── GetDocuments/
│   │   │   └── ...
│   │   └── SearchDocuments/
│   │       └── ...
│   └── DTOs/
│       ├── DocumentDto.cs
│       ├── DocumentListResponse.cs
│       ├── SearchResultDto.cs
│       └── SearchResultResponse.cs
├── Indexing/
│   ├── Services/
│   │   ├── DocumentChunker.cs
│   │   ├── DocumentParser.cs
│   │   └── IndexingOrchestrator.cs
│   └── DTOs/
│       └── IndexingStatusDto.cs
├── Common/
│   ├── Behaviours/
│   │   ├── ValidationBehaviour.cs
│   │   ├── LoggingBehaviour.cs
│   │   └── AuditBehaviour.cs
│   └── Mappings/
│       └── KnowledgeMappingConfig.cs
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| gRPC calls return `UNAVAILABLE` | KnowledgeService pod not ready | Check health endpoint, verify DB and AI Search connectivity |
| Document stuck in `Indexing` status | Indexing worker failed or restarted mid-process | Check indexing worker logs; trigger re-index via HTTP API |
| Search returns no results | Index not built, or embedding model mismatch | Verify document status is `Indexed`; check Azure AI Search index |
| Upload returns 413 | File exceeds 50 MB limit | Inform user of size limit; consider chunked upload for large files |
| Embedding API timeouts | Azure OpenAI rate limit or service degradation | Check Azure OpenAI dashboard; reduce batch size; implement retry |
| 401 on REST API | Expired/invalid JWT token | Verify Azure AD configuration; check token audience |
| Events not published | Outbox worker stopped or Service Bus connection lost | Check outbox table for unprocessed rows; verify SB connection string |
| Blob upload failures | Storage account connectivity or permissions | Verify Blob Storage connection string; check container access policy |
| Inconsistent search results | Stale Redis cache | Clear search cache; check cache invalidation on document changes |
| Migration failures | Schema drift between environments | Run `dotnet ef migrations script --idempotent` and review |

---

## 18. Notes for AI Agents

### When generating code for KnowledgeService:

1. **Always use CQRS** — Every operation is either a `Command` or `Query` handled by MediatR.
2. **Always include audit logging** — Use `Platform.AuditLog` in every command handler: `_auditLogger.LogAsync(action, entityType, entityId, userId, oldValue, newValue)`.
3. **Always include correlation ID** — Extract from `HttpContext` or gRPC metadata and propagate.
4. **Always validate** — Every command must have a FluentValidation validator. The `ValidationBehaviour` pipeline runs validators automatically.
5. **Prefer async/await** — All I/O operations must be async. Use `CancellationToken` everywhere.
6. **Use Result pattern** — Return `Result<T>` from handlers, not exceptions for expected failures.
7. **Tenant isolation** — Never return data across tenant boundaries unless the user has `SuperAdmin` role. Blob containers are per-tenant.
8. **Cache-first for gRPC reads** — Check Redis before Azure AI Search for frequently-run queries. Cache with appropriate TTL.
9. **Outbox for events** — Never publish directly to Service Bus from a command handler. Always write to the outbox table in the same DB transaction.
10. **Soft delete only** — Never hard-delete documents. Set status to `Deleted` and mark `DeletedAt`. Clean up blob and index entries asynchronously.
11. **Include XML doc comments** — All public methods and classes must have `<summary>` comments.
12. **Follow the folder structure** — Commands in `Commands/{Name}/`, Queries in `Queries/{Name}/`, one file per class.
13. **Use Mapster for mapping** — Do not write manual mapping code. Configure in `KnowledgeMappingConfig.cs`.
14. **Indexing is async** — Document upload returns immediately with `IndexStatus = Pending`. The `IndexingWorker` BackgroundService handles chunking, embedding, and indexing.
15. **gRPC response caching** — For `SearchKnowledge`, cache results in Redis with 5-minute TTL keyed by `tenantId + queryHash + topK + minScore`.
16. **Health checks** — Use the single `AddKnowledgeServiceHealthChecks()` extension method. Never scatter health checks across `Program.cs`.
17. **Cost tracking awareness** — Embedding API calls have a cost. Log token counts and track costs per tenant via `Platform.CostTracking`.
18. **File parsing** — Use `DocumentParser` to extract text from PDF (PdfPig) and DOCX (OpenXml). TXT and MD are read directly.

### Common pitfalls:

- **Do NOT** use `DateTime.Now` — Use `DateTimeOffset.UtcNow` or inject `ISystemClock`.
- **Do NOT** hardcode connection strings — Everything comes from Key Vault via configuration.
- **Do NOT** catch generic `Exception` — Catch specific exceptions; let the global handler manage unexpected ones.
- **Do NOT** return EF entities from API endpoints — Always map to DTOs.
- **Do NOT** forget `CancellationToken` — Pass it through every async method chain.
- **Do NOT** buffer entire files in memory — Use streaming for blob uploads/downloads.
- **Do NOT** embed synchronously in the upload handler — Always queue for background processing.
- **Do NOT** store embeddings in SQL for search — SQL stores chunks for reference; Azure AI Search handles vector similarity.

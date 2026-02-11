# SmartSphere.GenAgent — Administration Architecture

> Control Plane — Configuration and management of tenants, agents, skills, and knowledge.

---

## 1. Overview

The Administration plane is the **control layer** of the SmartSphere.GenAgent platform. It handles all configuration — creating tenants, defining agents, registering skills, uploading knowledge — but never processes live user conversations.

All changes made here propagate to the Runtime plane via **Azure Service Bus events**, ensuring the runtime always operates on the latest published configuration.

**Key principle:** Admin services are the **source of truth** for configuration. Runtime services **read and cache** this configuration.

---

## 2. Service Map

| Service | Purpose | Type |
|---|---|---|
| **AdminPortal** | SPA for platform administrators | React + TypeScript frontend |
| **TenantService** | Tenant CRUD, quotas, billing contacts, rate limit config | ASP.NET Core (REST + gRPC) |
| **AgentCatalogService** | Agent CRUD, versioning, skill assignment, publish lifecycle | ASP.NET Core (REST + gRPC) |
| **SkillRegistryService** | Skill registration, API schema, connection references, versioning | ASP.NET Core (REST + gRPC) |
| **KnowledgeService** | Document upload, vector indexing (RAG), search API | ASP.NET Core (REST + gRPC) |

---

## 3. Data Flow Diagram

### 3.1 Admin CRUD Flow (Synchronous)

```mermaid
flowchart LR
    Admin["Admin User<br/>(Browser)"]
    Portal["AdminPortal<br/>(SPA)"]
    TS["TenantService"]
    ACS["AgentCatalogService"]
    SRS["SkillRegistryService"]
    KS["KnowledgeService"]

    Admin -->|HTTPS| Portal
    Portal -->|REST API| TS
    Portal -->|REST API| ACS
    Portal -->|REST API| SRS
    Portal -->|REST API| KS

    TS -->|SQL| TSDb[(TenantServiceDb)]
    ACS -->|SQL| ACSDb[(AgentCatalogDb)]
    SRS -->|SQL| SRSDb[(SkillRegistryDb)]
    KS -->|SQL| KSDb[(KnowledgeDb)]
    KS -->|Blob| Blob[(Azure Blob<br/>Storage)]
    KS -->|Indexing| Search[(Azure AI<br/>Search)]
```

### 3.2 Event Propagation Flow (Asynchronous)

When an admin makes a change, the owning service writes the change to its database **and** an outbox table in the same transaction. A background worker publishes the event to Azure Service Bus.

```mermaid
flowchart TD
    subgraph Admin Service
        Handler["Command Handler"]
        DB[(Database)]
        Outbox["OutboxMessages Table"]
        Worker["OutboxPublisherWorker"]
    end

    subgraph Azure Service Bus
        Topic["Topic<br/>(e.g. tenant-events)"]
        Sub1["Subscription:<br/>agent-catalog-sub"]
        Sub2["Subscription:<br/>channel-gateway-sub"]
        Sub3["Subscription:<br/>skill-registry-sub"]
    end

    Handler -->|"1. Save entity + event<br/>in same transaction"| DB
    Handler -->|"1. Save entity + event<br/>in same transaction"| Outbox
    Worker -->|"2. Poll & publish"| Topic
    Topic --> Sub1
    Topic --> Sub2
    Topic --> Sub3

    Sub1 -->|"3. Cache invalidation"| ACS["AgentCatalogService"]
    Sub2 -->|"3. Cache invalidation"| CGS["ChannelGatewayService<br/>(Runtime)"]
    Sub3 -->|"3. Cache invalidation"| SRS["SkillRegistryService"]
```

### 3.3 Full Administration Data Flow

```mermaid
flowchart TB
    Admin["Admin User"] -->|HTTPS + JWT| Portal["AdminPortal SPA"]

    Portal -->|"POST /api/v1/tenants"| TS["TenantService"]
    Portal -->|"POST /api/v1/agents"| ACS["AgentCatalogService"]
    Portal -->|"POST /api/v1/skills"| SRS["SkillRegistryService"]
    Portal -->|"POST /api/v1/documents"| KS["KnowledgeService"]

    TS -->|Write| TSDb[(TenantServiceDb)]
    TS -->|Publish| SB["Azure Service Bus"]
    ACS -->|Write| ACSDb[(AgentCatalogDb)]
    ACS -->|Publish| SB
    SRS -->|Write| SRSDb[(SkillRegistryDb)]
    SRS -->|Publish| SB
    KS -->|Write| KSDb[(KnowledgeDb)]
    KS -->|Upload| Blob[(Blob Storage)]
    KS -->|Index| Search[(AI Search)]
    KS -->|Publish| SB

    SB -->|"Events"| Runtime["Runtime Services<br/>(cache invalidation)"]

    TS -.->|Read secrets| KV["Azure Key Vault"]
    ACS -.->|Read secrets| KV
    SRS -.->|Read secrets| KV
    KS -.->|Read secrets| KV
```

---

## 4. Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant User as Admin User
    participant SPA as AdminPortal SPA
    participant AAD as Azure AD / Entra ID
    participant API as Admin Service API

    User->>SPA: Open portal
    SPA->>AAD: Redirect to login (MSAL.js)
    AAD-->>SPA: JWT access token (with roles)
    SPA->>API: REST call + Bearer token
    API->>API: Validate JWT (Microsoft.Identity.Web)
    API->>API: Check role policy
    alt Authorized
        API-->>SPA: 200 OK + data
    else Forbidden
        API-->>SPA: 403 Forbidden
    end
```

### Role Matrix

| Role | TenantService | AgentCatalogService | SkillRegistryService | KnowledgeService |
|---|---|---|---|---|
| **SuperAdmin** | Full CRUD all tenants | Full CRUD all agents | Full CRUD all skills | Full CRUD all documents |
| **TenantAdmin** | Read/Update own tenant | CRUD agents in own tenant | CRUD skills in own tenant | CRUD documents in own tenant |
| **Viewer** | Read own tenant | Read agents in own tenant | Read skills in own tenant | Read/search documents in own tenant |

---

## 5. Audit Logging Flow

Every admin mutation is captured by the `Platform.AuditLog` MediatR pipeline behavior.

```mermaid
sequenceDiagram
    participant SPA as AdminPortal
    participant API as Admin Service
    participant Behavior as AuditBehaviour<br/>(MediatR Pipeline)
    participant Handler as Command Handler
    participant DB as Database
    participant Audit as AuditLogs Table

    SPA->>API: PUT /api/v1/tenants/{id}
    API->>Behavior: CreateTenantCommand
    Behavior->>Behavior: Capture old state (before)
    Behavior->>Handler: Execute command
    Handler->>DB: Save changes
    Handler-->>Behavior: Result
    Behavior->>Behavior: Capture new state (after)
    Behavior->>Audit: Write AuditLogEntry<br/>(who, what, when, before, after)
    Behavior-->>API: Return result
    API-->>SPA: 200 OK
```

### Audit Log Entry Fields

| Field | Source |
|---|---|
| UserId | JWT `sub` claim |
| UserEmail | JWT `email` claim |
| Action | `Create`, `Update`, `Delete`, `Publish` |
| EntityType | `Tenant`, `Agent`, `Skill`, `Document` |
| EntityId | Resource GUID |
| OldValue | JSON snapshot before change |
| NewValue | JSON snapshot after change |
| IpAddress | `X-Forwarded-For` header |
| Timestamp | `DateTimeOffset.UtcNow` |
| CorrelationId | Request correlation ID |
| ServiceName | Originating service |

---

## 6. Inter-Service Communication

| From | To | Protocol | Purpose |
|---|---|---|---|
| AdminPortal | TenantService | HTTP REST | Tenant CRUD |
| AdminPortal | AgentCatalogService | HTTP REST | Agent CRUD |
| AdminPortal | SkillRegistryService | HTTP REST | Skill CRUD |
| AdminPortal | KnowledgeService | HTTP REST | Document management |
| TenantService | Azure Service Bus | Async (Outbox) | Tenant events |
| AgentCatalogService | Azure Service Bus | Async (Outbox) | Agent events |
| SkillRegistryService | Azure Service Bus | Async (Outbox) | Skill events |
| KnowledgeService | Azure Service Bus | Async (Outbox) | Knowledge events |
| KnowledgeService | Azure Blob Storage | HTTPS | Document file storage |
| KnowledgeService | Azure AI Search | HTTPS | Vector indexing |
| KnowledgeService | Azure OpenAI | HTTPS | Embedding generation |
| All Admin Services | Azure Key Vault | HTTPS | Secret retrieval |

> **Note:** Admin services do NOT call each other directly. They communicate only through Service Bus events for cache invalidation and state propagation.

---

## 7. Event Propagation

### Topics and Subscribers

| Topic | Publisher | Events | Subscribers |
|---|---|---|---|
| `tenant-events` | TenantService | `TenantCreated`, `TenantUpdated`, `TenantDeactivated`, `QuotaChanged`, `QuotaExceeded` | AgentCatalogService, SkillRegistryService, KnowledgeService, ChannelGatewayService |
| `agent-events` | AgentCatalogService | `AgentCreated`, `AgentPublished`, `AgentArchived`, `AgentSkillsChanged` | AgentRuntimeService |
| `skill-events` | SkillRegistryService | `SkillRegistered`, `SkillUpdated`, `SkillDeactivated` | AgentRuntimeService, AgentCatalogService |
| `knowledge-events` | KnowledgeService | `DocumentUploaded`, `DocumentIndexed`, `DocumentDeleted` | AgentRuntimeService |

### Propagation Guarantees

- **At-least-once delivery** via the Outbox pattern (write event to DB in same transaction as entity change).
- **Duplicate detection** enabled on Service Bus topics (5-minute window).
- **Dead-letter queue** for failed messages after 10 delivery attempts.
- **Events carry metadata only** — subscribers fetch full data via gRPC if needed.

---

## 8. Data Ownership

| Service | Database | Key Tables |
|---|---|---|
| **TenantService** | `TenantServiceDb` | Tenants, TenantSettings, TenantQuotas, TenantBillingContacts, UsageRecords, OutboxMessages |
| **AgentCatalogService** | `AgentCatalogDb` | Agents, AgentVersions, AgentSkills, OutboxMessages |
| **SkillRegistryService** | `SkillRegistryDb` | Skills, SkillVersions, SkillParameters, OutboxMessages |
| **KnowledgeService** | `KnowledgeDb` | Documents, DocumentChunks, OutboxMessages |
| **AdminPortal** | None | Stateless SPA — all data via REST APIs |

**Storage services:**
- Azure Blob Storage — raw document files (owned by KnowledgeService)
- Azure AI Search — vector index (owned by KnowledgeService)
- Redis — caching layer (shared, each service uses its own key prefix)

---

## 9. Shared NuGet Packages Used

| Package | TS | ACS | SRS | KS | Portal |
|---|---|---|---|---|---|
| Platform.Common | x | x | x | x | — |
| Platform.AuditLog | x | x | x | x | — |
| Platform.Security | x | x | x | x | — |
| Platform.Messaging | x | x | x | x | — |
| Platform.Data | x | x | x | x | — |
| Platform.gRPC | x | x | x | x | — |
| Platform.CostTracking | x | — | — | — | — |

> TS = TenantService, ACS = AgentCatalogService, SRS = SkillRegistryService, KS = KnowledgeService

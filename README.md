# SmartSphere.GenAgent — Multi-Agent Platform

Enterprise-grade multi-agent AI platform for handling real-time customer interactions across phone, web chat, WhatsApp, and SMS through configurable AI agents.

---

## Architecture

The platform is split into three layers:

| Layer | Purpose |
|---|---|
| **Administration** | Configure tenants, agents, skills, and knowledge |
| **Runtime** | Handle live user conversations |
| **Shared** | Cross-cutting NuGet packages and infrastructure |

### Architecture Documents

- [`ARCHITECTURE_ADMINISTRATION.md`](./ARCHITECTURE_ADMINISTRATION.md) — Control plane data flows and service interactions
- [`ARCHITECTURE_RUNTIME.md`](./ARCHITECTURE_RUNTIME.md) — Execution plane request lifecycle and async processing

---

## Services

### Administration (Control Plane)

| Service | Purpose |
|---|---|
| [TenantService](./services/SmartSphere.GenAgent.TenantService/) | Tenant management, quotas, billing contacts |
| [AgentCatalogService](./services/SmartSphere.GenAgent.AgentCatalogService/) | Agent CRUD, versioning, skill assignment |
| [SkillRegistryService](./services/SmartSphere.GenAgent.SkillRegistryService/) | Skill registration, API schemas, connection references |
| [KnowledgeService](./services/SmartSphere.GenAgent.KnowledgeService/) | Document storage, vector indexing, RAG search |
| [AdminPortal](./services/SmartSphere.GenAgent.AdminPortal/) | SPA for platform administration |

### Runtime (Execution Plane)

| Service | Purpose | Phase |
|---|---|---|
| [ChannelGatewayService](./services/SmartSphere.GenAgent.ChannelGatewayService/) | Channel entry point, quota enforcement, routing | 1 |
| [AgentRuntimeService](./services/SmartSphere.GenAgent.AgentRuntimeService/) | Core orchestration — LLM, tools, sessions, multi-agent | 1 |
| [TranscriptWorker](./services/SmartSphere.GenAgent.TranscriptWorker/) | Async transcript persistence and summarization | 1 |
| [ToolExecutionService](./services/SmartSphere.GenAgent.ToolExecutionService/) | Sandboxed external API execution | 2 |
| [ModelGatewayService](./services/SmartSphere.GenAgent.ModelGatewayService/) | Centralized LLM access with fallback and cost control | 2 |

### Shared NuGet Packages

| Package | Purpose |
|---|---|
| [Platform.Common](./packages/SmartSphere.GenAgent.Platform.Common/) | Result pattern, base entities, guards, pagination |
| [Platform.Observability](./packages/SmartSphere.GenAgent.Platform.Observability/) | Structured logging, correlation IDs, health checks |
| [Platform.AuditLog](./packages/SmartSphere.GenAgent.Platform.AuditLog/) | Admin activity logging (who, what, when) |
| [Platform.CostTracking](./packages/SmartSphere.GenAgent.Platform.CostTracking/) | Per-request cost calculation and tenant quota tracking |
| [Platform.Security](./packages/SmartSphere.GenAgent.Platform.Security/) | Auth, authorization, Key Vault, tenant context |
| [Platform.Messaging](./packages/SmartSphere.GenAgent.Platform.Messaging/) | Service Bus abstractions, outbox pattern |
| [Platform.Data](./packages/SmartSphere.GenAgent.Platform.Data/) | EF Core abstractions, Redis cache, repository pattern |
| [Platform.gRPC](./packages/SmartSphere.GenAgent.Platform.gRPC/) | gRPC interceptors, client factories, error mapping |

---

## Tech Stack

| Component | Technology |
|---|---|
| Runtime | .NET 10 / C# 13 |
| Inter-service | gRPC |
| Admin API | REST (Minimal APIs) |
| Frontend | React 19 / TypeScript / Vite |
| Database | Azure SQL / SQL Server |
| Cache | Redis |
| Messaging | Azure Service Bus |
| AI | Azure OpenAI |
| Search | Azure AI Search |
| Secrets | Azure Key Vault |
| Auth | Azure AD / Entra ID |
| Hosting | Kubernetes (AKS) |

---

## Request Flow (Simplified)

```
User → ChannelGateway → [Validate Tenant + Check Quota] → AgentRuntime → [LLM + Tools + Knowledge] → Response
                                                                 ↓
                                                          Service Bus → TranscriptWorker → DB
```

---

## Getting Started

Each service has an `INSTRUCTIONS.md` with full setup details. Start with the [Phase 1 minimal set](#runtime-execution-plane):

1. TenantService
2. AgentCatalogService
3. SkillRegistryService
4. ChannelGatewayService
5. AgentRuntimeService
6. Redis + SQL Server
7. Azure Service Bus

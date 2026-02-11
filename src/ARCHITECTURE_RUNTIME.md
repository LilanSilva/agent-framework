# SmartSphere.GenAgent — Runtime Architecture

> Execution Plane — Handles live user interactions across all channels.

---

## 1. Overview

The Runtime plane is the **execution layer** of the SmartSphere.GenAgent platform. It processes live user conversations across phone, web chat, WhatsApp, and SMS. Every message enters through a single gateway, gets orchestrated by the agent runtime, and produces a response — all while tracking cost, enforcing quotas, and recording transcripts asynchronously.

**Key principle:** The synchronous path (user waiting) is optimized for speed. All non-critical work (transcripts, analytics, summaries) is offloaded to async workers via Azure Service Bus.

---

## 2. Service Map

| Service | Purpose | Type | Phase |
|---|---|---|---|
| **ChannelGatewayService** | Entry point — normalize channels, enforce quota, route to runtime | ASP.NET Core (REST + gRPC client) | 1 |
| **AgentRuntimeService** | Core orchestration — run agents, call LLM, execute tools, manage sessions | ASP.NET Core (gRPC server + client) | 1 |
| **TranscriptWorker** | Async worker — persist transcripts, generate summaries, analytics | .NET Worker Service | 1 |
| **ToolExecutionService** | Sandboxed external API execution with circuit breakers | ASP.NET Core (gRPC only) | 2 |
| **ModelGatewayService** | Centralized LLM access with routing, fallback, cost control | ASP.NET Core (gRPC only) | 2 |

---

## 3. Request Lifecycle Diagram

### 3.1 Full Synchronous Request Path

```mermaid
sequenceDiagram
    participant User as User<br/>(Phone/Chat/WhatsApp/SMS)
    participant CGS as ChannelGatewayService
    participant TS as TenantService
    participant ARS as AgentRuntimeService
    participant ACS as AgentCatalogService
    participant SRS as SkillRegistryService
    participant KS as KnowledgeService
    participant LLM as Azure OpenAI
    participant Redis as Redis
    participant SB as Service Bus

    User->>CGS: Incoming message (webhook/HTTP)
    CGS->>CGS: Normalize to ChannelRequest

    CGS->>TS: gRPC: ValidateTenant(tenant_id)
    TS-->>CGS: is_valid, is_active

    CGS->>TS: gRPC: CheckQuota(tenant_id, estimated_cost)
    TS-->>CGS: is_allowed, remaining_budget

    alt Quota Exceeded
        CGS-->>User: 429 — Quota exceeded
        CGS->>SB: Publish RequestRejected event
        CGS->>TS: Trigger billing email
    end

    CGS->>TS: gRPC: GetRateLimitConfig(tenant_id)
    CGS->>CGS: Apply rate limit (Redis)

    CGS->>ARS: gRPC: ProcessRequest(ChannelRequest)

    ARS->>Redis: Load session (or create new)
    ARS->>ACS: gRPC: GetAgentConfig(agent_id)
    ARS->>SRS: gRPC: GetSkillsByIds(skill_ids)

    ARS->>LLM: Chat completion (system prompt + history + tools)
    LLM-->>ARS: Response (text + tool_calls)

    opt Tool calls returned
        ARS->>SRS: Resolve skill connection
        ARS->>ARS: Execute tool (Phase 1: direct HTTP)
        ARS->>LLM: Send tool results, get final response
        LLM-->>ARS: Final response
    end

    opt RAG search needed
        ARS->>KS: gRPC: SearchKnowledge(query)
        KS-->>ARS: Relevant document chunks
        ARS->>LLM: Augmented prompt with context
        LLM-->>ARS: Response with knowledge
    end

    ARS->>Redis: Save session state
    ARS->>TS: gRPC: RecordUsage(cost breakdown)
    ARS->>SB: Publish MessageProcessed event

    ARS-->>CGS: ProcessResponse (text + cost)
    CGS->>CGS: Format to channel response
    CGS-->>User: Response (TwiML/JSON/WhatsApp)
```

### 3.2 Simplified Flow Diagram

```mermaid
flowchart LR
    User["User"] -->|"Phone / Chat / WhatsApp / SMS"| CGS["ChannelGatewayService"]

    CGS -->|"1. Validate + Quota"| TS["TenantService<br/>(gRPC)"]
    CGS -->|"2. Process"| ARS["AgentRuntimeService<br/>(gRPC)"]

    ARS -->|"Load config"| ACS["AgentCatalogService<br/>(gRPC)"]
    ARS -->|"Load skills"| SRS["SkillRegistryService<br/>(gRPC)"]
    ARS -->|"RAG search"| KS["KnowledgeService<br/>(gRPC)"]
    ARS -->|"Inference"| LLM["Azure OpenAI"]
    ARS -->|"Session"| Redis[(Redis)]
    ARS -->|"Record cost"| TS

    ARS -->|"3. Response"| CGS
    CGS -->|"Formatted reply"| User
```

---

## 4. Async Event Flow Diagram

```mermaid
flowchart TD
    ARS["AgentRuntimeService"] -->|"Publish events<br/>(via Outbox)"| SB["Azure Service Bus<br/>Topic: runtime-events"]

    SB -->|"transcript-worker-sub"| TW["TranscriptWorker"]

    TW -->|"Persist"| DB[(TranscriptDb)]
    TW -->|"Summarize"| LLM["Azure OpenAI<br/>(gpt-4o-mini)"]

    subgraph "Events Published by AgentRuntimeService"
        E1["ConversationStarted"]
        E2["MessageProcessed"]
        E3["ToolExecuted"]
        E4["AgentHandoff"]
        E5["ConversationEnded"]
        E6["ConversationAbandoned"]
    end

    subgraph "TranscriptWorker Actions"
        A1["Create transcript record"]
        A2["Append message to transcript"]
        A3["Record tool call"]
        A4["Record handoff"]
        A5["Finalize + summarize"]
        A6["Flag abandoned + summarize"]
    end

    E1 --> A1
    E2 --> A2
    E3 --> A3
    E4 --> A4
    E5 --> A5
    E6 --> A6
```

### Event Flow Guarantees

- **Outbox pattern**: Events written to DB in the same transaction as state changes. Background worker publishes to Service Bus.
- **Session-based ordering**: Service Bus sessions ensure events for the same conversation are processed in FIFO order.
- **Idempotent handlers**: Every handler checks `ProcessedEvents` table before processing. Safe to replay.
- **Dead-letter**: Failed messages (after 10 retries) land in dead-letter queue with alerts.

---

## 5. Quota Enforcement Flow

```mermaid
flowchart TD
    CGS["ChannelGatewayService"] -->|"gRPC: CheckQuota"| TS["TenantService"]
    TS -->|"Read counter"| Redis[(Redis<br/>usage counter)]

    TS -->|"is_allowed = true"| Proceed["Continue to AgentRuntime"]
    TS -->|"is_allowed = false"| Block["Block Request"]

    Block --> Reject["Return 429 to user"]
    Block --> Email["Send email to<br/>billing contacts"]
    Block --> Event["Publish QuotaExceeded<br/>event to Service Bus"]

    Proceed --> ARS["AgentRuntimeService"]
    ARS -->|"After processing"| Record["gRPC: RecordUsage<br/>(actual cost)"]
    Record --> TS
    TS -->|"Atomic increment"| Redis
    TS -->|"Persist"| DB[(UsageRecords)]

    TS -->|"Usage > 80%"| Warn["Publish QuotaThresholdReached"]
    TS -->|"Usage > 100%"| Exceed["Publish QuotaExceeded<br/>+ email billing contacts"]
```

### Quota Check Timeline (per request)

| Step | When | What |
|---|---|---|
| **Pre-check** | Before routing to runtime | `CheckQuota` — reject early if over limit |
| **Record** | After runtime completes | `RecordUsage` — record actual cost (tokens + tools) |
| **Alert** | On threshold crossing | Publish event at 80% and 90% thresholds |
| **Block** | On limit exceeded | All subsequent requests for this tenant are rejected |

---

## 6. Cost Tracking Flow

```mermaid
flowchart LR
    subgraph "Single Request Cost Accumulation"
        LLM1["LLM Call 1<br/>Input: 500 tokens<br/>Output: 200 tokens<br/>Cost: $0.004"]
        Tool1["Tool Call<br/>Booking API<br/>Cost: $0.001"]
        LLM2["LLM Call 2<br/>Input: 800 tokens<br/>Output: 150 tokens<br/>Cost: $0.006"]
        RAG["RAG Search<br/>Cost: $0.0005"]
    end

    LLM1 --> Total["RequestCostContext<br/>Total: $0.0115"]
    Tool1 --> Total
    LLM2 --> Total
    RAG --> Total

    Total -->|"gRPC: RecordUsage"| TS["TenantService"]
    TS -->|"INCRBYFLOAT"| Redis[(Redis<br/>Monthly Counter)]
    TS -->|"INSERT"| DB[(UsageRecords)]
```

### Cost Breakdown Per Request

| Component | Calculation |
|---|---|
| LLM Cost | `(input_tokens / 1000) * input_price + (output_tokens / 1000) * output_price` |
| Tool Cost | Fixed cost per call or metered (configurable per skill) |
| RAG Cost | Embedding generation cost (if re-embedding query) |
| **Total** | Sum of all components — reported via `RecordUsage` |

---

## 7. Session Management

```mermaid
flowchart LR
    subgraph "Hot State (Redis)"
        Session["Session Object<br/>- Agent ID<br/>- Message History<br/>- Tool State<br/>- Cost Accumulator"]
    end

    subgraph "Durable State (SQL)"
        Messages["ConversationMessages<br/>- Full message content<br/>- Token counts<br/>- Costs"]
    end

    ARS["AgentRuntimeService"] -->|"Read/Write<br/>every turn"| Session
    ARS -->|"Write<br/>via Outbox"| Messages

    Session -->|"TTL: 30 min<br/>inactivity"| Expire["Session Expires"]
    Expire -->|"ConversationAbandoned<br/>event"| TW["TranscriptWorker"]
```

### Session Lifecycle

| State | Trigger | Storage |
|---|---|---|
| **Created** | First message from user | Redis (new key) + ConversationStarted event |
| **Active** | Each subsequent message | Redis (updated) + MessageProcessed event |
| **Handed Off** | Agent routes to another agent | Redis (updated agent ID) + AgentHandoff event |
| **Ended** | User or agent ends conversation | Redis (deleted) + ConversationEnded event |
| **Abandoned** | No activity for 30 minutes | Redis (expired by TTL) + ConversationAbandoned event |

---

## 8. Multi-Agent Handoff

```mermaid
sequenceDiagram
    participant User
    participant CGS as ChannelGateway
    participant ARS as AgentRuntime
    participant FAQ as FAQ Agent
    participant Booking as Booking Agent
    participant LLM as Azure OpenAI

    User->>CGS: "I want to book a haircut"
    CGS->>ARS: ProcessRequest

    ARS->>ARS: Load FAQ Agent (default)
    ARS->>LLM: Process with FAQ Agent
    LLM-->>ARS: "This is a booking request → handoff to Booking Agent"

    ARS->>ARS: Detect handoff intent
    ARS->>ARS: Load Booking Agent config
    ARS->>ARS: Transfer session context

    ARS->>LLM: Process with Booking Agent
    LLM-->>ARS: "Sure! What date works for you?"

    ARS->>ARS: Publish AgentHandoff event
    ARS-->>CGS: Response from Booking Agent
    CGS-->>User: "Sure! What date works for you?"
```

### Handoff Rules

- The LLM decides when to hand off based on the agent's system prompt and routing instructions.
- Session history is preserved across handoffs — the new agent sees the full conversation.
- Handoff metadata (from, to, reason) is logged for analytics and debugging.
- Circular handoffs are prevented by a configurable max handoff depth (default: 3).

---

## 9. Inter-Service Communication

### Synchronous (gRPC) — User Waiting

| From | To | RPC | Purpose |
|---|---|---|---|
| ChannelGateway | TenantService | `ValidateTenant` | Verify tenant is active |
| ChannelGateway | TenantService | `CheckQuota` | Pre-check cost quota |
| ChannelGateway | TenantService | `GetRateLimitConfig` | Get rate limit settings |
| ChannelGateway | AgentRuntime | `ProcessRequest` | Submit normalized request |
| AgentRuntime | AgentCatalog | `GetAgentConfig` | Load agent config |
| AgentRuntime | SkillRegistry | `GetSkillsByIds` | Load skill metadata |
| AgentRuntime | KnowledgeService | `SearchKnowledge` | RAG document search |
| AgentRuntime | TenantService | `RecordUsage` | Report actual cost |
| AgentRuntime | ToolExecution (P2) | `ExecuteTool` | Sandboxed tool execution |
| AgentRuntime | ModelGateway (P2) | `InvokeModel` | Centralized LLM access |

### Asynchronous (Service Bus) — Non-Blocking

| From | Topic | Events | To |
|---|---|---|---|
| ChannelGateway | `gateway-events` | `RequestReceived`, `RequestRejected` | Analytics |
| AgentRuntime | `runtime-events` | `ConversationStarted`, `MessageProcessed`, `ToolExecuted`, `AgentHandoff`, `ConversationEnded`, `ConversationAbandoned` | TranscriptWorker |

---

## 10. Data Ownership

| Service | Storage | Key Data |
|---|---|---|
| **ChannelGatewayService** | Redis only | Rate limit counters (no persistent DB) |
| **AgentRuntimeService** | Redis + SQL | Sessions (Redis), ConversationMessages (SQL), OutboxMessages (SQL) |
| **TranscriptWorker** | SQL | Transcripts, TranscriptMessages, TranscriptToolCalls, ConversationSummaries, AgentHandoffs, AnalyticsAggregates |
| **ToolExecutionService** (P2) | SQL + Redis | ExecutionLogs, CircuitBreakerState, secret cache |
| **ModelGatewayService** (P2) | SQL + Redis | ModelUsageLogs, ModelConfigurations, ModelFallbackChains, response cache |

---

## 11. Phase 2 Extensions

In Phase 1, AgentRuntimeService calls Azure OpenAI and external APIs directly. Phase 2 introduces two new services that slot into the existing flow without changing the architecture.

### Phase 1 vs Phase 2

```mermaid
flowchart LR
    subgraph "Phase 1 (Direct)"
        ARS1["AgentRuntime"] -->|"Direct HTTP"| LLM1["Azure OpenAI"]
        ARS1 -->|"Direct HTTP"| API1["External APIs"]
    end

    subgraph "Phase 2 (Gateway)"
        ARS2["AgentRuntime"] -->|"gRPC"| MGS["ModelGatewayService"]
        MGS -->|"HTTP"| LLM2["Azure OpenAI"]
        MGS -->|"Fallback"| LLM3["Fallback Model"]

        ARS2 -->|"gRPC"| TES["ToolExecutionService"]
        TES -->|"HTTP"| API2["External APIs"]
        TES -->|"Circuit Breaker"| API3["External APIs"]
    end
```

### What Phase 2 Adds

| Capability | Phase 1 (AgentRuntime direct) | Phase 2 (Dedicated services) |
|---|---|---|
| LLM fallback | None — single model | Automatic fallback chain |
| LLM cost tracking | Basic (in AgentRuntime) | Centralized with per-model pricing |
| LLM rate limiting | None | Per-tenant, per-model limits |
| Tool circuit breaker | None | Per-skill circuit breaker + bulkhead |
| Tool retry | Basic | Configurable retry with exponential backoff |
| Tool secret management | AgentRuntime reads Key Vault | Dedicated service with cached secrets |
| Tool execution logging | Minimal | Full execution log with input/output |

### Migration Path

1. Deploy ModelGatewayService alongside AgentRuntimeService.
2. Update AgentRuntimeService config to route LLM calls via ModelGatewayService gRPC.
3. Deploy ToolExecutionService.
4. Update AgentRuntimeService config to route tool calls via ToolExecutionService gRPC.
5. No changes to ChannelGatewayService, TranscriptWorker, or any admin service.

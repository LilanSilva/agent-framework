# SmartSphere.GenAgent.ChannelGatewayService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

ChannelGatewayService is a **gRPC client** — it does NOT expose gRPC endpoints. It consumes gRPC services from TenantService and AgentRuntimeService. This document defines the client-side contracts and usage patterns.

---

## gRPC Services Consumed

### 1. TenantService — `TenantGrpc`

**Proto package:** `smartsphere.genagent.tenant.v1`

```protobuf
service TenantGrpc {
  rpc ValidateTenant (ValidateTenantRequest) returns (ValidateTenantResponse);
  rpc CheckQuota (CheckQuotaRequest) returns (CheckQuotaResponse);
  rpc GetRateLimitConfig (GetRateLimitConfigRequest) returns (GetRateLimitConfigResponse);
}
```

#### ValidateTenant — Called on every incoming request

```protobuf
message ValidateTenantRequest {
  string tenant_id = 1;
}

message ValidateTenantResponse {
  bool is_valid = 1;
  bool is_active = 2;
  string tenant_name = 3;
  string reason = 4;
}
```

**Purpose:** First check in the pipeline — ensures the tenant exists and is active before any processing occurs.

**Caching:** Response cached in Redis for 15 minutes (`tenantcache:{tenantId}:valid`). Invalidated by `TenantUpdated` / `TenantDeactivated` events.

---

#### CheckQuota — Called after tenant validation

```protobuf
message CheckQuotaRequest {
  string tenant_id = 1;
  double estimated_cost = 2;
}

message CheckQuotaResponse {
  bool is_allowed = 1;
  double remaining_budget = 2;
  double monthly_limit = 3;
  double current_usage = 4;
  string denial_reason = 5;
}
```

**Purpose:** Check if the tenant has sufficient quota for the estimated request cost. If `is_allowed = false`, the gateway rejects with HTTP 429 and publishes a `RequestRejected` event.

**Performance:** TenantService uses Redis atomic counters for real-time usage lookup. Sub-millisecond response time.

---

#### GetRateLimitConfig — Called periodically and cached

```protobuf
message GetRateLimitConfigRequest {
  string tenant_id = 1;
}

message GetRateLimitConfigResponse {
  int32 requests_per_minute = 1;
  int32 requests_per_hour = 2;
  int32 concurrent_requests = 3;
  int32 max_tokens_per_request = 4;
}
```

**Purpose:** Retrieve per-tenant rate-limit configuration for the sliding-window rate limiter.

**Caching:** Response cached in Redis for 5 minutes (`tenantcache:{tenantId}:ratelimit`). Invalidated by `QuotaChanged` events.

---

### 2. AgentRuntimeService — `AgentRuntimeGrpc`

**Proto package:** `smartsphere.genagent.agentruntime.v1`

```protobuf
service AgentRuntimeGrpc {
  rpc ProcessRequest (ProcessRequestMessage) returns (ProcessResponseMessage);
  rpc ProcessRequestStream (ProcessRequestMessage) returns (stream ProcessResponseChunk);
}
```

#### ProcessRequest — Synchronous request/response

```protobuf
message ProcessRequestMessage {
  string tenant_id = 1;
  string channel_type = 2;           // "twilio-voice", "twilio-sms", "whatsapp", "webchat"
  string sender_identifier = 3;      // phone number, user ID, etc.
  string session_id = 4;             // empty for new sessions
  string content = 5;                // normalized message text
  string correlation_id = 6;
  map<string, string> metadata = 7;  // channel-specific metadata
}

message ProcessResponseMessage {
  string session_id = 1;
  string content = 2;                // agent response text
  string agent_id = 3;
  bool session_ended = 4;
  map<string, string> metadata = 5;  // e.g., suggested actions, quick replies
}
```

**Purpose:** Send a normalized channel request to AgentRuntimeService for agent processing. Used for all synchronous channel interactions (SMS, WhatsApp, web chat).

**Timeout:** 120 seconds (LLM inference can be slow for complex multi-turn conversations).

---

#### ProcessRequestStream — Server-side streaming for real-time channels

```protobuf
message ProcessResponseChunk {
  string session_id = 1;
  string content_delta = 2;          // incremental text chunk
  bool is_final = 3;
  string agent_id = 4;
  map<string, string> metadata = 5;
}
```

**Purpose:** Stream agent response tokens in real-time. Used for web chat (SSE to browser) and potentially voice channels (text-to-speech streaming).

**Timeout:** 300 seconds total stream timeout.

---

## Client Registration in DI

```csharp
// Program.cs — gRPC client registration
builder.Services.AddGrpcClient<TenantGrpc.TenantGrpcClient>(options =>
{
    options.Address = new Uri(builder.Configuration["GrpcClients:TenantService"]!);
})
.AddCallCredentials(ServiceAuthCallCredentials.Create(builder.Configuration))
.AddStandardResilienceHandler(options =>
{
    options.Retry.MaxRetryAttempts = 3;
    options.Retry.Delay = TimeSpan.FromMilliseconds(500);
    options.CircuitBreaker.FailureRatio = 0.5;
    options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
    options.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(30);
    options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(5);
});

builder.Services.AddGrpcClient<AgentRuntimeGrpc.AgentRuntimeGrpcClient>(options =>
{
    options.Address = new Uri(builder.Configuration["GrpcClients:AgentRuntimeService"]!);
})
.AddCallCredentials(ServiceAuthCallCredentials.Create(builder.Configuration))
.AddStandardResilienceHandler(options =>
{
    options.Retry.MaxRetryAttempts = 2;
    options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(120);
    options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(300);
});
```

---

## Client Wrapper Interfaces

```csharp
public interface ITenantServiceClient
{
    Task<ValidateTenantResponse> ValidateTenantAsync(Guid tenantId, string correlationId, CancellationToken ct = default);
    Task<CheckQuotaResponse> CheckQuotaAsync(Guid tenantId, decimal estimatedCost, string correlationId, CancellationToken ct = default);
    Task<GetRateLimitConfigResponse> GetRateLimitConfigAsync(Guid tenantId, string correlationId, CancellationToken ct = default);
}

public interface IAgentRuntimeClient
{
    Task<ProcessResponseMessage> ProcessRequestAsync(ChannelRequest request, string correlationId, CancellationToken ct = default);
    IAsyncEnumerable<ProcessResponseChunk> ProcessRequestStreamAsync(ChannelRequest request, string correlationId, CancellationToken ct = default);
}
```

---

## gRPC Metadata (Headers Sent)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | `ChannelGatewayService` | Recommended |
| `x-channel-type` | Channel type (for downstream logging) | Recommended |

---

## Error Handling

| gRPC Status Code | Action |
|---|---|
| `OK` | Process response normally |
| `NOT_FOUND` | Tenant not found — return 403 to channel |
| `RESOURCE_EXHAUSTED` | Quota exceeded — return 429 to channel |
| `UNAVAILABLE` | Downstream service down — return 502 to channel, open circuit breaker |
| `DEADLINE_EXCEEDED` | Call timed out — return 504 to channel |
| `PERMISSION_DENIED` | Invalid API key — log critical error, return 500 |
| `INTERNAL` | Unexpected error — return 500 to channel |

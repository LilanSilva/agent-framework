# SmartSphere.GenAgent.TenantService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The gRPC API is consumed by **runtime services** (ChannelGatewayService, AgentRuntimeService) for tenant validation, quota enforcement, usage recording, and context resolution. All gRPC calls are authenticated via mTLS + API key metadata.

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.tenant.v1;

option csharp_namespace = "SmartSphere.GenAgent.TenantService.Contracts.Grpc";

service TenantGrpc {
  // Called by ChannelGatewayService before processing any request
  rpc ValidateTenant (ValidateTenantRequest) returns (ValidateTenantResponse);

  // Called by ChannelGatewayService to check if tenant has remaining quota
  rpc CheckQuota (CheckQuotaRequest) returns (CheckQuotaResponse);

  // Called by AgentRuntimeService after a request completes to record cost
  rpc RecordUsage (RecordUsageRequest) returns (RecordUsageResponse);

  // Called by ChannelGatewayService to get rate-limit config
  rpc GetRateLimitConfig (GetRateLimitConfigRequest) returns (GetRateLimitConfigResponse);

  // Called by any runtime service needing tenant context
  rpc GetTenantContext (GetTenantContextRequest) returns (GetTenantContextResponse);
}
```

---

## Messages

### ValidateTenant

```protobuf
message ValidateTenantRequest {
  string tenant_id = 1;
}

message ValidateTenantResponse {
  bool is_valid = 1;
  bool is_active = 2;
  string tenant_name = 3;
  string reason = 4; // populated if invalid/inactive
}
```

**Called by:** ChannelGatewayService — first check before any request enters the runtime pipeline.

**Caching:** Response cached in Redis for 15 minutes. Invalidated on `TenantUpdated` / `TenantDeactivated` events.

---

### CheckQuota

```protobuf
message CheckQuotaRequest {
  string tenant_id = 1;
  double estimated_cost = 2; // estimated cost for this request
}

message CheckQuotaResponse {
  bool is_allowed = 1;
  double remaining_budget = 2;
  double monthly_limit = 3;
  double current_usage = 4;
  string denial_reason = 5;
}
```

**Called by:** ChannelGatewayService — checked before routing to AgentRuntime. If `is_allowed = false`, the gateway returns HTTP 429 and triggers quota exceeded email.

**Performance:** Uses Redis atomic counter for current usage lookup. Sub-millisecond response.

---

### RecordUsage

```protobuf
message RecordUsageRequest {
  string tenant_id = 1;
  string agent_id = 2;
  string skill_id = 3;
  string correlation_id = 4;
  double cost = 5;
  int32 input_tokens = 6;
  int32 output_tokens = 7;
  string model_name = 8;
}

message RecordUsageResponse {
  bool quota_exceeded = 1;
  double remaining_budget = 2;
}
```

**Called by:** AgentRuntimeService — after a request completes, records the total cost.

**Implementation:** Atomically increments Redis usage counter AND writes a `UsageRecord` to SQL. Returns whether the quota is now exceeded (so the runtime can flag it).

---

### GetRateLimitConfig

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

**Called by:** ChannelGatewayService — to configure per-tenant rate limiting.

**Caching:** Response cached in Redis for 5 minutes. Invalidated on `QuotaChanged` events.

---

### GetTenantContext

```protobuf
message GetTenantContextRequest {
  string tenant_id = 1;
}

message GetTenantContextResponse {
  string tenant_id = 1;
  string tenant_name = 2;
  string tier = 3;
  bool is_active = 4;
  map<string, string> settings = 5;
}
```

**Called by:** AgentRuntimeService — to resolve tenant-scoped settings for agent execution.

**Caching:** Response cached in Redis for 15 minutes. Invalidated on `TenantUpdated` events.

---

## gRPC Error Codes

| Scenario | gRPC Status Code |
|---|---|
| Tenant not found | `NOT_FOUND` |
| Invalid API key / unauthorized | `PERMISSION_DENIED` |
| Quota exceeded | `RESOURCE_EXHAUSTED` |
| TenantService DB down | `UNAVAILABLE` |
| Unexpected server error | `INTERNAL` |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | Name of the calling service | Recommended |

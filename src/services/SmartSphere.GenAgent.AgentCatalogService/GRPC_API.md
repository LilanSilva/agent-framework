# SmartSphere.GenAgent.AgentCatalogService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The gRPC API is consumed by **AgentRuntimeService** to fetch published agent configurations, skill assignments, and tenant-scoped agent lists at runtime. All gRPC calls are authenticated via mTLS + API key metadata.

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.agentcatalog.v1;

option csharp_namespace = "SmartSphere.GenAgent.AgentCatalogService.Contracts.Grpc";

service AgentCatalogGrpc {
  // Called by AgentRuntimeService to fetch the full published configuration for an agent
  rpc GetAgentConfig (GetAgentConfigRequest) returns (GetAgentConfigResponse);

  // Called by AgentRuntimeService to list all published agents for a tenant
  rpc ListAgentsByTenant (ListAgentsByTenantRequest) returns (ListAgentsByTenantResponse);

  // Called by AgentRuntimeService to fetch skill IDs and priorities for an agent
  rpc GetAgentSkills (GetAgentSkillsRequest) returns (GetAgentSkillsResponse);
}
```

---

## Messages

### GetAgentConfig

```protobuf
message GetAgentConfigRequest {
  string tenant_id = 1;
  string agent_id = 2;
}

message GetAgentConfigResponse {
  string agent_id = 1;
  string tenant_id = 2;
  string agent_name = 3;
  string system_prompt = 4;
  string model_name = 5;
  double temperature = 6;
  int32 max_tokens = 7;
  int32 version_number = 8;
  string status = 9;
  repeated AgentSkillItem skills = 10;
  map<string, string> configuration = 11; // extended config key-value pairs
}

message AgentSkillItem {
  string skill_id = 1;
  int32 priority = 2;
}
```

**Called by:** AgentRuntimeService — to load the full agent configuration before executing an agent invocation. The response includes the system prompt, model settings, and ordered skill list.

**Caching:** Response cached in Redis for 10 minutes. Invalidated on `AgentUpdated`, `AgentPublished`, or `AgentSkillsChanged` events.

**Validation:**
- `tenant_id` must match the agent's `TenantId` — prevents cross-tenant access.
- Agent must have `Status = Published` — returns `FAILED_PRECONDITION` if Draft or Archived.

---

### ListAgentsByTenant

```protobuf
message ListAgentsByTenantRequest {
  string tenant_id = 1;
  bool published_only = 2; // default true — only return published agents
}

message ListAgentsByTenantResponse {
  repeated AgentSummary agents = 1;
}

message AgentSummary {
  string agent_id = 1;
  string agent_name = 2;
  string model_name = 3;
  string status = 4;
  int32 version_number = 5;
  int32 skill_count = 6;
}
```

**Called by:** AgentRuntimeService — to discover which agents are available for a tenant. ChannelGatewayService may also use this to validate agent availability before routing.

**Caching:** Response cached in Redis for 10 minutes. Invalidated on `AgentPublished` or `AgentArchived` events for the tenant.

**Performance:** Returns summary data only (no system prompts). For full config, call `GetAgentConfig`.

---

### GetAgentSkills

```protobuf
message GetAgentSkillsRequest {
  string agent_id = 1;
}

message GetAgentSkillsResponse {
  string agent_id = 1;
  repeated AgentSkillDetail skills = 2;
}

message AgentSkillDetail {
  string skill_id = 1;
  int32 priority = 2;
  string added_at = 3; // ISO 8601
}
```

**Called by:** AgentRuntimeService — to resolve the ordered list of skills for an agent. The runtime then calls SkillRegistryService to fetch full skill metadata for each skill ID.

**Caching:** Response cached in Redis for 10 minutes. Invalidated on `AgentSkillsChanged` events.

**Note:** Skills are returned ordered by `Priority` ascending (lower number = higher priority).

---

## gRPC Error Codes

| Scenario | gRPC Status Code |
|---|---|
| Agent not found | `NOT_FOUND` |
| Agent not published (Draft or Archived) | `FAILED_PRECONDITION` |
| Tenant ID mismatch (cross-tenant access attempt) | `PERMISSION_DENIED` |
| Invalid API key / unauthorized | `PERMISSION_DENIED` |
| AgentCatalogService DB down | `UNAVAILABLE` |
| Unexpected server error | `INTERNAL` |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | Name of the calling service | Recommended |

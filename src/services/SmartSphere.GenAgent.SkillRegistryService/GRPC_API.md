# SmartSphere.GenAgent.SkillRegistryService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The gRPC API is consumed by **AgentRuntimeService** to fetch skill metadata, API schemas, connection secret references, and parameters at runtime. It also supports batch fetching for agent executions that use multiple skills. All gRPC calls are authenticated via mTLS + API key metadata.

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.skillregistry.v1;

option csharp_namespace = "SmartSphere.GenAgent.SkillRegistryService.Contracts.Grpc";

service SkillRegistryGrpc {
  // Called by AgentRuntimeService to fetch full metadata for a single skill
  rpc GetSkillMetadata (GetSkillMetadataRequest) returns (GetSkillMetadataResponse);

  // Called by AgentRuntimeService to batch-fetch metadata for multiple skills (used during agent execution)
  rpc GetSkillsByIds (GetSkillsByIdsRequest) returns (GetSkillsByIdsResponse);

  // Called by AgentRuntimeService or AgentCatalogService to verify a skill is still active and available
  rpc ValidateSkillAvailability (ValidateSkillAvailabilityRequest) returns (ValidateSkillAvailabilityResponse);
}
```

---

## Messages

### GetSkillMetadata

```protobuf
message GetSkillMetadataRequest {
  string skill_id = 1;
}

message GetSkillMetadataResponse {
  string skill_id = 1;
  string tenant_id = 2;              // empty string if global skill
  string skill_name = 3;
  string description = 4;
  string skill_type = 5;             // API, Function, Composite
  string api_schema_json = 6;        // OpenAPI spec or custom schema
  string connection_secret_name = 7; // Key Vault secret name for API credentials
  bool is_active = 8;
  int32 version = 9;
  repeated SkillParameterItem parameters = 10;
  map<string, string> configuration = 11; // extended config key-value pairs
}

message SkillParameterItem {
  string parameter_id = 1;
  string name = 2;
  string type = 3;                   // String, Int, Bool, Float, DateTime, Json
  bool is_required = 4;
  string description = 5;
  string default_value = 6;
  int32 sort_order = 7;
}
```

**Called by:** AgentRuntimeService — to load the full skill definition before invoking it. The response includes the API schema, Key Vault secret name (for credential resolution), and typed parameters.

**Caching:** Response cached in Redis for 10 minutes. Invalidated on `SkillUpdated`, `SkillDeactivated`, or `SkillVersionPublished` events.

**Note:** The `connection_secret_name` is the Key Vault secret **name**, not the secret value. AgentRuntimeService resolves the actual secret from Key Vault at invocation time.

---

### GetSkillsByIds

```protobuf
message GetSkillsByIdsRequest {
  repeated string skill_ids = 1;     // batch of skill IDs to fetch
}

message GetSkillsByIdsResponse {
  repeated SkillMetadataItem skills = 1;
  repeated string not_found_ids = 2; // IDs that were not found or inactive
}

message SkillMetadataItem {
  string skill_id = 1;
  string tenant_id = 2;
  string skill_name = 3;
  string description = 4;
  string skill_type = 5;
  string api_schema_json = 6;
  string connection_secret_name = 7;
  bool is_active = 8;
  int32 version = 9;
  repeated SkillParameterItem parameters = 10;
}
```

**Called by:** AgentRuntimeService — when executing an agent with multiple assigned skills. Instead of N individual calls, this endpoint fetches all required skills in a single round-trip.

**Caching:** Response cached in Redis for 10 minutes. Cache key is a hash of the sorted skill IDs. Invalidated when any referenced skill is updated or deactivated.

**Performance:** Executes a single SQL query with `WHERE Id IN (...)`. Returns `not_found_ids` for any IDs that don't exist or are inactive, allowing the caller to handle gracefully.

**Limit:** Maximum 50 skill IDs per batch request. Returns `INVALID_ARGUMENT` if exceeded.

---

### ValidateSkillAvailability

```protobuf
message ValidateSkillAvailabilityRequest {
  string skill_id = 1;
}

message ValidateSkillAvailabilityResponse {
  bool is_available = 1;
  bool is_active = 2;
  string skill_name = 3;
  string reason = 4;                 // populated if unavailable
}
```

**Called by:** AgentRuntimeService — pre-flight check before invoking a skill. Also called by AgentCatalogService when assigning skills to an agent.

**Caching:** Response cached in Redis for 5 minutes. Invalidated on `SkillDeactivated` or `SkillUpdated` events.

**Use cases:**
- AgentRuntimeService checks skill availability before execution to fail fast.
- AgentCatalogService validates skill IDs during skill assignment to an agent.

---

## gRPC Error Codes

| Scenario | gRPC Status Code |
|---|---|
| Skill not found | `NOT_FOUND` |
| Skill is deactivated | `FAILED_PRECONDITION` |
| Invalid API key / unauthorized | `PERMISSION_DENIED` |
| Invalid argument (e.g., > 50 IDs in batch) | `INVALID_ARGUMENT` |
| SkillRegistryService DB down | `UNAVAILABLE` |
| Unexpected server error | `INTERNAL` |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | Name of the calling service | Recommended |

# SmartSphere.GenAgent.ToolExecutionService — GRPC_API.md

> **Phase 2 Service** — Proto definitions designed now for future implementation.

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The ToolExecutionService exposes a gRPC API consumed exclusively by **AgentRuntimeService**. It provides synchronous tool execution with built-in resilience (retry, circuit breaker, timeout).

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.toolexecution.v1;

option csharp_namespace = "SmartSphere.GenAgent.ToolExecutionService.Contracts.Grpc";

service ToolExecutionGrpc {
  // Execute a single tool call
  rpc ExecuteTool (ExecuteToolRequest) returns (ExecuteToolResponse);

  // Execute multiple tool calls in parallel (when LLM returns parallel tool calls)
  rpc BatchExecuteTools (BatchExecuteToolsRequest) returns (BatchExecuteToolsResponse);

  // Check the health/availability of a specific skill's external API
  rpc CheckSkillHealth (CheckSkillHealthRequest) returns (CheckSkillHealthResponse);
}
```

---

## Messages

### ExecuteTool

```protobuf
message ExecuteToolRequest {
  string tenant_id = 1;
  string correlation_id = 2;
  string session_id = 3;
  string agent_id = 4;
  string skill_id = 5;
  string function_name = 6;           // Specific function within the skill
  string input_json = 7;              // Tool input parameters as JSON
  int32 timeout_seconds = 8;          // Override default timeout (0 = use default)
}

message ExecuteToolResponse {
  string skill_id = 1;
  string function_name = 2;
  bool success = 3;
  string output_json = 4;             // Tool output as JSON (sanitized)
  string error_message = 5;           // Populated on failure
  string error_type = 6;              // Timeout, CircuitBreakerOpen, ValidationFailed, ExternalApiError, etc.
  int64 duration_ms = 7;
  double cost = 8;                    // Execution cost for this tool call
  int32 retry_count = 9;              // Number of retries attempted
  int32 http_status_code = 10;        // External API HTTP status (0 if not applicable)
}
```

**Called by:** AgentRuntimeService — when the LLM returns a function_call / tool_use.

**Deadlines:** Respects the deadline propagated from the original request. If `timeout_seconds` is provided, uses the minimum of the propagated deadline and the specified timeout.

---

### BatchExecuteTools

```protobuf
message BatchExecuteToolsRequest {
  string tenant_id = 1;
  string correlation_id = 2;
  string session_id = 3;
  string agent_id = 4;
  repeated ToolCall tool_calls = 5;
}

message ToolCall {
  string call_id = 1;                 // Unique ID for this tool call (for matching responses)
  string skill_id = 2;
  string function_name = 3;
  string input_json = 4;
  int32 timeout_seconds = 5;
}

message BatchExecuteToolsResponse {
  repeated ToolCallResult results = 1;
  double total_cost = 2;
  int64 total_duration_ms = 3;
}

message ToolCallResult {
  string call_id = 1;                 // Matches the request's call_id
  string skill_id = 2;
  string function_name = 3;
  bool success = 4;
  string output_json = 5;
  string error_message = 6;
  string error_type = 7;
  int64 duration_ms = 8;
  double cost = 9;
  int32 retry_count = 10;
  int32 http_status_code = 11;
}
```

**Called by:** AgentRuntimeService — when the LLM returns multiple parallel tool calls in a single response.

**Execution:** All tool calls in a batch are executed concurrently (using `Task.WhenAll`). Each call has independent timeout, retry, and circuit breaker policies.

---

### CheckSkillHealth

```protobuf
message CheckSkillHealthRequest {
  string skill_id = 1;
}

message CheckSkillHealthResponse {
  string skill_id = 1;
  bool is_healthy = 2;
  string circuit_breaker_state = 3;   // Closed, Open, HalfOpen
  int64 last_success_ms_ago = 4;      // Milliseconds since last successful execution
  int64 last_failure_ms_ago = 5;      // Milliseconds since last failure
  int32 consecutive_failures = 6;
  string message = 7;                 // Human-readable status
}
```

**Called by:** AgentRuntimeService — to check if a skill is available before attempting execution (optional pre-check).

---

## gRPC Error Codes

| Scenario | gRPC Status Code | Details |
|---|---|---|
| Input validation failed | `INVALID_ARGUMENT` | Schema validation errors in details |
| Skill not found | `NOT_FOUND` | Skill ID doesn't exist or is inactive |
| Rate limit exceeded | `RESOURCE_EXHAUSTED` | Per-skill rate limit hit |
| Circuit breaker open | `UNAVAILABLE` | External API has too many consecutive failures |
| External API timeout | `DEADLINE_EXCEEDED` | Timeout after all retries |
| External API error (4xx) | `FAILED_PRECONDITION` | External API returned client error |
| External API error (5xx) | `UNAVAILABLE` | External API returned server error after retries |
| Key Vault failure | `INTERNAL` | Could not retrieve API key |
| Unexpected error | `INTERNAL` | Unhandled exception |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | `AgentRuntimeService` | Recommended |
| `x-tenant-id` | Tenant ID for logging context | Recommended |

---

## Performance Characteristics

| Metric | Target |
|---|---|
| `ExecuteTool` P50 latency | < 500ms (depends on external API) |
| `ExecuteTool` P99 latency | < 5s |
| `BatchExecuteTools` P50 latency | < 1s (parallel execution) |
| Max concurrent executions per instance | 100 |
| Circuit breaker break duration | 60s (configurable per skill) |

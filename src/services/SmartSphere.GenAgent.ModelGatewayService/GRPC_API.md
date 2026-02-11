# SmartSphere.GenAgent.ModelGatewayService — GRPC_API.md

> **Phase 2 Service** — Proto definitions designed now for future implementation.

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The ModelGatewayService exposes a gRPC API consumed exclusively by **AgentRuntimeService** for all LLM interactions. It provides synchronous and streaming model invocations with built-in routing, fallback, rate limiting, and cost calculation.

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.modelgateway.v1;

option csharp_namespace = "SmartSphere.GenAgent.ModelGatewayService.Contracts.Grpc";

service ModelGatewayGrpc {
  // Synchronous model invocation — returns full response
  rpc InvokeModel (InvokeModelRequest) returns (InvokeModelResponse);

  // Streaming model invocation — returns response chunks as they arrive
  rpc InvokeModelStream (InvokeModelRequest) returns (stream InvokeModelChunk);

  // Get available model information and pricing
  rpc GetModelInfo (GetModelInfoRequest) returns (GetModelInfoResponse);

  // Get current usage/rate limit status for a tenant + model
  rpc GetUsageStatus (GetUsageStatusRequest) returns (GetUsageStatusResponse);
}
```

---

## Messages

### InvokeModel / InvokeModelStream

```protobuf
message InvokeModelRequest {
  string tenant_id = 1;
  string correlation_id = 2;
  string session_id = 3;
  string agent_id = 4;

  // Model selection
  string model_name = 5;             // e.g., "gpt-4o", "gpt-4o-mini" (empty = use default)

  // Conversation messages
  repeated ChatMessage messages = 6;

  // Tool definitions (for function calling)
  repeated ToolDefinition tools = 7;
  string tool_choice = 8;            // "auto", "none", "required", or specific tool name

  // Generation parameters
  double temperature = 9;            // 0.0 - 2.0 (default 0.7)
  int32 max_tokens = 10;             // Max output tokens (default from model config)
  double top_p = 11;                 // 0.0 - 1.0 (default 1.0)
  double frequency_penalty = 12;     // -2.0 to 2.0
  double presence_penalty = 13;      // -2.0 to 2.0
  repeated string stop = 14;         // Stop sequences

  // Options
  bool enable_cache = 15;            // Whether to use/store response cache (default false)
}

message ChatMessage {
  string role = 1;                   // system, user, assistant, tool
  string content = 2;               // Text content
  string name = 3;                  // Function name (for tool role)
  string tool_call_id = 4;         // Tool call ID (for tool role responses)
  repeated ToolCallRequest tool_calls = 5; // Tool calls in assistant messages
}

message ToolDefinition {
  string name = 1;                  // Function name
  string description = 2;          // Function description for LLM
  string parameters_json = 3;     // JSON Schema of function parameters
}

message ToolCallRequest {
  string id = 1;                    // Tool call ID
  string name = 2;                  // Function name
  string arguments_json = 3;       // Function arguments as JSON
}
```

### InvokeModelResponse (Synchronous)

```protobuf
message InvokeModelResponse {
  // Response content
  string content = 1;               // Assistant's response text
  repeated ToolCallRequest tool_calls = 2; // Tool calls requested by the model

  // Model metadata
  string model_name = 3;            // Actual model used (may differ from request if fallback)
  string finish_reason = 4;         // stop, max_tokens, content_filter, tool_calls

  // Cost breakdown
  CostBreakdown cost = 5;

  // Performance
  int64 duration_ms = 6;
  bool is_cache_hit = 7;
  bool is_fallback = 8;
  string fallback_from_model = 9;   // If fallback, which model failed
}

message CostBreakdown {
  int32 input_tokens = 1;
  int32 output_tokens = 2;
  int32 total_tokens = 3;
  double input_cost = 4;
  double output_cost = 5;
  double total_cost = 6;
  string model_name = 7;
}
```

### InvokeModelChunk (Streaming)

```protobuf
message InvokeModelChunk {
  oneof chunk_type {
    string text_delta = 1;          // Incremental text from model
    ToolCallDelta tool_call_delta = 2; // Incremental tool call data
    StreamMetadata metadata = 3;    // Final chunk with cost and metadata
  }
}

message ToolCallDelta {
  string id = 1;                    // Tool call ID
  string name = 2;                  // Function name (sent in first delta for this call)
  string arguments_delta = 3;      // Incremental JSON arguments
}

message StreamMetadata {
  string content = 1;               // Full response text assembled from deltas
  repeated ToolCallRequest tool_calls = 2;
  string model_name = 3;
  string finish_reason = 4;
  CostBreakdown cost = 5;
  int64 duration_ms = 6;
  int64 time_to_first_token_ms = 7;
  bool is_fallback = 8;
  string fallback_from_model = 9;
}
```

### GetModelInfo

```protobuf
message GetModelInfoRequest {
  string model_name = 1;            // Specific model, or empty for all
}

message GetModelInfoResponse {
  repeated ModelInfo models = 1;
}

message ModelInfo {
  string model_name = 1;
  string provider = 2;
  int32 max_context_tokens = 3;
  int32 max_output_tokens = 4;
  double input_price_per_1k_tokens = 5;
  double output_price_per_1k_tokens = 6;
  bool supports_streaming = 7;
  bool supports_tool_calls = 8;
  bool supports_vision = 9;
  bool is_available = 10;           // Based on circuit breaker state
}
```

### GetUsageStatus

```protobuf
message GetUsageStatusRequest {
  string tenant_id = 1;
  string model_name = 2;            // Optional — empty for aggregate
}

message GetUsageStatusResponse {
  int32 requests_this_minute = 1;
  int32 requests_per_minute_limit = 2;
  int32 tokens_this_minute = 3;
  int32 tokens_per_minute_limit = 4;
  double cost_today = 5;
  double cost_this_month = 6;
}
```

---

## gRPC Error Codes

| Scenario | gRPC Status Code | Details |
|---|---|---|
| Invalid model name | `INVALID_ARGUMENT` | Model not found in configuration |
| Empty messages array | `INVALID_ARGUMENT` | At least one message required |
| Context length exceeded | `INVALID_ARGUMENT` | Total tokens exceed model's max context |
| Tenant rate limit (RPM) | `RESOURCE_EXHAUSTED` | Per-tenant requests-per-minute exceeded |
| Tenant rate limit (TPM) | `RESOURCE_EXHAUSTED` | Per-tenant tokens-per-minute exceeded |
| Model rate limit (429) | `RESOURCE_EXHAUSTED` | Azure OpenAI deployment TPM exhausted |
| Content filter triggered | `PERMISSION_DENIED` | Azure OpenAI content policy violation |
| Model unavailable (503) | `UNAVAILABLE` | After retries and all fallbacks exhausted |
| All models failed | `UNAVAILABLE` | No healthy model available |
| Key Vault failure | `INTERNAL` | Cannot retrieve API key |
| Request timeout | `DEADLINE_EXCEEDED` | Processing exceeded gRPC deadline |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | `AgentRuntimeService` | Recommended |
| `x-tenant-id` | Tenant ID for rate limiting context | Recommended |

---

## Performance Targets

| Metric | Target |
|---|---|
| `InvokeModel` P50 latency | < 2s (model-dependent) |
| `InvokeModel` P99 latency | < 10s |
| `InvokeModelStream` time to first token | < 500ms |
| Cache hit response time | < 10ms |
| Max concurrent invocations per instance | 200 |
| Fallback trigger → recovery | < 100ms overhead |

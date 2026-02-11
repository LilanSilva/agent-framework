# SmartSphere.GenAgent.AgentRuntimeService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The AgentRuntimeService exposes a gRPC API consumed by **ChannelGatewayService** for processing user requests. It also acts as a gRPC **client** calling TenantService, AgentCatalogService, SkillRegistryService, and KnowledgeService.

---

## gRPC Service Definition (Server — exposed to ChannelGatewayService)

```protobuf
syntax = "proto3";

package smartsphere.genagent.runtime.v1;

option csharp_namespace = "SmartSphere.GenAgent.AgentRuntimeService.Contracts.Grpc";

service AgentRuntimeGrpc {
  // Synchronous request-response: process a single user message
  rpc ProcessRequest (ProcessRequestMessage) returns (ProcessResponseMessage);

  // Server-streaming: process request with streaming response (for real-time typing)
  rpc ProcessRequestStream (ProcessRequestMessage) returns (stream ProcessResponseChunk);

  // Get current session state
  rpc GetSession (GetSessionRequest) returns (GetSessionResponse);

  // Explicitly end a conversation session
  rpc EndSession (EndSessionRequest) returns (EndSessionResponse);
}
```

---

## Messages

### ProcessRequest / ProcessRequestStream

```protobuf
message ProcessRequestMessage {
  string tenant_id = 1;
  string channel = 2;              // WebChat, Phone, WhatsApp, SMS
  string external_user_id = 3;     // Channel-specific user identifier
  string session_id = 4;           // Empty for new conversation, existing ID for continuation
  string agent_id = 5;             // Target agent (optional — can auto-resolve from tenant config)
  string user_message = 6;         // The user's input text
  string correlation_id = 7;       // Distributed tracing ID from ChannelGateway
  map<string, string> metadata = 8; // Channel-specific metadata (e.g., caller number, WhatsApp profile)
}

message ProcessResponseMessage {
  string session_id = 1;           // Session ID (new or existing)
  string agent_id = 2;             // Agent that handled the request
  string agent_name = 3;
  string response_text = 4;        // Agent's full response text
  repeated ToolCallResult tool_calls = 5;  // Tool calls made during processing
  CostBreakdown cost = 6;          // Cost details for this request
  bool session_ended = 7;          // Whether the agent ended the conversation
  string end_reason = 8;           // If ended: reason (e.g., "resolved", "handoff", "error")
  string handoff_agent_id = 9;     // If handing off to another agent
}

// Used for streaming responses
message ProcessResponseChunk {
  string session_id = 1;
  oneof chunk_type {
    string text_delta = 2;         // Incremental text chunk from LLM
    ToolCallResult tool_call = 3;  // Tool call completed during streaming
    CostBreakdown final_cost = 4;  // Sent as the last chunk with total cost
    StreamComplete complete = 5;   // Final signal with full metadata
  }
}

message StreamComplete {
  string full_response_text = 1;
  string agent_id = 2;
  string agent_name = 3;
  bool session_ended = 4;
  string end_reason = 5;
  string handoff_agent_id = 6;
}
```

### Supporting Messages

```protobuf
message ToolCallResult {
  string skill_id = 1;
  string skill_name = 2;
  string function_name = 3;
  string input_json = 4;           // Sanitized input (no secrets)
  string output_json = 5;          // Tool response
  bool success = 6;
  string error_message = 7;
  int64 duration_ms = 8;
  double cost = 9;
}

message CostBreakdown {
  double model_cost = 1;           // LLM token cost
  double tool_cost = 2;            // Total tool execution cost
  double total_cost = 3;
  int32 input_tokens = 4;
  int32 output_tokens = 5;
  string model_name = 6;
  int32 tool_call_count = 7;
}
```

### GetSession

```protobuf
message GetSessionRequest {
  string session_id = 1;
  string tenant_id = 2;
}

message GetSessionResponse {
  string session_id = 1;
  string tenant_id = 2;
  string agent_id = 3;
  string agent_name = 4;
  string channel = 5;
  string status = 6;               // Active, Ended, Abandoned
  int32 message_count = 7;
  double total_cost = 8;
  string created_at = 9;           // ISO 8601
  string last_activity_at = 10;
  repeated ConversationMessage messages = 11;
}

message ConversationMessage {
  string role = 1;                 // user, assistant, system, tool
  string content = 2;
  string timestamp = 3;
  string agent_id = 4;            // Which agent generated this message
}
```

### EndSession

```protobuf
message EndSessionRequest {
  string session_id = 1;
  string tenant_id = 2;
  string reason = 3;              // UserEnded, Timeout, AdminForce
}

message EndSessionResponse {
  bool success = 1;
  double total_cost = 2;
  int32 total_messages = 3;
}
```

---

## gRPC Error Codes

| Scenario | gRPC Status Code | Details |
|---|---|---|
| Tenant not found / inactive | `FAILED_PRECONDITION` | Tenant validation failed |
| Agent not found / not published | `NOT_FOUND` | Agent config could not be loaded |
| Session not found | `NOT_FOUND` | Session ID does not exist |
| Quota exceeded | `RESOURCE_EXHAUSTED` | Tenant has exceeded cost quota |
| LLM call failed | `UNAVAILABLE` | Azure OpenAI returned an error |
| Tool execution failed | `INTERNAL` | Tool call returned an error (details in response) |
| Request timeout | `DEADLINE_EXCEEDED` | Processing exceeded deadline |
| Invalid request | `INVALID_ARGUMENT` | Missing required fields |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key (from ChannelGateway) | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | `ChannelGatewayService` | Recommended |
| `x-tenant-id` | Tenant ID (redundant with message, for interceptor use) | Recommended |

---

## gRPC Services Called (Client Side)

AgentRuntimeService is also a gRPC **client** to these services:

| Target Service | RPC | Purpose |
|---|---|---|
| TenantService | `GetTenantContext` | Resolve tenant settings for agent execution |
| TenantService | `RecordUsage` | Report request cost after completion |
| AgentCatalogService | `GetAgentConfig` | Load published agent configuration |
| AgentCatalogService | `GetAgentSkills` | Load skills assigned to an agent |
| SkillRegistryService | `GetSkillsByIds` | Load skill metadata + connection info |
| KnowledgeService | `SearchKnowledge` | RAG search for relevant document chunks |
| ToolExecutionService | `ExecuteTool` | (Phase 2) Sandboxed tool execution |
| ModelGatewayService | `InvokeModel` | (Phase 2) Centralized LLM invocation |

### Client Configuration

```csharp
// All gRPC clients are registered with retry policies and deadlines via Platform.gRPC
builder.Services.AddPlatformGrpcClient<TenantGrpc.TenantGrpcClient>(
    configuration["GrpcEndpoints:TenantService"]!);
builder.Services.AddPlatformGrpcClient<AgentCatalogGrpc.AgentCatalogGrpcClient>(
    configuration["GrpcEndpoints:AgentCatalogService"]!);
builder.Services.AddPlatformGrpcClient<SkillRegistryGrpc.SkillRegistryGrpcClient>(
    configuration["GrpcEndpoints:SkillRegistryService"]!);
builder.Services.AddPlatformGrpcClient<KnowledgeGrpc.KnowledgeGrpcClient>(
    configuration["GrpcEndpoints:KnowledgeService"]!);
```

---

## Performance Notes

- **ProcessRequest** has a default deadline of 30 seconds. Configurable per agent.
- **ProcessRequestStream** has a default deadline of 60 seconds for long-running multi-turn tool sequences.
- **Response compression** is enabled for `GetSession` (can return large message history).
- **Connection pooling**: gRPC uses HTTP/2 multiplexing. A single channel handles multiple concurrent RPCs.

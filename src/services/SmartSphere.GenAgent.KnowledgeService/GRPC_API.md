# SmartSphere.GenAgent.KnowledgeService — GRPC_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The gRPC API is consumed by **AgentRuntimeService** for semantic search during agent execution and for retrieving document context. All gRPC calls are authenticated via mTLS + API key metadata.

---

## Protobuf Definition

```protobuf
syntax = "proto3";

package smartsphere.genagent.knowledge.v1;

option csharp_namespace = "SmartSphere.GenAgent.KnowledgeService.Contracts.Grpc";

service KnowledgeGrpc {
  // Called by AgentRuntimeService to find relevant knowledge chunks for a user query
  rpc SearchKnowledge (SearchKnowledgeRequest) returns (SearchKnowledgeResponse);

  // Called by AgentRuntimeService to get full metadata for a specific document
  rpc GetDocumentContext (GetDocumentContextRequest) returns (GetDocumentContextResponse);
}
```

---

## Messages

### SearchKnowledge

```protobuf
message SearchKnowledgeRequest {
  string tenant_id = 1;
  string query = 2;
  int32 top_k = 3;                   // max results to return (default: 5, max: 20)
  double min_relevance_score = 4;    // minimum similarity threshold (0.0-1.0, default: 0.7)
}

message SearchKnowledgeResponse {
  repeated KnowledgeChunk chunks = 1;
  int32 total_matches = 2;
  double search_duration_ms = 3;
}

message KnowledgeChunk {
  string chunk_id = 1;
  string document_id = 2;
  string document_title = 3;
  int32 chunk_index = 4;
  string content = 5;
  double relevance_score = 6;
  int32 token_count = 7;
}
```

**Called by:** AgentRuntimeService — during agent execution to retrieve relevant context for the user's query (RAG pattern). The returned chunks are injected into the LLM prompt as grounding context.

**Caching:** Response cached in Redis for 5 minutes. Cache key: `knowledge:{tenantId}:search:{SHA256(query+topK+minScore)}`. Invalidated on `DocumentIndexed` / `DocumentDeleted` events for the tenant.

**Performance:** Query is first embedded via Azure OpenAI, then a vector similarity search is performed in Azure AI Search. Typical response time: 50-200ms.

---

### GetDocumentContext

```protobuf
message GetDocumentContextRequest {
  string tenant_id = 1;
  string document_id = 2;
}

message GetDocumentContextResponse {
  string document_id = 1;
  string tenant_id = 2;
  string title = 3;
  string description = 4;
  string file_name = 5;
  string content_type = 6;
  int32 chunk_count = 7;
  int32 total_tokens = 8;
  string index_status = 9;
  string created_at = 10;       // ISO 8601 format
  string indexed_at = 11;       // ISO 8601 format, empty if not indexed
}
```

**Called by:** AgentRuntimeService — to get document metadata for citation or context display to the end user.

**Caching:** Response cached in Redis for 10 minutes. Cache key: `knowledge:{tenantId}:doc:{documentId}`. Invalidated on document update or delete.

---

## gRPC Error Codes

| Scenario | gRPC Status Code |
|---|---|
| Tenant not found | `NOT_FOUND` |
| Document not found | `NOT_FOUND` |
| Invalid API key / unauthorized | `PERMISSION_DENIED` |
| Invalid arguments (top_k < 1, min_relevance_score out of range) | `INVALID_ARGUMENT` |
| Azure AI Search unavailable | `UNAVAILABLE` |
| Embedding service unavailable | `UNAVAILABLE` |
| Unexpected server error | `INTERNAL` |

---

## gRPC Metadata (Headers)

| Key | Description | Required |
|---|---|---|
| `x-api-key` | Service-to-service API key | Yes |
| `x-correlation-id` | Distributed tracing correlation ID | Yes |
| `x-caller-service` | Name of the calling service | Recommended |

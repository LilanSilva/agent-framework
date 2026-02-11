# SmartSphere.GenAgent.KnowledgeService — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The HTTP REST API is consumed exclusively by the **AdminPortal SPA** for document upload, management, and search preview. All endpoints require Azure AD / Entra ID bearer token authentication with role-based authorization.

**Base URL:** `/api/v1`

---

## Endpoints

### Document Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/documents` | List documents (paginated, filtered) | `ReadOnly` |
| GET | `/tenants/{tenantId}/documents/{id}` | Get document by ID | `ReadOnly` |
| POST | `/tenants/{tenantId}/documents` | Upload new document | `TenantAdmin` |
| PUT | `/tenants/{tenantId}/documents/{id}` | Update document metadata (title, description) | `TenantAdmin` |
| DELETE | `/tenants/{tenantId}/documents/{id}` | Soft-delete document | `TenantAdmin` |

### Document File Operations

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/documents/{id}/download` | Download original document file | `ReadOnly` |
| POST | `/tenants/{tenantId}/documents/{id}/reindex` | Trigger re-indexing of document | `TenantAdmin` |

### Search

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| POST | `/tenants/{tenantId}/documents/search` | Semantic search preview | `ReadOnly` |

### Indexing Status

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/documents/{id}/status` | Get indexing status for a document | `ReadOnly` |
| GET | `/tenants/{tenantId}/indexing/summary` | Get indexing summary (counts by status) | `ReadOnly` |

---

## Query Parameters

### GET `/tenants/{tenantId}/documents`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by title or file name | — |
| `indexStatus` | string | Filter by status: `Pending`, `Indexing`, `Indexed`, `Failed` | — |
| `contentType` | string | Filter by content type (e.g., `application/pdf`) | — |
| `sortBy` | string | Sort field: `title`, `createdAt`, `fileSizeBytes`, `chunkCount` | `createdAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## Request/Response Examples

### POST `/tenants/{tenantId}/documents` — Upload Document

**Request:** `Content-Type: multipart/form-data`

| Field | Type | Description | Required |
|---|---|---|---|
| `file` | File | The document file (PDF, DOCX, TXT, MD) | Yes |
| `title` | string | Document title | Yes |
| `description` | string | Document description | No |

**Response (201 Created):**
```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Pricing Policy 2026",
  "description": "Current pricing for all service packages",
  "fileName": "pricing-policy-2026.pdf",
  "contentType": "application/pdf",
  "fileSizeBytes": 245760,
  "indexStatus": "Pending",
  "chunkCount": 0,
  "createdAt": "2026-02-11T14:30:00+00:00",
  "createdBy": "admin@smartsphere.io"
}
```

### PUT `/tenants/{tenantId}/documents/{id}` — Update Document Metadata

**Request:**
```json
{
  "title": "Pricing Policy 2026 (Updated)",
  "description": "Updated pricing for all service packages — Q2 revision"
}
```

**Response (200 OK):**
```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Pricing Policy 2026 (Updated)",
  "description": "Updated pricing for all service packages — Q2 revision",
  "fileName": "pricing-policy-2026.pdf",
  "contentType": "application/pdf",
  "fileSizeBytes": 245760,
  "indexStatus": "Indexed",
  "chunkCount": 24,
  "totalTokens": 11520,
  "createdAt": "2026-02-11T14:30:00+00:00",
  "updatedAt": "2026-02-11T16:45:00+00:00",
  "updatedBy": "admin@smartsphere.io"
}
```

### POST `/tenants/{tenantId}/documents/search` — Search Preview

**Request:**
```json
{
  "query": "What is the price for premium haircut?",
  "topK": 5,
  "minRelevanceScore": 0.7
}
```

**Response (200 OK):**
```json
{
  "results": [
    {
      "chunkId": "c3d4e5f6-a7b8-9012-cdef-123456789012",
      "documentId": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "documentTitle": "Pricing Policy 2026",
      "chunkIndex": 3,
      "content": "Premium Haircut Package: The premium haircut includes consultation, wash, cut, and styling. Price: $85 for adults, $45 for children under 12. VIP members receive a 15% discount...",
      "relevanceScore": 0.92,
      "tokenCount": 128
    },
    {
      "chunkId": "d4e5f6a7-b8c9-0123-defg-234567890123",
      "documentId": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "documentTitle": "Pricing Policy 2026",
      "chunkIndex": 5,
      "content": "Add-on Services: Scalp treatment (+$20), Deep conditioning (+$15). Premium package includes one complimentary add-on per visit...",
      "relevanceScore": 0.85,
      "tokenCount": 96
    }
  ],
  "totalMatches": 2,
  "searchDurationMs": 142.5
}
```

### GET `/tenants/{tenantId}/indexing/summary` — Indexing Summary

**Response (200 OK):**
```json
{
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "totalDocuments": 47,
  "pending": 2,
  "indexing": 1,
  "indexed": 42,
  "failed": 2,
  "totalChunks": 1840,
  "totalTokens": 892160
}
```

---

## Standard Error Response

All errors follow the `ApiError` format:

```json
{
  "code": "DOCUMENT_NOT_FOUND",
  "message": "Document with ID 'xyz' was not found for tenant 'abc'.",
  "validationErrors": null,
  "traceId": "00-abc123-def456-01"
}
```

| Status Code | Usage |
|---|---|
| 400 | Validation errors (invalid file type, missing title) |
| 401 | Missing/invalid bearer token |
| 403 | Insufficient role |
| 404 | Document or tenant not found |
| 409 | Document with same title already exists for tenant |
| 413 | File too large (exceeds 50 MB) |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

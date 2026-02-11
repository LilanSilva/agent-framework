# SmartSphere.GenAgent.AdminPortal — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

This document describes all backend REST APIs **consumed** by the AdminPortal SPA. The AdminPortal does NOT serve any APIs — it is a frontend application that calls backend services exclusively via HTTP REST.

All requests include an `Authorization: Bearer {token}` header with an Azure AD / Entra ID JWT. A `x-correlation-id` header is generated per request for distributed tracing.

**API Gateway Base URL (Production):** `https://api.smartsphere.io`

---

## TenantService APIs

**Service Base:** `/api/v1`

### Tenant Management

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants` | List tenants (paginated, filtered) | Tenant List, Dashboard |
| GET | `/tenants/{id}` | Get tenant by ID | Tenant Detail |
| POST | `/tenants` | Create tenant | Tenant List (create dialog) |
| PUT | `/tenants/{id}` | Update tenant | Tenant Detail |
| DELETE | `/tenants/{id}` | Soft-delete (deactivate) tenant | Tenant Detail |

### Tenant Settings

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{id}/settings` | Get all settings | Tenant Detail → Settings tab |
| PUT | `/tenants/{id}/settings` | Update settings (bulk) | Tenant Detail → Settings tab |

### Tenant Quotas

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{id}/quotas` | Get quota configuration + usage | Tenant Detail → Quotas tab, Dashboard |
| PUT | `/tenants/{id}/quotas` | Update quota limits | Tenant Detail → Quotas tab |

### Billing Contacts

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{id}/billing-contacts` | List billing contacts | Tenant Detail → Billing tab |
| POST | `/tenants/{id}/billing-contacts` | Add billing contact | Tenant Detail → Billing tab |
| PUT | `/tenants/{id}/billing-contacts/{contactId}` | Update billing contact | Tenant Detail → Billing tab |
| DELETE | `/tenants/{id}/billing-contacts/{contactId}` | Remove billing contact | Tenant Detail → Billing tab |

### Usage

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{id}/usage` | Current usage summary | Tenant Detail → Usage tab, Dashboard |
| GET | `/tenants/{id}/usage/history` | Usage history (date range) | Usage & Billing |

### Query Parameters — GET `/tenants`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by name or slug | — |
| `tier` | string | Filter by tier | — |
| `isActive` | bool | Filter by active status | — |
| `sortBy` | string | Sort field: `name`, `createdAt`, `tier` | `createdAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## AgentCatalogService APIs

**Service Base:** `/api/v1`

### Agent Management

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents` | List agents (paginated, filtered) | Agent List |
| GET | `/tenants/{tenantId}/agents/{id}` | Get agent by ID | Agent Detail |
| POST | `/tenants/{tenantId}/agents` | Create agent | Agent List (create dialog) |
| PUT | `/tenants/{tenantId}/agents/{id}` | Update agent | Agent Detail |
| DELETE | `/tenants/{tenantId}/agents/{id}` | Soft-delete agent | Agent Detail |
| POST | `/tenants/{tenantId}/agents/{id}/publish` | Publish agent (Draft → Published) | Agent Detail |
| POST | `/tenants/{tenantId}/agents/{id}/unpublish` | Unpublish agent | Agent Detail |

### Agent Versions

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents/{id}/versions` | List agent versions | Agent Detail → Versions tab |
| POST | `/tenants/{tenantId}/agents/{id}/versions` | Create new version | Agent Detail → Versions tab |
| POST | `/tenants/{tenantId}/agents/{id}/versions/{versionId}/activate` | Activate version | Agent Detail → Versions tab |

### Agent Skills

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents/{id}/skills` | List assigned skills | Agent Detail → Skills tab |
| PUT | `/tenants/{tenantId}/agents/{id}/skills` | Update skill assignments | Agent Detail → Skills tab |

### Query Parameters — GET `/tenants/{tenantId}/agents`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by name | — |
| `status` | string | Filter: `Draft`, `Published`, `Archived` | — |
| `sortBy` | string | Sort field: `name`, `createdAt`, `updatedAt` | `updatedAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## SkillRegistryService APIs

**Service Base:** `/api/v1`

### Skill Management

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/skills` | List skills (paginated, filtered) | Skill List |
| GET | `/tenants/{tenantId}/skills/{id}` | Get skill by ID | Skill Detail |
| POST | `/tenants/{tenantId}/skills` | Create skill | Skill List (create dialog) |
| PUT | `/tenants/{tenantId}/skills/{id}` | Update skill | Skill Detail |
| DELETE | `/tenants/{tenantId}/skills/{id}` | Soft-delete skill | Skill Detail |

### Skill Versions

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/skills/{id}/versions` | List skill versions | Skill Detail → Versions tab |
| POST | `/tenants/{tenantId}/skills/{id}/versions` | Create new version | Skill Detail → Versions tab |
| POST | `/tenants/{tenantId}/skills/{id}/versions/{versionId}/activate` | Activate version | Skill Detail → Versions tab |

### Skill Schema & Testing

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/skills/{id}/schema` | Get skill input/output schema | Skill Detail → Schema tab |
| PUT | `/tenants/{tenantId}/skills/{id}/schema` | Update skill schema | Skill Detail → Schema tab |
| POST | `/tenants/{tenantId}/skills/{id}/test` | Test skill connectivity | Skill Detail → Test tab |

### Query Parameters — GET `/tenants/{tenantId}/skills`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by name | — |
| `type` | string | Filter by skill type | — |
| `sortBy` | string | Sort field: `name`, `createdAt`, `updatedAt` | `updatedAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## KnowledgeService APIs

**Service Base:** `/api/v1`

### Document Management

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/documents` | List documents (paginated, filtered) | Knowledge List |
| GET | `/tenants/{tenantId}/documents/{id}` | Get document by ID | Knowledge Detail |
| POST | `/tenants/{tenantId}/documents` | Upload new document (multipart) | Knowledge List (upload dialog) |
| PUT | `/tenants/{tenantId}/documents/{id}` | Update document metadata | Knowledge Detail |
| DELETE | `/tenants/{tenantId}/documents/{id}` | Soft-delete document | Knowledge Detail |

### Document Operations

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/tenants/{tenantId}/documents/{id}/download` | Download original file | Knowledge Detail |
| POST | `/tenants/{tenantId}/documents/{id}/reindex` | Trigger re-indexing | Knowledge Detail |
| GET | `/tenants/{tenantId}/documents/{id}/status` | Get indexing status | Knowledge Detail, Knowledge List |

### Search & Indexing

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| POST | `/tenants/{tenantId}/documents/search` | Semantic search preview | Search Preview |
| GET | `/tenants/{tenantId}/indexing/summary` | Indexing counts by status | Knowledge List |

### Query Parameters — GET `/tenants/{tenantId}/documents`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by title or file name | — |
| `indexStatus` | string | Filter: `Pending`, `Indexing`, `Indexed`, `Failed` | — |
| `contentType` | string | Filter by MIME type | — |
| `sortBy` | string | Sort field: `title`, `createdAt`, `fileSizeBytes` | `createdAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## Cross-Service APIs

### Audit Log

| Method | Endpoint | Description | Used By Page |
|---|---|---|---|
| GET | `/api/v1/audit-logs` | List audit log entries (paginated, filtered) | Audit Log |

#### Query Parameters — GET `/api/v1/audit-logs`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 50 |
| `userId` | string | Filter by user ID | — |
| `action` | string | Filter by action (Create, Update, Delete) | — |
| `entityType` | string | Filter by entity (Tenant, Agent, Skill, Document) | — |
| `tenantId` | string | Filter by tenant | — |
| `from` | datetime | Start date (ISO 8601) | — |
| `to` | datetime | End date (ISO 8601) | — |
| `sortDir` | string | `asc` or `desc` | `desc` |

---

## Standard Error Response Format

All backend services return errors in this format:

```json
{
  "code": "TENANT_NOT_FOUND",
  "message": "Tenant with ID 'xyz' was not found.",
  "validationErrors": null,
  "traceId": "00-abc123-def456-01"
}
```

### HTTP Status Code Handling in AdminPortal

| Status Code | UI Behavior |
|---|---|
| 400 | Map `validationErrors` to form field errors; show toast for non-field errors |
| 401 | Redirect to MSAL login (handled by Axios interceptor) |
| 403 | Show "Access Denied" message; hide action buttons based on roles |
| 404 | Show "Not Found" page or toast |
| 409 | Show conflict message (e.g., "Slug already exists") |
| 413 | Show file size exceeded message |
| 429 | Show "Too many requests, please try again later" toast |
| 500 | Show generic error toast; log to Application Insights with traceId |

---

## Request Examples

### File Upload (KnowledgeService)

```typescript
// src/features/knowledge/api/useUploadDocument.ts
export function useUploadDocument(tenantId: string) {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: async (data: { file: File; title: string; description?: string }) => {
      const formData = new FormData();
      formData.append("file", data.file);
      formData.append("title", data.title);
      if (data.description) formData.append("description", data.description);

      return apiClient.post(`/api/v1/tenants/${tenantId}/documents`, formData, {
        headers: { "Content-Type": "multipart/form-data" },
      }).then(r => r.data);
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: DOCUMENT_KEYS.lists(tenantId) });
    },
  });
}
```

### Search Preview (KnowledgeService)

```typescript
// src/features/knowledge/api/useSearchPreview.ts
export function useSearchPreview(tenantId: string) {
  return useMutation({
    mutationFn: (data: { query: string; topK?: number; minRelevanceScore?: number }) =>
      apiClient.post(`/api/v1/tenants/${tenantId}/documents/search`, {
        query: data.query,
        topK: data.topK ?? 5,
        minRelevanceScore: data.minRelevanceScore ?? 0.7,
      }).then(r => r.data),
  });
}
```

### Paginated List with Filters (TenantService)

```typescript
// src/features/tenants/api/useTenants.ts
export function useTenants(params: {
  page?: number;
  pageSize?: number;
  search?: string;
  tier?: string;
  isActive?: boolean;
}) {
  return useQuery({
    queryKey: TENANT_KEYS.list(params),
    queryFn: () =>
      apiClient.get("/api/v1/tenants", { params }).then(r => r.data),
    placeholderData: keepPreviousData,
  });
}
```

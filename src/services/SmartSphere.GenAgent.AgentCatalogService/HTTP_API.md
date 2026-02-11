# SmartSphere.GenAgent.AgentCatalogService — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The HTTP REST API is consumed exclusively by the **AdminPortal SPA** for agent configuration, version management, and skill assignment. All endpoints require Azure AD / Entra ID bearer token authentication with role-based authorization.

**Base URL:** `/api/v1`

---

## Endpoints

### Agent Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents` | List agents for a tenant (paginated, filtered) | `ReadOnly` |
| GET | `/tenants/{tenantId}/agents/{agentId}` | Get agent details (includes system prompt) | `ReadOnly` |
| POST | `/tenants/{tenantId}/agents` | Create a new agent (Draft status) | `AgentEditor` |
| PUT | `/tenants/{tenantId}/agents/{agentId}` | Update agent details | `AgentEditor` |
| DELETE | `/tenants/{tenantId}/agents/{agentId}` | Archive agent (soft-delete) | `TenantAdmin` |

### Version Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents/{agentId}/versions` | List all versions for an agent | `ReadOnly` |
| GET | `/tenants/{tenantId}/agents/{agentId}/versions/{versionNumber}` | Get specific version details | `ReadOnly` |
| POST | `/tenants/{tenantId}/agents/{agentId}/publish` | Publish current agent config as new version | `TenantAdmin` |
| POST | `/tenants/{tenantId}/agents/{agentId}/rollback/{versionNumber}` | Rollback to a previous version | `TenantAdmin` |

### Skill Assignment

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{tenantId}/agents/{agentId}/skills` | List skills assigned to agent (ordered by priority) | `ReadOnly` |
| PUT | `/tenants/{tenantId}/agents/{agentId}/skills` | Set/replace agent skills (full replacement with priorities) | `AgentEditor` |
| POST | `/tenants/{tenantId}/agents/{agentId}/skills` | Add skill(s) to agent | `AgentEditor` |
| DELETE | `/tenants/{tenantId}/agents/{agentId}/skills/{skillId}` | Remove a skill from agent | `AgentEditor` |

---

## Query Parameters

### GET `/tenants/{tenantId}/agents`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `search` | string | Search by agent name or description | — |
| `status` | string | Filter by status: `Draft`, `Published`, `Archived` | — |
| `modelName` | string | Filter by model name | — |
| `sortBy` | string | Sort field: `name`, `createdAt`, `updatedAt`, `status` | `createdAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

### GET `/tenants/{tenantId}/agents/{agentId}/versions`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 50) | 10 |

---

## Request/Response Examples

### POST `/tenants/{tenantId}/agents` — Create Agent

**Request:**
```json
{
  "name": "Booking Assistant",
  "description": "Helps customers book, reschedule, and cancel appointments",
  "systemPrompt": "You are a helpful booking assistant for a salon. Help customers manage their appointments. Be friendly and professional.",
  "modelName": "gpt-4o",
  "temperature": 0.7,
  "maxTokens": 4096
}
```

**Response (201 Created):**
```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Booking Assistant",
  "description": "Helps customers book, reschedule, and cancel appointments",
  "modelName": "gpt-4o",
  "temperature": 0.7,
  "maxTokens": 4096,
  "status": "Draft",
  "isPublished": false,
  "version": 1,
  "createdAt": "2026-02-11T10:30:00+00:00",
  "createdBy": "admin@smartsphere.io"
}
```

### GET `/tenants/{tenantId}/agents/{agentId}` — Get Agent Detail

**Response (200 OK):**
```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Booking Assistant",
  "description": "Helps customers book, reschedule, and cancel appointments",
  "systemPrompt": "You are a helpful booking assistant for a salon. Help customers manage their appointments. Be friendly and professional.",
  "modelName": "gpt-4o",
  "temperature": 0.7,
  "maxTokens": 4096,
  "status": "Published",
  "isPublished": true,
  "version": 3,
  "skills": [
    { "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234", "priority": 1 },
    { "skillId": "d4e5f6a7-b8c9-0123-defa-456789012345", "priority": 2 }
  ],
  "createdAt": "2026-02-11T10:30:00+00:00",
  "createdBy": "admin@smartsphere.io",
  "updatedAt": "2026-02-11T14:15:00+00:00",
  "updatedBy": "admin@smartsphere.io"
}
```

### POST `/tenants/{tenantId}/agents/{agentId}/publish` — Publish Agent

**Request:** *(no body required — publishes the current agent configuration)*

**Response (200 OK):**
```json
{
  "agentId": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "versionNumber": 3,
  "publishedAt": "2026-02-11T14:15:00+00:00",
  "publishedBy": "admin@smartsphere.io",
  "modelName": "gpt-4o",
  "skillCount": 2
}
```

### PUT `/tenants/{tenantId}/agents/{agentId}/skills` — Set Agent Skills

**Request:**
```json
{
  "skills": [
    { "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234", "priority": 1 },
    { "skillId": "d4e5f6a7-b8c9-0123-defa-456789012345", "priority": 2 },
    { "skillId": "e5f6a7b8-c9d0-1234-efab-567890123456", "priority": 3 }
  ]
}
```

**Response (200 OK):**
```json
{
  "agentId": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "skills": [
    { "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234", "priority": 1, "addedAt": "2026-02-11T14:15:00+00:00" },
    { "skillId": "d4e5f6a7-b8c9-0123-defa-456789012345", "priority": 2, "addedAt": "2026-02-11T14:15:00+00:00" },
    { "skillId": "e5f6a7b8-c9d0-1234-efab-567890123456", "priority": 3, "addedAt": "2026-02-11T14:15:00+00:00" }
  ],
  "totalSkills": 3
}
```

### POST `/tenants/{tenantId}/agents/{agentId}/rollback/{versionNumber}` — Rollback

**Request:** *(no body — version number is in the URL)*

**Response (200 OK):**
```json
{
  "agentId": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "rolledBackToVersion": 2,
  "newVersionNumber": 4,
  "publishedAt": "2026-02-11T15:00:00+00:00",
  "publishedBy": "admin@smartsphere.io"
}
```

---

## Standard Error Response

All errors follow the `ApiError` format:

```json
{
  "code": "AGENT_NOT_FOUND",
  "message": "Agent with ID 'xyz' was not found in tenant 'abc'.",
  "validationErrors": null,
  "traceId": "00-abc123-def456-01"
}
```

| Status Code | Usage |
|---|---|
| 400 | Validation errors (invalid name, temperature out of range, etc.) |
| 401 | Missing/invalid bearer token |
| 403 | Insufficient role or cross-tenant access attempt |
| 404 | Agent/version/tenant not found |
| 409 | Agent name conflict within tenant |
| 422 | Cannot publish (no skills assigned, invalid configuration) |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

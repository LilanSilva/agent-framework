# SmartSphere.GenAgent.SkillRegistryService — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The HTTP REST API is consumed exclusively by the **AdminPortal SPA** for skill registration, configuration, version management, and parameter management. All endpoints require Azure AD / Entra ID bearer token authentication with role-based authorization.

**Base URL:** `/api/v1`

---

## Endpoints

### Skill Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/skills` | List skills (tenant-scoped + global, paginated, filtered) | `ReadOnly` |
| GET | `/skills/{skillId}` | Get skill details (includes API schema) | `ReadOnly` |
| POST | `/skills` | Register a new tenant-scoped skill | `SkillEditor` |
| POST | `/skills/global` | Register a new global skill | `SuperAdmin` |
| PUT | `/skills/{skillId}` | Update skill details | `SkillEditor` |
| DELETE | `/skills/{skillId}` | Deactivate skill (soft-delete) | `TenantAdmin` |

### Version Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/skills/{skillId}/versions` | List all versions for a skill | `ReadOnly` |
| GET | `/skills/{skillId}/versions/{versionNumber}` | Get specific version details | `ReadOnly` |
| POST | `/skills/{skillId}/publish` | Publish current skill config as new version | `TenantAdmin` |

### Parameter Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/skills/{skillId}/parameters` | List all parameters for a skill | `ReadOnly` |
| POST | `/skills/{skillId}/parameters` | Add a parameter to a skill | `SkillEditor` |
| PUT | `/skills/{skillId}/parameters/{parameterId}` | Update a parameter | `SkillEditor` |
| DELETE | `/skills/{skillId}/parameters/{parameterId}` | Remove a parameter | `SkillEditor` |

### Connectivity

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| POST | `/skills/{skillId}/test-connectivity` | Test connectivity to the skill's external API | `TenantAdmin` |

---

## Query Parameters

### GET `/skills`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 100) | 20 |
| `tenantId` | guid | Filter by tenant (required for non-SuperAdmin) | — |
| `search` | string | Search by skill name or description | — |
| `skillType` | string | Filter by type: `API`, `Function`, `Composite` | — |
| `isActive` | bool | Filter by active status | `true` |
| `scope` | string | `tenant`, `global`, or `all` | `all` |
| `sortBy` | string | Sort field: `name`, `createdAt`, `skillType` | `createdAt` |
| `sortDir` | string | `asc` or `desc` | `desc` |

### GET `/skills/{skillId}/versions`

| Param | Type | Description | Default |
|---|---|---|---|
| `page` | int | Page number (1-based) | 1 |
| `pageSize` | int | Items per page (max 50) | 10 |

### GET `/skills/{skillId}/parameters`

| Param | Type | Description | Default |
|---|---|---|---|
| `sortBy` | string | Sort field: `name`, `sortOrder` | `sortOrder` |

---

## Request/Response Examples

### POST `/skills` — Register Tenant-Scoped Skill

**Request:**
```json
{
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Booking API",
  "description": "REST API for managing salon appointments — book, reschedule, and cancel",
  "skillType": "API",
  "apiSchemaJson": "{\"openapi\":\"3.0.0\",\"info\":{\"title\":\"Booking API\",\"version\":\"1.0\"},\"paths\":{\"/appointments\":{\"post\":{\"summary\":\"Create appointment\"},\"get\":{\"summary\":\"List appointments\"}},\"/appointments/{id}\":{\"delete\":{\"summary\":\"Cancel appointment\"}}}}",
  "connectionSecretName": "booking-api-key-salon-stockholm"
}
```

**Response (201 Created):**
```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Booking API",
  "description": "REST API for managing salon appointments — book, reschedule, and cancel",
  "skillType": "API",
  "connectionSecretName": "booking-api-key-salon-stockholm",
  "isActive": true,
  "version": 1,
  "createdAt": "2026-02-11T10:30:00+00:00",
  "createdBy": "admin@smartsphere.io"
}
```

### POST `/skills/global` — Register Global Skill

**Request:**
```json
{
  "name": "Weather API",
  "description": "OpenWeatherMap API for weather-related queries — available to all tenants",
  "skillType": "API",
  "apiSchemaJson": "{\"openapi\":\"3.0.0\",\"info\":{\"title\":\"Weather API\",\"version\":\"2.5\"}}",
  "connectionSecretName": "openweathermap-api-key"
}
```

**Response (201 Created):**
```json
{
  "id": "d4e5f6a7-b8c9-0123-defa-456789012345",
  "tenantId": null,
  "name": "Weather API",
  "description": "OpenWeatherMap API for weather-related queries — available to all tenants",
  "skillType": "API",
  "connectionSecretName": "openweathermap-api-key",
  "isActive": true,
  "version": 1,
  "createdAt": "2026-02-11T11:00:00+00:00",
  "createdBy": "superadmin@smartsphere.io"
}
```

### GET `/skills/{skillId}` — Get Skill Detail

**Response (200 OK):**
```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Booking API",
  "description": "REST API for managing salon appointments — book, reschedule, and cancel",
  "skillType": "API",
  "apiSchemaJson": "{\"openapi\":\"3.0.0\",...}",
  "connectionSecretName": "booking-api-key-salon-stockholm",
  "isActive": true,
  "version": 2,
  "parameters": [
    {
      "id": "e5f6a7b8-c9d0-1234-efab-567890123456",
      "name": "appointmentDate",
      "type": "DateTime",
      "isRequired": true,
      "description": "The date and time for the appointment",
      "defaultValue": null,
      "sortOrder": 1
    },
    {
      "id": "f6a7b8c9-d0e1-2345-fabc-678901234567",
      "name": "serviceType",
      "type": "String",
      "isRequired": true,
      "description": "Type of service (e.g., Haircut, Coloring, Styling)",
      "defaultValue": "Haircut",
      "sortOrder": 2
    },
    {
      "id": "a7b8c9d0-e1f2-3456-abcd-789012345678",
      "name": "notes",
      "type": "String",
      "isRequired": false,
      "description": "Optional notes for the appointment",
      "defaultValue": null,
      "sortOrder": 3
    }
  ],
  "createdAt": "2026-02-11T10:30:00+00:00",
  "createdBy": "admin@smartsphere.io",
  "updatedAt": "2026-02-11T14:00:00+00:00",
  "updatedBy": "admin@smartsphere.io"
}
```

### POST `/skills/{skillId}/parameters` — Add Parameter

**Request:**
```json
{
  "name": "customerEmail",
  "type": "String",
  "isRequired": true,
  "description": "Customer email address for booking confirmation",
  "defaultValue": null,
  "sortOrder": 4
}
```

**Response (201 Created):**
```json
{
  "id": "b8c9d0e1-f2a3-4567-bcde-890123456789",
  "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "name": "customerEmail",
  "type": "String",
  "isRequired": true,
  "description": "Customer email address for booking confirmation",
  "defaultValue": null,
  "sortOrder": 4
}
```

### POST `/skills/{skillId}/publish` — Publish Skill Version

**Request:** *(no body required — publishes the current skill configuration)*

**Response (200 OK):**
```json
{
  "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "versionNumber": 2,
  "publishedAt": "2026-02-11T14:00:00+00:00",
  "publishedBy": "admin@smartsphere.io",
  "schemaChanged": true,
  "connectionChanged": false
}
```

### POST `/skills/{skillId}/test-connectivity` — Test Connectivity

**Request:** *(no body required)*

**Response (200 OK):**
```json
{
  "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "skillName": "Booking API",
  "isReachable": true,
  "latencyMs": 145,
  "testedAt": "2026-02-11T14:30:00+00:00"
}
```

**Response (200 OK — unreachable):**
```json
{
  "skillId": "c3d4e5f6-a7b8-9012-cdef-345678901234",
  "skillName": "Booking API",
  "isReachable": false,
  "latencyMs": 10000,
  "errorMessage": "Connection timed out after 10s. Verify the API endpoint is accessible and the Key Vault secret 'booking-api-key-salon-stockholm' contains valid credentials.",
  "testedAt": "2026-02-11T14:30:10+00:00"
}
```

---

## Standard Error Response

All errors follow the `ApiError` format:

```json
{
  "code": "SKILL_NOT_FOUND",
  "message": "Skill with ID 'xyz' was not found.",
  "validationErrors": null,
  "traceId": "00-abc123-def456-01"
}
```

| Status Code | Usage |
|---|---|
| 400 | Validation errors (invalid name, type, schema, secret name) |
| 401 | Missing/invalid bearer token |
| 403 | Insufficient role (e.g., non-SuperAdmin creating global skill) or cross-tenant access |
| 404 | Skill/version/parameter not found |
| 409 | Skill name conflict within scope (tenant or global) |
| 422 | Invalid API schema JSON, connectivity test configuration error |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

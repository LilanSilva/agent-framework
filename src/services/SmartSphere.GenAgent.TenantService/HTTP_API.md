# SmartSphere.GenAgent.TenantService — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The HTTP REST API is consumed exclusively by the **AdminPortal SPA** for tenant configuration and management. All endpoints require Azure AD / Entra ID bearer token authentication with role-based authorization.

**Base URL:** `/api/v1`

---

## Endpoints

### Tenant Management

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants` | List tenants (paginated, filtered) | `ReadOnly` |
| GET | `/tenants/{id}` | Get tenant by ID | `ReadOnly` |
| POST | `/tenants` | Create tenant | `SuperAdmin` |
| PUT | `/tenants/{id}` | Update tenant | `TenantAdmin` |
| DELETE | `/tenants/{id}` | Soft-delete (deactivate) tenant | `SuperAdmin` |

### Tenant Settings

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{id}/settings` | Get all settings for tenant | `ReadOnly` |
| PUT | `/tenants/{id}/settings` | Update tenant settings (bulk) | `TenantAdmin` |

### Tenant Quotas

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{id}/quotas` | Get quota configuration and current usage | `ReadOnly` |
| PUT | `/tenants/{id}/quotas` | Update quota limits and thresholds | `SuperAdmin` |

### Billing Contacts

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{id}/billing-contacts` | List billing contacts | `TenantAdmin` |
| POST | `/tenants/{id}/billing-contacts` | Add billing contact | `TenantAdmin` |
| PUT | `/tenants/{id}/billing-contacts/{contactId}` | Update billing contact | `TenantAdmin` |
| DELETE | `/tenants/{id}/billing-contacts/{contactId}` | Remove billing contact | `TenantAdmin` |

### Usage

| Method | Endpoint | Description | Auth Policy |
|---|---|---|---|
| GET | `/tenants/{id}/usage` | Current usage/cost summary (month + day) | `ReadOnly` |
| GET | `/tenants/{id}/usage/history` | Usage history (date range, paginated) | `ReadOnly` |

---

## Query Parameters

### GET `/tenants`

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

## Request/Response Examples

### POST `/tenants` — Create Tenant

**Request:**
```json
{
  "name": "Salon Premium Stockholm",
  "slug": "salon-premium-stockholm",
  "description": "Premium hair salon in Stockholm city center",
  "tier": "Premium"
}
```

**Response (201 Created):**
```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Salon Premium Stockholm",
  "slug": "salon-premium-stockholm",
  "description": "Premium hair salon in Stockholm city center",
  "tier": "Premium",
  "isActive": true,
  "createdAt": "2026-02-11T10:30:00+00:00",
  "createdBy": "admin@smartsphere.io"
}
```

### GET `/tenants/{id}/usage` — Usage Summary

**Response (200 OK):**
```json
{
  "tenantId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "monthlyLimit": 500.00,
  "currentMonthUsage": 342.75,
  "dailyLimit": 50.00,
  "currentDayUsage": 12.30,
  "usagePercent": 68.55,
  "billingPeriodStart": "2026-02-01T00:00:00+00:00",
  "topAgentsByCost": [
    { "agentId": "...", "agentName": "Booking Agent", "cost": 180.50 },
    { "agentId": "...", "agentName": "FAQ Agent", "cost": 95.25 }
  ]
}
```

---

## Standard Error Response

All errors follow the `ApiError` format:

```json
{
  "code": "TENANT_NOT_FOUND",
  "message": "Tenant with ID 'xyz' was not found.",
  "validationErrors": null,
  "traceId": "00-abc123-def456-01"
}
```

| Status Code | Usage |
|---|---|
| 400 | Validation errors |
| 401 | Missing/invalid bearer token |
| 403 | Insufficient role |
| 404 | Tenant/resource not found |
| 409 | Slug conflict |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

# SmartSphere.GenAgent.AdminPortal — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the AdminPortal. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this service.

---

## 1. Service Overview & Purpose

**AdminPortal** is the Single Page Application (SPA) for administering the SmartSphere.GenAgent Multi-Agent Platform. It is the primary UI for platform operators and tenant administrators to manage tenants, agents, skills, knowledge bases, audit logs, and usage/billing dashboards.

### Core Responsibilities

| Capability | Description |
|---|---|
| Tenant Management | CRUD tenants, configure settings, manage quotas and billing contacts |
| Agent Management | CRUD agents, versioning, skill assignment, publish/draft lifecycle |
| Skill Management | CRUD skills, versioning, connection schema editor, test connectivity |
| Knowledge Management | Upload documents, monitor indexing status, preview semantic search |
| Audit Log Viewer | Filterable activity log — who did what, when (read-only) |
| Usage & Billing | Per-tenant cost dashboards, usage graphs, quota monitoring |
| Settings | Platform-wide configuration (SuperAdmin only) |
| Dashboard | Overview of all tenants, aggregated usage metrics, system health |

### Key Architectural Constraint

AdminPortal communicates **exclusively via HTTP REST** to backend admin services. It has:
- **NO direct database access**
- **NO gRPC connections**
- **NO Service Bus publishers**
- All data is fetched/mutated through backend REST APIs

### Backend Services Consumed

| Service | Purpose | API Reference |
|---|---|---|
| TenantService | Tenant CRUD, settings, quotas, billing, usage | See [`HTTP_API.md`](./HTTP_API.md) § TenantService |
| AgentCatalogService | Agent CRUD, versioning, publishing | See [`HTTP_API.md`](./HTTP_API.md) § AgentCatalogService |
| SkillRegistryService | Skill CRUD, versioning, schema, connectivity tests | See [`HTTP_API.md`](./HTTP_API.md) § SkillRegistryService |
| KnowledgeService | Document upload, management, search preview | See [`HTTP_API.md`](./HTTP_API.md) § KnowledgeService |

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.AdminPortal/
├── src/
│   ├── app/                         # App shell, providers, router configuration
│   │   ├── App.tsx
│   │   ├── Providers.tsx
│   │   └── router.tsx
│   ├── assets/                      # Static assets (images, fonts, icons)
│   ├── components/                  # Shared/reusable UI components
│   │   ├── ui/                      # shadcn/ui primitives (Button, Dialog, Table, etc.)
│   │   ├── layout/                  # Shell, Sidebar, Header, Breadcrumbs
│   │   ├── forms/                   # Reusable form components (FormField, FileUpload, etc.)
│   │   └── feedback/                # Toast, ErrorBoundary, LoadingSpinner, EmptyState
│   ├── features/                    # Feature modules (domain-specific)
│   │   ├── dashboard/               # Dashboard page + components
│   │   ├── tenants/                 # Tenant management
│   │   │   ├── api/                 # TanStack Query hooks (useTenants, useCreateTenant, etc.)
│   │   │   ├── components/          # TenantList, TenantForm, TenantDetail, QuotaCard
│   │   │   ├── schemas/             # Zod validation schemas
│   │   │   ├── types/               # TypeScript interfaces
│   │   │   └── pages/               # Route pages (TenantListPage, TenantDetailPage)
│   │   ├── agents/                  # Agent management
│   │   ├── skills/                  # Skill management
│   │   ├── knowledge/               # Knowledge management
│   │   ├── audit/                   # Audit log viewer
│   │   ├── usage/                   # Usage & billing
│   │   └── settings/                # Platform settings
│   ├── hooks/                       # Shared custom hooks
│   ├── lib/                         # Utility libraries
│   │   ├── api-client.ts            # Axios/fetch instance with interceptors
│   │   ├── auth.ts                  # MSAL configuration and helpers
│   │   └── utils.ts                 # General utilities (cn, formatDate, etc.)
│   ├── types/                       # Global TypeScript types
│   └── styles/                      # Global CSS, Tailwind config
├── public/                          # Static public assets
├── tests/
│   ├── unit/                        # Vitest unit tests
│   ├── integration/                 # Component integration tests
│   └── e2e/                         # Playwright end-to-end tests
├── index.html
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── Dockerfile
├── deployment.yaml
└── .env.example
```

### Key Patterns

- **Feature-Based Architecture** — Each domain (tenants, agents, skills, etc.) is a self-contained module under `features/` with its own API hooks, components, schemas, and pages.
- **Colocation** — API hooks, types, validation schemas, and components live next to the feature that uses them.
- **Container/Presentational** — Pages (containers) handle data fetching via TanStack Query; components (presentational) receive data via props.
- **Server State** — All server data is managed by TanStack Query (no Redux/Zustand for API data). Local UI state uses React `useState`/`useReducer`.
- **Type Safety** — End-to-end type safety from API response → Zod schema → TypeScript interface → component props.
- **Form Handling** — React Hook Form + Zod resolvers for all forms. Validation runs client-side before submission.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Language | TypeScript | 5.7.x |
| UI Framework | React | 19.x |
| Build Tool | Vite | 6.x |
| Routing | TanStack Router | 1.x |
| Server State | TanStack Query (React Query) | 5.x |
| Styling | Tailwind CSS | 4.x |
| UI Components | shadcn/ui | latest |
| Form Handling | React Hook Form | 7.x |
| Validation | Zod | 3.x |
| HTTP Client | Axios | 1.7.x |
| Authentication | @azure/msal-react + @azure/msal-browser | 2.x / 3.x |
| Charts | Recharts | 2.x |
| Date Handling | date-fns | 4.x |
| Icons | Lucide React | latest |
| Table | TanStack Table | 8.x |
| Toast | Sonner | 1.x |
| Unit Testing | Vitest | 2.x |
| Component Testing | @testing-library/react | 16.x |
| E2E Testing | Playwright | 1.x |
| Linting | ESLint | 9.x |
| Formatting | Prettier | 3.x |

---

## 4. Inter-Service Communication

### Communication Map

| Direction | Protocol | Details |
|---|---|---|
| AdminPortal → TenantService | HTTP REST | Tenant CRUD, quotas, billing, usage |
| AdminPortal → AgentCatalogService | HTTP REST | Agent CRUD, versioning, publishing |
| AdminPortal → SkillRegistryService | HTTP REST | Skill CRUD, versioning, schema, tests |
| AdminPortal → KnowledgeService | HTTP REST | Document upload, management, search preview |

### Companion File Reference

| File | Contents |
|---|---|
| [`HTTP_API.md`](./HTTP_API.md) | Full reference of all backend REST APIs consumed by the AdminPortal, grouped by service |

### Communication Flow Summary

```
AdminPortal (SPA)
  ├── HTTP REST ──► TenantService       (tenants, settings, quotas, billing, usage)
  ├── HTTP REST ──► AgentCatalogService  (agents, versions, publishing)
  ├── HTTP REST ──► SkillRegistryService (skills, versions, schemas, connectivity)
  └── HTTP REST ──► KnowledgeService     (documents, indexing, search preview)

Authentication:
  AdminPortal ──► Azure AD / Entra ID ──► JWT Bearer Token ──► Backend Services
```

---

## 5. Authentication & Authorization

### MSAL.js Configuration

```typescript
// src/lib/auth.ts
import { PublicClientApplication, type Configuration } from "@azure/msal-browser";

const msalConfig: Configuration = {
  auth: {
    clientId: import.meta.env.VITE_AZURE_AD_CLIENT_ID,
    authority: `https://login.microsoftonline.com/${import.meta.env.VITE_AZURE_AD_TENANT_ID}`,
    redirectUri: import.meta.env.VITE_REDIRECT_URI,
    postLogoutRedirectUri: import.meta.env.VITE_POST_LOGOUT_REDIRECT_URI,
  },
  cache: {
    cacheLocation: "localStorage",
    storeAuthStateInCookie: false,
  },
};

export const msalInstance = new PublicClientApplication(msalConfig);

export const loginRequest = {
  scopes: ["api://smartsphere-admin-portal/access_as_user"],
};
```

### Auth Provider Setup

```tsx
// src/app/Providers.tsx
import { MsalProvider } from "@azure/msal-react";
import { msalInstance } from "@/lib/auth";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <MsalProvider instance={msalInstance}>
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    </MsalProvider>
  );
}
```

### Role-Based UI Rendering

| Role | UI Access |
|---|---|
| `SuperAdmin` | Full access — all pages, all operations, all tenants |
| `TenantAdmin` | Scoped to own tenant — manage agents, skills, knowledge. Read-only billing/usage |
| `Viewer` | Read-only access — view dashboards, agents, documents. No mutations |

```typescript
// src/hooks/useAuth.ts
export function useAuth() {
  const { accounts } = useMsal();
  const account = accounts[0];
  const roles: string[] = account?.idTokenClaims?.roles ?? [];

  return {
    user: account,
    roles,
    isSuperAdmin: roles.includes("SuperAdmin"),
    isTenantAdmin: roles.includes("TenantAdmin") || roles.includes("SuperAdmin"),
    isViewer: roles.length > 0,
    tenantId: account?.idTokenClaims?.extension_TenantId as string | undefined,
  };
}

// Usage in components
function TenantActions() {
  const { isSuperAdmin } = useAuth();
  if (!isSuperAdmin) return null;
  return <Button onClick={handleCreate}>Create Tenant</Button>;
}
```

### API Client Token Injection

```typescript
// src/lib/api-client.ts
import axios from "axios";
import { msalInstance, loginRequest } from "./auth";

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  headers: { "Content-Type": "application/json" },
});

apiClient.interceptors.request.use(async (config) => {
  const account = msalInstance.getActiveAccount();
  if (account) {
    const response = await msalInstance.acquireTokenSilent({
      ...loginRequest,
      account,
    });
    config.headers.Authorization = `Bearer ${response.accessToken}`;
  }
  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      msalInstance.loginRedirect(loginRequest);
    }
    return Promise.reject(error);
  }
);

export { apiClient };
```

---

## 6. Page Architecture & Features

> AdminPortal has no database. This section replaces the Database Schema section for backend services.

### Pages Overview

| Page | Route | Description |
|---|---|---|
| Dashboard | `/` | Overview — tenant count, active agents, total usage, system health |
| Tenant List | `/tenants` | Paginated table with search, filter by tier/status |
| Tenant Detail | `/tenants/:id` | Tabs: Overview, Settings, Quotas, Billing Contacts, Usage |
| Agent List | `/tenants/:tenantId/agents` | Paginated table, filter by status (Draft/Published) |
| Agent Detail | `/tenants/:tenantId/agents/:id` | Tabs: Config, Skills, Versions, Testing |
| Skill List | `/tenants/:tenantId/skills` | Paginated table, filter by type/status |
| Skill Detail | `/tenants/:tenantId/skills/:id` | Tabs: Config, Schema Editor, Versions, Test |
| Knowledge List | `/tenants/:tenantId/knowledge` | Document table, upload button, indexing status badges |
| Knowledge Detail | `/tenants/:tenantId/knowledge/:id` | Document info, indexing status, chunk preview |
| Search Preview | `/tenants/:tenantId/knowledge/search` | Search input, result display with relevance scores |
| Audit Log | `/audit` | Filterable log table — user, action, entity, timestamp |
| Usage & Billing | `/usage` | Per-tenant cost dashboard, date-range graphs, export |
| Settings | `/settings` | Platform configuration (SuperAdmin only) |

### Routing Configuration

```typescript
// src/app/router.tsx
import { createRouter, createRoute, createRootRoute } from "@tanstack/react-router";

const rootRoute = createRootRoute({ component: RootLayout });

const dashboardRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/",
  component: DashboardPage,
});

const tenantListRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/tenants",
  component: TenantListPage,
});

const tenantDetailRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/tenants/$tenantId",
  component: TenantDetailPage,
});

// ... additional routes follow the same pattern
```

---

## 7. State Management & Data Fetching

> AdminPortal has no message queues. This section replaces the Message Queues & Events section for backend services.

### TanStack Query Configuration

```typescript
// src/app/query-client.ts
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,           // 30 seconds before data is considered stale
      gcTime: 5 * 60_000,          // 5 minutes garbage collection
      retry: 2,
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: 0,
    },
  },
});
```

### Query Hook Pattern (Example: Tenants)

```typescript
// src/features/tenants/api/useTenants.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { apiClient } from "@/lib/api-client";
import type { TenantDto, CreateTenantRequest, TenantListResponse } from "../types";

const TENANT_KEYS = {
  all: ["tenants"] as const,
  lists: () => [...TENANT_KEYS.all, "list"] as const,
  list: (params: TenantListParams) => [...TENANT_KEYS.lists(), params] as const,
  details: () => [...TENANT_KEYS.all, "detail"] as const,
  detail: (id: string) => [...TENANT_KEYS.details(), id] as const,
};

export function useTenants(params: TenantListParams) {
  return useQuery({
    queryKey: TENANT_KEYS.list(params),
    queryFn: () => apiClient.get<TenantListResponse>("/api/v1/tenants", { params }).then(r => r.data),
  });
}

export function useTenant(id: string) {
  return useQuery({
    queryKey: TENANT_KEYS.detail(id),
    queryFn: () => apiClient.get<TenantDto>(`/api/v1/tenants/${id}`).then(r => r.data),
    enabled: !!id,
  });
}

export function useCreateTenant() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (data: CreateTenantRequest) =>
      apiClient.post<TenantDto>("/api/v1/tenants", data).then(r => r.data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: TENANT_KEYS.lists() });
    },
  });
}
```

### Optimistic Updates

```typescript
export function useUpdateTenant(id: string) {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (data: UpdateTenantRequest) =>
      apiClient.put<TenantDto>(`/api/v1/tenants/${id}`, data).then(r => r.data),
    onMutate: async (newData) => {
      await queryClient.cancelQueries({ queryKey: TENANT_KEYS.detail(id) });
      const previous = queryClient.getQueryData<TenantDto>(TENANT_KEYS.detail(id));
      queryClient.setQueryData(TENANT_KEYS.detail(id), (old: TenantDto) => ({
        ...old,
        ...newData,
      }));
      return { previous };
    },
    onError: (_err, _vars, context) => {
      queryClient.setQueryData(TENANT_KEYS.detail(id), context?.previous);
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: TENANT_KEYS.detail(id) });
      queryClient.invalidateQueries({ queryKey: TENANT_KEYS.lists() });
    },
  });
}
```

---

## 8. External Service Integrations

| Service | Purpose | Auth | Notes |
|---|---|---|---|
| Azure AD / Entra ID | User authentication, role claims | OAuth 2.0 / OIDC via MSAL.js | Redirect flow; token cached in localStorage |
| TenantService REST API | Tenant data management | Bearer token (JWT) | Base URL from `VITE_TENANT_SERVICE_URL` |
| AgentCatalogService REST API | Agent data management | Bearer token (JWT) | Base URL from `VITE_AGENT_CATALOG_SERVICE_URL` |
| SkillRegistryService REST API | Skill data management | Bearer token (JWT) | Base URL from `VITE_SKILL_REGISTRY_SERVICE_URL` |
| KnowledgeService REST API | Document / knowledge management | Bearer token (JWT) | Base URL from `VITE_KNOWLEDGE_SERVICE_URL` |

### API Base URL Configuration

The AdminPortal can target a unified API Gateway or individual service endpoints depending on the environment:

```typescript
// Production: API Gateway routes all traffic
VITE_API_BASE_URL=https://api.smartsphere.io

// Development: Direct service endpoints
VITE_TENANT_SERVICE_URL=https://localhost:5001
VITE_AGENT_CATALOG_SERVICE_URL=https://localhost:5002
VITE_SKILL_REGISTRY_SERVICE_URL=https://localhost:5003
VITE_KNOWLEDGE_SERVICE_URL=https://localhost:5004
```

---

## 9. Configuration Management

### Environment Variables (.env)

```env
# Azure AD / Entra ID
VITE_AZURE_AD_CLIENT_ID=your-client-id
VITE_AZURE_AD_TENANT_ID=your-tenant-id
VITE_REDIRECT_URI=http://localhost:5173
VITE_POST_LOGOUT_REDIRECT_URI=http://localhost:5173

# API Endpoints
VITE_API_BASE_URL=https://api.smartsphere.io
VITE_TENANT_SERVICE_URL=https://localhost:5001
VITE_AGENT_CATALOG_SERVICE_URL=https://localhost:5002
VITE_SKILL_REGISTRY_SERVICE_URL=https://localhost:5003
VITE_KNOWLEDGE_SERVICE_URL=https://localhost:5004

# Feature Flags
VITE_ENABLE_KNOWLEDGE_SEARCH=true
VITE_ENABLE_USAGE_EXPORT=true
VITE_ENABLE_DARK_MODE=true

# App
VITE_APP_NAME=SmartSphere Admin
VITE_APP_VERSION=1.0.0
```

### Vite Configuration

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  server: {
    port: 5173,
    proxy: {
      "/api": {
        target: "https://localhost:5001",
        changeOrigin: true,
        secure: false,
      },
    },
  },
  build: {
    outDir: "dist",
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ["react", "react-dom"],
          router: ["@tanstack/react-router"],
          query: ["@tanstack/react-query"],
          ui: ["@radix-ui/react-dialog", "@radix-ui/react-popover"],
        },
      },
    },
  },
});
```

---

## 10. Error Handling & Validation

### Client-Side Validation (Zod)

```typescript
// src/features/tenants/schemas/createTenantSchema.ts
import { z } from "zod";

export const createTenantSchema = z.object({
  name: z
    .string()
    .min(1, "Tenant name is required")
    .max(200, "Name must not exceed 200 characters"),
  slug: z
    .string()
    .min(1, "Slug is required")
    .max(100, "Slug must not exceed 100 characters")
    .regex(/^[a-z0-9-]+$/, "Slug must contain only lowercase letters, numbers, and hyphens"),
  description: z
    .string()
    .max(1000, "Description must not exceed 1000 characters")
    .optional(),
  tier: z.enum(["Free", "Standard", "Premium", "Enterprise"]),
});

export type CreateTenantFormData = z.infer<typeof createTenantSchema>;
```

### Form Integration (React Hook Form + Zod)

```tsx
// src/features/tenants/components/TenantForm.tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { createTenantSchema, type CreateTenantFormData } from "../schemas/createTenantSchema";

export function TenantForm({ onSubmit }: { onSubmit: (data: CreateTenantFormData) => void }) {
  const form = useForm<CreateTenantFormData>({
    resolver: zodResolver(createTenantSchema),
    defaultValues: { name: "", slug: "", description: "", tier: "Standard" },
  });

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* form fields with error display */}
    </form>
  );
}
```

### Global Error Boundary

```tsx
// src/components/feedback/ErrorBoundary.tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

interface Props { children: ReactNode; fallback?: ReactNode; }
interface State { hasError: boolean; error: Error | null; }

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error("ErrorBoundary caught:", error, info);
    // Send to Application Insights
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? <ErrorFallback error={this.state.error} />;
    }
    return this.props.children;
  }
}
```

### API Error Handling

```typescript
// src/lib/api-error.ts
export interface ApiError {
  code: string;
  message: string;
  validationErrors?: Record<string, string[]>;
  traceId?: string;
}

export function isApiError(error: unknown): error is { response: { data: ApiError } } {
  return (
    typeof error === "object" &&
    error !== null &&
    "response" in error &&
    typeof (error as any).response?.data?.code === "string"
  );
}

// Usage in mutation error handler
onError: (error) => {
  if (isApiError(error)) {
    const apiError = error.response.data;
    if (apiError.validationErrors) {
      Object.entries(apiError.validationErrors).forEach(([field, messages]) => {
        form.setError(field as any, { message: messages[0] });
      });
    } else {
      toast.error(apiError.message);
    }
  } else {
    toast.error("An unexpected error occurred. Please try again.");
  }
}
```

---

## 11. Logging & Monitoring

### Health Checks

The AdminPortal is a static SPA served by a lightweight web server. Health checks are handled at the container level:

```
/health/live   → Returns 200 if the container is running (served by nginx/node)
/health/ready  → Returns 200 if the static assets are served correctly
```

### Client-Side Error Tracking

```typescript
// src/lib/telemetry.ts
import { ApplicationInsights } from "@microsoft/applicationinsights-web";

export const appInsights = new ApplicationInsights({
  config: {
    connectionString: import.meta.env.VITE_APPINSIGHTS_CONNECTION_STRING,
    enableAutoRouteTracking: true,
    enableCorsCorrelation: true,
    correlationHeaderExcludedDomains: ["login.microsoftonline.com"],
  },
});

appInsights.loadAppInsights();

// Track custom events
export function trackPageView(name: string, properties?: Record<string, string>) {
  appInsights.trackPageView({ name, properties });
}

export function trackApiError(endpoint: string, status: number, message: string) {
  appInsights.trackException({
    exception: new Error(`API Error: ${status} ${endpoint}`),
    properties: { endpoint, status: String(status), message },
  });
}
```

### Performance Monitoring

- Core Web Vitals tracked via Application Insights.
- API response times logged for each TanStack Query fetch.
- Bundle size monitored in CI/CD (fail if vendor chunk > 500KB).

---

## 12. Performance & Scalability

### Bundle Optimization

- **Code splitting** — TanStack Router lazy-loads each page. Only the active route's code is loaded.
- **Tree shaking** — Vite eliminates unused exports automatically.
- **Chunk splitting** — Vendor libraries (React, Router, Query, UI) are split into separate chunks for long-term caching.

```typescript
// Lazy-loaded route example
const TenantDetailPage = lazy(() => import("@/features/tenants/pages/TenantDetailPage"));
```

### Data Fetching Optimization

- **Stale-while-revalidate** — TanStack Query serves cached data immediately while re-fetching in the background.
- **Prefetching** — Hover over table rows prefetches detail data.
- **Pagination** — All list views use server-side pagination. Never fetch all records.
- **Debounced search** — Search inputs debounce API calls by 300ms.

```typescript
// Prefetch on hover
function TenantRow({ tenant }: { tenant: TenantDto }) {
  const queryClient = useQueryClient();

  return (
    <TableRow
      onMouseEnter={() => {
        queryClient.prefetchQuery({
          queryKey: TENANT_KEYS.detail(tenant.id),
          queryFn: () => apiClient.get(`/api/v1/tenants/${tenant.id}`).then(r => r.data),
          staleTime: 30_000,
        });
      }}
    >
      {/* row content */}
    </TableRow>
  );
}
```

### Rendering Optimization

- **React.memo** — Used on expensive list item components.
- **Virtualization** — Large tables (Audit Log) use TanStack Virtual for row virtualization.
- **Memoized selectors** — Derived data is computed via `useMemo` to avoid re-renders.

---

## 13. Security Best Practices

1. **Never store secrets in client code** — All secrets are in environment variables, injected at build time. No API keys in the bundle.
2. **Token handling** — JWT tokens are managed by MSAL.js in localStorage. Tokens are never manually stored or parsed for authorization decisions.
3. **XSS prevention** — React's default JSX escaping prevents XSS. Never use `dangerouslySetInnerHTML`.
4. **CSRF protection** — SPA architecture with bearer tokens is inherently CSRF-resistant (no cookies for auth).
5. **Content Security Policy** — Strict CSP headers set by the serving web server.
6. **Dependency security** — `npm audit` runs in CI/CD. Dependabot alerts enabled.
7. **Role-based UI** — UI elements are conditionally rendered based on user roles. However, backend authorization is the true enforcement.
8. **Input sanitization** — All form inputs are validated via Zod before submission.
9. **Sensitive data** — Never log or display full tokens, API keys, or passwords in the UI or console.
10. **HTTPS only** — All API communication uses HTTPS. Mixed content is blocked.

---

## 14. Testing Strategy

### Unit Tests (Vitest)

- Test utility functions, hooks, and business logic.
- Test Zod schema validation with valid and invalid inputs.
- Test custom hooks with `renderHook` and mock API responses.

```typescript
// src/features/tenants/schemas/__tests__/createTenantSchema.test.ts
import { describe, it, expect } from "vitest";
import { createTenantSchema } from "../createTenantSchema";

describe("createTenantSchema", () => {
  it("should accept valid data", () => {
    const result = createTenantSchema.safeParse({
      name: "Test Tenant",
      slug: "test-tenant",
      tier: "Standard",
    });
    expect(result.success).toBe(true);
  });

  it("should reject invalid slug", () => {
    const result = createTenantSchema.safeParse({
      name: "Test",
      slug: "INVALID SLUG",
      tier: "Standard",
    });
    expect(result.success).toBe(false);
    expect(result.error?.issues[0].message).toContain("lowercase");
  });
});
```

### Component Tests (@testing-library/react)

- Test component rendering, user interactions, and state changes.
- Mock API calls via MSW (Mock Service Worker) or TanStack Query test utilities.

```typescript
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { TenantForm } from "../components/TenantForm";

it("should show validation error for empty name", async () => {
  const onSubmit = vi.fn();
  render(<TenantForm onSubmit={onSubmit} />);

  await userEvent.click(screen.getByRole("button", { name: /create/i }));

  await waitFor(() => {
    expect(screen.getByText(/tenant name is required/i)).toBeInTheDocument();
  });
  expect(onSubmit).not.toHaveBeenCalled();
});
```

### E2E Tests (Playwright)

- Test critical user flows: login, create tenant, upload document, search.
- Run against a staging environment with seeded data.

```typescript
// tests/e2e/tenant-management.spec.ts
import { test, expect } from "@playwright/test";

test("SuperAdmin can create a new tenant", async ({ page }) => {
  await page.goto("/tenants");
  await page.click("button:has-text('Create Tenant')");

  await page.fill('[name="name"]', "E2E Test Tenant");
  await page.fill('[name="slug"]', "e2e-test-tenant");
  await page.selectOption('[name="tier"]', "Standard");
  await page.click("button:has-text('Save')");

  await expect(page.locator("text=E2E Test Tenant")).toBeVisible();
});
```

### Coverage Targets

| Scope | Minimum Coverage |
|---|---|
| Utility functions | 90% |
| Custom hooks | 85% |
| Zod schemas | 100% |
| Components | 75% |
| E2E flows | All critical paths |

---

## 15. Build & Deployment

### Docker

This service uses a `Dockerfile` at the project root. The Dockerfile builds the Vite app and serves it via nginx. If you need to modify the container image, build steps, or nginx config — edit the `Dockerfile` directly.

### Kubernetes / Deployment

All deployment manifests, service definitions, ingress rules, and ConfigMaps live in `deployment.yaml` at the project root. All CI/CD and infrastructure-as-code changes should be made in that file.

### CI/CD Pipeline Steps

1. **Install** → `npm ci`
2. **Lint** → `npm run lint`
3. **Type Check** → `npx tsc --noEmit`
4. **Unit Tests** → `npx vitest run --coverage`
5. **Build** → `npm run build`
6. **E2E Tests** → `npx playwright test` (against staging)
7. **Bundle Analysis** → Fail if bundle exceeds size limits
8. **Docker Build** → Build and push to ACR
9. **Deploy** → Helm chart upgrade to AKS via `deployment.yaml`

---

## 16. Code Standards

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Component | PascalCase | `TenantList`, `AgentForm` |
| Hook | `use` prefix, camelCase | `useTenants`, `useCreateAgent` |
| Page Component | `{Entity}{Action}Page` | `TenantListPage`, `AgentDetailPage` |
| Schema | `{action}{Entity}Schema` | `createTenantSchema`, `updateAgentSchema` |
| API Hook | `use{Action}{Entity}` | `useCreateTenant`, `useDeleteSkill` |
| Type/Interface | PascalCase | `TenantDto`, `CreateTenantRequest` |
| Query Key Factory | `{ENTITY}_KEYS` | `TENANT_KEYS`, `AGENT_KEYS` |
| Utility Function | camelCase | `formatCurrency`, `truncateText` |
| CSS Class | Tailwind utility-first | `className="flex items-center gap-2"` |
| Test File | `{source}.test.ts(x)` | `createTenantSchema.test.ts`, `TenantForm.test.tsx` |

### File Organization Rules

- One component per file.
- Co-locate tests next to source files in `__tests__/` directories.
- Export from `index.ts` barrel files per feature module.
- Keep components under 200 lines. Extract sub-components if larger.
- Use absolute imports via `@/` alias.

### Component Pattern

```tsx
// Standard component structure
interface TenantCardProps {
  tenant: TenantDto;
  onEdit?: (id: string) => void;
}

export function TenantCard({ tenant, onEdit }: TenantCardProps) {
  // hooks first
  const { isTenantAdmin } = useAuth();

  // derived state
  const statusColor = tenant.isActive ? "green" : "red";

  // handlers
  const handleEdit = () => onEdit?.(tenant.id);

  // render
  return (
    <Card>
      {/* ... */}
    </Card>
  );
}
```

---

## 17. Troubleshooting Guide

| Problem | Cause | Solution |
|---|---|---|
| Blank white page after login | MSAL redirect not handled | Ensure `MsalProvider` wraps the app; check redirect URI matches Azure AD config |
| 401 errors on all API calls | Token expired or wrong audience | Check `VITE_AZURE_AD_CLIENT_ID`; verify API scope in `loginRequest`; check backend audience |
| 403 on mutations | User lacks required role | Verify user has correct role in Azure AD; check backend policy name matches |
| Search returns empty results | KnowledgeService documents not indexed | Check indexing status on document detail page; verify AI Search index exists |
| Slow page loads | Large bundle or too many API calls | Check bundle size; verify pagination is used; check for N+1 query patterns |
| Form validation not triggering | Zod resolver not connected | Verify `zodResolver` is passed to `useForm`; check schema field names match form fields |
| CORS errors | Backend not configured for portal origin | Verify backend CORS allows `VITE_REDIRECT_URI` origin |
| Build fails with type errors | TypeScript strict mode violations | Run `npx tsc --noEmit` locally; fix type errors before pushing |
| HMR not working | Vite dev server proxy misconfigured | Check `vite.config.ts` proxy target; ensure backend is running |
| Dark mode flicker on load | Theme not initialized before render | Load theme preference from localStorage in `<head>` script before React mounts |

---

## 18. Notes for AI Agents

### When generating code for AdminPortal:

1. **Always use TypeScript** — No `any` types unless absolutely unavoidable. Prefer explicit types and Zod inference.
2. **Always use TanStack Query** — Never use `useEffect` + `useState` for data fetching. Use `useQuery` for reads, `useMutation` for writes.
3. **Always validate forms with Zod** — Every form must have a Zod schema. Use `zodResolver` with React Hook Form.
4. **Always use shadcn/ui components** — Do not create custom primitives (Button, Dialog, Input, etc.). Use and extend shadcn/ui.
5. **Always use Tailwind** — No CSS modules, styled-components, or inline `style` props. Tailwind utility classes only.
6. **Feature-based organization** — New features go in `src/features/{name}/`. Include `api/`, `components/`, `schemas/`, `types/`, and `pages/` subdirectories.
7. **Query key factory** — Always define a `{ENTITY}_KEYS` object for consistent cache management.
8. **Optimistic updates** — For mutations that update visible data, implement optimistic updates with rollback.
9. **Error handling** — Show toast notifications for API errors. Map `validationErrors` from the API to form field errors.
10. **Role-based rendering** — Use `useAuth()` hook to conditionally render UI elements. Never rely solely on frontend role checks for security.
11. **Pagination** — All list views must use server-side pagination. Default page size: 20.
12. **Loading states** — Show skeletons (not spinners) for initial data loads. Show inline loading indicators for mutations.
13. **Empty states** — Every list view must have an empty state component with a call-to-action.
14. **Accessibility** — All interactive elements must have proper ARIA labels. Form fields must have associated labels.
15. **Responsive design** — All pages must work on desktop (1280px+). Sidebar collapses on smaller screens.
16. **Correlation IDs** — The API client should generate a `x-correlation-id` header for every request to enable distributed tracing.

### Common pitfalls:

- **Do NOT** use `useEffect` for data fetching — Use TanStack Query.
- **Do NOT** store server state in React state — TanStack Query is the cache.
- **Do NOT** hardcode API URLs — Use environment variables via `import.meta.env`.
- **Do NOT** use `localStorage` for app state — Only for theme preference and MSAL token cache.
- **Do NOT** bypass TypeScript with `as any` — Fix the types properly.
- **Do NOT** create new UI primitives — Use shadcn/ui and extend via `cn()` utility.
- **Do NOT** forget loading and error states — Every `useQuery` must handle `isLoading`, `isError`, and `data` states.
- **Do NOT** import from other features — Features should be independent. Shared code goes in `src/components/` or `src/lib/`.

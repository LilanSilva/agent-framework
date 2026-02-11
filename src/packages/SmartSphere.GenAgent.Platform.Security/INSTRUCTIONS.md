# SmartSphere.GenAgent.Platform.Security — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.Security package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.Security** provides authentication, authorization, tenant isolation, and secrets management for the SmartSphere.GenAgent Multi-Agent Platform. Every service uses this package to validate JWTs, enforce role-based access, extract tenant context, and retrieve secrets from Azure Key Vault.

### Core Responsibilities

| Capability | Description |
|---|---|
| JWT Validation | Azure AD / Entra ID JWT bearer token validation |
| Role-Based Authorization | Policies for SuperAdmin, TenantAdmin, Viewer roles |
| Tenant Context | `ITenantContextAccessor` — extracts tenant ID from JWT claims |
| Current User | `ICurrentUserAccessor` — provides UserId, Email, Roles, TenantId |
| API Key Authentication | Service-to-service authentication via API keys in gRPC metadata |
| Secret Management | Azure Key Vault client wrapper (`ISecretProvider`) |
| Data Encryption | Encrypt/decrypt helpers for sensitive fields at rest |
| CORS Configuration | Standardized CORS policy for gateway and public APIs |

### Security Model

```
External Clients (Browser, Mobile)
    │
    ├── JWT Bearer Token (Azure AD / Entra ID)
    │       │
    │       └── Gateway validates JWT → extracts claims → propagates to downstream services
    │
Service-to-Service (Internal gRPC)
    │
    ├── API Key in gRPC metadata (X-Api-Key header)
    │       │
    │       └── ServiceAuthInterceptor validates API key
    │
Secrets
    │
    └── Azure Key Vault → ISecretProvider → connection strings, API keys, encryption keys
```

---

## 2. Architecture & Design Patterns

### Authentication Flow

```
1. Client sends JWT in Authorization header
2. ASP.NET Core JWT Bearer middleware validates token against Azure AD
3. Claims principal is created with roles, tenant ID, user ID
4. ITenantContextAccessor / ICurrentUserAccessor read from ClaimsPrincipal
5. Authorization policies enforce role requirements per endpoint
```

### Multi-Tenant Isolation

Every request carries a tenant ID in the JWT. Services use `ITenantContextAccessor` to scope all data operations to the current tenant:

```
JWT Claims → { "tenant_id": "abc-123", "sub": "user-456", "role": "TenantAdmin" }
    │
    ├── ITenantContextAccessor.TenantId → "abc-123"
    ├── ICurrentUserAccessor.UserId → "user-456"
    ├── ICurrentUserAccessor.Roles → ["TenantAdmin"]
    │
    └── All repository queries auto-filter by TenantId
```

### Secret Provider Pattern

```
ISecretProvider
    │
    ├── GetSecretAsync("ConnectionStrings--AgentDb")  → cached connection string
    ├── GetSecretAsync("ApiKeys--ModelRouter")         → API key
    │
    └── Azure Key Vault
            │
            ├── In-memory cache (configurable TTL, default 5 min)
            └── Fallback: IConfiguration (for local development)
```

---

## 3. Complete Technology Stack

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>13</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PackageId>SmartSphere.GenAgent.Platform.Security</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="10.0.0" />
    <PackageReference Include="Microsoft.Identity.Web" Version="3.5.0" />
    <PackageReference Include="Azure.Identity" Version="1.13.1" />
    <PackageReference Include="Azure.Security.KeyVault.Secrets" Version="4.7.0" />
    <PackageReference Include="Azure.Extensions.AspNetCore.Configuration.Secrets" Version="1.4.0" />
    <PackageReference Include="Microsoft.AspNetCore.DataProtection" Version="10.0.0" />
    <PackageReference Include="Grpc.AspNetCore" Version="2.67.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\SmartSphere.GenAgent.Platform.Common.csproj" />
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| Microsoft.AspNetCore.Authentication.JwtBearer | 10.0.0 | JWT bearer token authentication |
| Microsoft.Identity.Web | 3.5.0 | Azure AD / Entra ID integration |
| Azure.Identity | 1.13.1 | Managed identity and credential chain |
| Azure.Security.KeyVault.Secrets | 4.7.0 | Azure Key Vault secrets client |
| Azure.Extensions.AspNetCore.Configuration.Secrets | 1.4.0 | Key Vault configuration provider |
| Microsoft.AspNetCore.DataProtection | 10.0.0 | Data encryption/decryption helpers |
| Grpc.AspNetCore | 2.67.0 | gRPC interceptors for service auth |
| **Platform.Common** | (project ref) | `ClaimTypes`, `HeaderNames`, common exceptions |

---

## 4. Public API Surface

### 4.1 ITenantContextAccessor

```csharp
/// <summary>
/// Provides access to the current tenant context extracted from JWT claims.
/// </summary>
public interface ITenantContextAccessor
{
    /// <summary>Current tenant ID from JWT. Throws if not available.</summary>
    Guid TenantId { get; }

    /// <summary>Current tenant ID or null if not in a tenant context.</summary>
    Guid? TenantIdOrDefault { get; }

    /// <summary>Whether a valid tenant context exists.</summary>
    bool HasTenantContext { get; }
}
```

### 4.2 ICurrentUserAccessor

```csharp
/// <summary>
/// Provides access to the current authenticated user's identity.
/// </summary>
public interface ICurrentUserAccessor
{
    string UserId { get; }
    string Email { get; }
    string DisplayName { get; }
    Guid TenantId { get; }
    IReadOnlyList<string> Roles { get; }
    bool IsInRole(string role);
    bool IsSuperAdmin { get; }
    bool IsTenantAdmin { get; }
    string? IpAddress { get; }
}
```

### 4.3 Authorization Roles & Policies

```csharp
public static class PlatformRoles
{
    public const string SuperAdmin = "SuperAdmin";
    public const string TenantAdmin = "TenantAdmin";
    public const string Viewer = "Viewer";
}

public static class PlatformPolicies
{
    public const string RequireSuperAdmin = "RequireSuperAdmin";
    public const string RequireTenantAdmin = "RequireTenantAdmin";
    public const string RequireViewer = "RequireViewer";
    public const string RequireTenantAdminOrAbove = "RequireTenantAdminOrAbove";
}
```

### 4.4 API Key Authentication (Service-to-Service)

```csharp
/// <summary>
/// Server-side gRPC interceptor that validates API keys from metadata.
/// Used for service-to-service authentication.
/// </summary>
public sealed class ServiceAuthInterceptor : Interceptor
{
    // Reads "X-Api-Key" from gRPC metadata
    // Validates against configured service API keys
    // Rejects with Status.Unauthenticated if invalid
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation);
}

/// <summary>
/// Client-side gRPC interceptor that attaches API key to outgoing calls.
/// </summary>
public sealed class ApiKeyInterceptor : Interceptor
{
    // Attaches "X-Api-Key" to gRPC metadata on every outgoing call
    public override AsyncUnaryCall<TResponse> AsyncUnaryCall<TRequest, TResponse>(
        TRequest request,
        ClientInterceptorContext<TRequest, TResponse> context,
        AsyncUnaryCallContinuation<TRequest, TResponse> continuation);
}
```

### 4.5 ISecretProvider (Azure Key Vault)

```csharp
/// <summary>
/// Provides access to secrets stored in Azure Key Vault with caching.
/// </summary>
public interface ISecretProvider
{
    /// <summary>Gets a secret value by name. Returns cached value if available.</summary>
    Task<string> GetSecretAsync(string secretName, CancellationToken ct = default);

    /// <summary>Gets a secret value or null if not found.</summary>
    Task<string?> GetSecretOrDefaultAsync(string secretName, CancellationToken ct = default);

    /// <summary>Invalidates the cache for a specific secret.</summary>
    void InvalidateCache(string secretName);

    /// <summary>Invalidates the entire secret cache.</summary>
    void InvalidateAll();
}
```

### 4.6 Data Encryption Helpers

```csharp
/// <summary>
/// Encrypt/decrypt sensitive fields using ASP.NET Core Data Protection.
/// </summary>
public interface IDataEncryptor
{
    /// <summary>Encrypts a plaintext string.</summary>
    string Encrypt(string plainText);

    /// <summary>Decrypts a ciphertext string.</summary>
    string Decrypt(string cipherText);

    /// <summary>Encrypts sensitive fields in an object based on [Encrypted] attribute.</summary>
    T EncryptFields<T>(T obj) where T : class;

    /// <summary>Decrypts sensitive fields in an object based on [Encrypted] attribute.</summary>
    T DecryptFields<T>(T obj) where T : class;
}

/// <summary>
/// Marks a string property as requiring encryption at rest.
/// </summary>
[AttributeUsage(AttributeTargets.Property)]
public sealed class EncryptedAttribute : Attribute { }
```

### 4.7 CORS Configuration

```csharp
public sealed class CorsOptions
{
    public string[] AllowedOrigins { get; set; } = [];
    public string[] AllowedMethods { get; set; } = ["GET", "POST", "PUT", "DELETE", "PATCH"];
    public string[] AllowedHeaders { get; set; } = ["Authorization", "Content-Type", "X-Correlation-Id", "X-Tenant-Id"];
    public bool AllowCredentials { get; set; } = true;
    public int MaxAgeSeconds { get; set; } = 3600;
}
```

### 4.8 Extension Methods

```csharp
public static class SecurityServiceCollectionExtensions
{
    /// <summary>
    /// Registers JWT authentication, authorization policies, tenant context,
    /// current user accessor, API key validation, CORS, and data encryption.
    /// </summary>
    public static IServiceCollection AddPlatformSecurity(
        this IServiceCollection services,
        IConfiguration configuration);

    /// <summary>
    /// Registers Azure Key Vault as a configuration source and ISecretProvider.
    /// </summary>
    public static WebApplicationBuilder AddPlatformKeyVault(
        this WebApplicationBuilder builder);
}

public static class SecurityApplicationBuilderExtensions
{
    /// <summary>
    /// Adds authentication and authorization middleware.
    /// Call AFTER UsePlatformObservability(), BEFORE MapControllers/MapGrpcService.
    /// </summary>
    public static IApplicationBuilder UsePlatformSecurity(this IApplicationBuilder app);
}
```

---

## 5. Configuration & Registration

### Service Registration

```csharp
// Program.cs of consuming service
var builder = WebApplication.CreateBuilder(args);

builder.AddPlatformKeyVault();                              // Key Vault config source
builder.Services.AddPlatformSecurity(builder.Configuration); // Auth, authz, tenant, user

var app = builder.Build();

app.UsePlatformObservability(); // first
app.UsePlatformSecurity();     // second — after observability, before routing
app.MapControllers();
app.MapGrpcService<AgentGrpcService>();
```

### What AddPlatformSecurity Registers

```csharp
public static IServiceCollection AddPlatformSecurity(
    this IServiceCollection services,
    IConfiguration configuration)
{
    // JWT Bearer Authentication (Azure AD / Entra ID)
    services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddMicrosoftIdentityWebApi(configuration.GetSection("AzureAd"));

    // Authorization Policies
    services.AddAuthorization(options =>
    {
        options.AddPolicy(PlatformPolicies.RequireSuperAdmin,
            policy => policy.RequireRole(PlatformRoles.SuperAdmin));
        options.AddPolicy(PlatformPolicies.RequireTenantAdmin,
            policy => policy.RequireRole(PlatformRoles.TenantAdmin));
        options.AddPolicy(PlatformPolicies.RequireViewer,
            policy => policy.RequireRole(PlatformRoles.Viewer));
        options.AddPolicy(PlatformPolicies.RequireTenantAdminOrAbove,
            policy => policy.RequireRole(PlatformRoles.TenantAdmin, PlatformRoles.SuperAdmin));
    });

    // Tenant and User accessors
    services.AddHttpContextAccessor();
    services.AddScoped<ITenantContextAccessor, TenantContextAccessor>();
    services.AddScoped<ICurrentUserAccessor, CurrentUserAccessor>();

    // API Key auth
    services.Configure<ServiceAuthOptions>(configuration.GetSection("ServiceAuth"));
    services.AddSingleton<ServiceAuthInterceptor>();
    services.AddSingleton<ApiKeyInterceptor>();

    // Data encryption
    services.AddDataProtection();
    services.AddSingleton<IDataEncryptor, DataEncryptor>();

    // CORS
    services.Configure<CorsOptions>(configuration.GetSection("Cors"));
    services.AddCors(options =>
    {
        var corsConfig = configuration.GetSection("Cors").Get<CorsOptions>() ?? new();
        options.AddDefaultPolicy(policy =>
        {
            policy.WithOrigins(corsConfig.AllowedOrigins)
                  .WithMethods(corsConfig.AllowedMethods)
                  .WithHeaders(corsConfig.AllowedHeaders)
                  .SetPreflightMaxAge(TimeSpan.FromSeconds(corsConfig.MaxAgeSeconds));
            if (corsConfig.AllowCredentials) policy.AllowCredentials();
        });
    });

    return services;
}
```

### Configuration (appsettings.json)

```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "your-azure-tenant-id",
    "ClientId": "your-client-id",
    "Audience": "api://smartsphere-genagent"
  },
  "ServiceAuth": {
    "ApiKeys": {
      "agent-service": "secret-api-key-for-agent-service",
      "runtime-service": "secret-api-key-for-runtime-service"
    }
  },
  "Cors": {
    "AllowedOrigins": ["https://app.smartsphere.com", "https://admin.smartsphere.com"],
    "AllowCredentials": true,
    "MaxAgeSeconds": 3600
  },
  "KeyVault": {
    "VaultUri": "https://smartsphere-genagent.vault.azure.net/"
  }
}
```

---

## 6. Usage Examples

### 6.1 Protecting API Endpoints with Policies

```csharp
[ApiController]
[Route("api/v1/tenants")]
[Authorize] // all endpoints require authentication
public class TenantController(ITenantContextAccessor tenantContext) : ControllerBase
{
    [HttpGet]
    [Authorize(Policy = PlatformPolicies.RequireViewer)]
    public async Task<IActionResult> GetTenants() { /* ... */ }

    [HttpPost]
    [Authorize(Policy = PlatformPolicies.RequireSuperAdmin)]
    public async Task<IActionResult> CreateTenant(CreateTenantRequest request) { /* ... */ }

    [HttpPut("{id}")]
    [Authorize(Policy = PlatformPolicies.RequireTenantAdminOrAbove)]
    public async Task<IActionResult> UpdateTenant(Guid id, UpdateTenantRequest request) { /* ... */ }
}
```

### 6.2 Accessing Current User and Tenant Context

```csharp
public class AgentService(
    ICurrentUserAccessor currentUser,
    ITenantContextAccessor tenantContext,
    ILogger<AgentService> logger)
{
    public async Task<Result<Agent>> CreateAgentAsync(CreateAgentCommand command, CancellationToken ct)
    {
        // Auto-scope to current tenant
        var tenantId = tenantContext.TenantId;

        logger.LogInformation(
            "User {UserId} ({Email}) creating agent for tenant {TenantId}",
            currentUser.UserId,
            currentUser.Email,
            tenantId);

        // Check tenant-specific permissions
        if (!currentUser.IsTenantAdmin && !currentUser.IsSuperAdmin)
            return Result<Agent>.Failure(Error.Forbidden("Only admins can create agents."));

        var agent = new Agent(command.Name, tenantId, command.Description)
        {
            CreatedBy = currentUser.UserId
        };

        // ...
    }
}
```

### 6.3 Using ISecretProvider

```csharp
public class LlmClientFactory(ISecretProvider secretProvider)
{
    public async Task<HttpClient> CreateClientAsync(string provider, CancellationToken ct)
    {
        var apiKey = await secretProvider.GetSecretAsync($"LlmKeys--{provider}", ct);

        var client = new HttpClient();
        client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiKey);
        return client;
    }
}
```

### 6.4 Encrypting Sensitive Data

```csharp
public class ApiKeyEntity : AuditableEntity
{
    public required string Name { get; set; }

    [Encrypted]
    public required string KeyValue { get; set; }

    public required Guid TenantId { get; set; }
}

// When saving
var entity = new ApiKeyEntity { Name = "Production", KeyValue = "sk-abc123", TenantId = tenantId };
_encryptor.EncryptFields(entity);  // KeyValue is now encrypted
_repository.Add(entity);

// When reading
var entity = await _repository.GetByIdAsync(id, ct);
_encryptor.DecryptFields(entity);  // KeyValue is now plaintext
```

### 6.5 Service-to-Service API Key Auth (gRPC)

```csharp
// Server-side: protect gRPC service with API key
builder.Services.AddGrpc(options =>
{
    options.Interceptors.Add<ServiceAuthInterceptor>();
});

// Client-side: attach API key to outgoing gRPC calls
builder.Services.AddGrpcClient<AgentService.AgentServiceClient>(options =>
{
    options.Address = new Uri("https://agent-service:5001");
})
.AddInterceptor<ApiKeyInterceptor>();
```

### 6.6 Azure Key Vault Setup

```csharp
// Program.cs — adds Key Vault as configuration source
var builder = WebApplication.CreateBuilder(args);
builder.AddPlatformKeyVault(); // reads KeyVault:VaultUri from config
// Now IConfiguration includes all Key Vault secrets
// ISecretProvider is also registered for programmatic access
```

---

## 7. Integration with Other Platform Packages

| Package | Integration |
|---|---|
| **Platform.Common** | Uses `ClaimTypes`, `HeaderNames`, common exceptions (`ForbiddenException`, `NotFoundException`) |
| **Platform.Observability** | Log enrichers read claims set by this package (TenantId, UserId) |
| **Platform.AuditLog** | `ICurrentUserAccessor` provides user context for audit entries |
| **Platform.CostTracking** | `ITenantContextAccessor` provides tenant context for cost attribution |
| **Platform.gRPC** | `ServiceAuthInterceptor` and `ApiKeyInterceptor` are used by gRPC infrastructure |
| **Platform.Messaging** | N/A — messaging does not directly use security (messages carry their own context) |
| **Platform.Data** | Connection strings retrieved via `ISecretProvider` from Key Vault |

### Dependency Direction

```
Platform.Common
    ↑
Platform.Security  (depends on Common only)
    ↑
Platform.Observability, Platform.AuditLog, Platform.CostTracking, Platform.gRPC, all services
```

---

## 8. Error Handling

### Authentication Errors

| Scenario | HTTP Status | gRPC Status | Behavior |
|---|---|---|---|
| Missing/invalid JWT | 401 | Unauthenticated | Standard ASP.NET Core JWT handler response |
| Expired JWT | 401 | Unauthenticated | Token refresh required by client |
| Insufficient role | 403 | PermissionDenied | Authorization policy rejects |
| Invalid API key (gRPC) | — | Unauthenticated | `ServiceAuthInterceptor` rejects |
| Missing tenant claim | 400 | InvalidArgument | `ITenantContextAccessor` throws |

### Secret Provider Errors

| Scenario | Behavior |
|---|---|
| Key Vault unavailable | Throws `SecretProviderException` — service cannot start without secrets |
| Secret not found | Returns null from `GetSecretOrDefaultAsync`, throws from `GetSecretAsync` |
| Cache expired, Key Vault slow | Returns stale cached value, refreshes in background |

### Data Encryption Errors

| Scenario | Behavior |
|---|---|
| Encryption key rotated | Old data can still be decrypted (Data Protection handles key rotation) |
| Corrupt ciphertext | Throws `CryptographicException` — logged, not swallowed |

---

## 9. Testing Strategy

### 9.1 Testing with Fake User/Tenant Context

```csharp
public sealed class FakeCurrentUserAccessor : ICurrentUserAccessor
{
    public string UserId { get; set; } = "test-user";
    public string Email { get; set; } = "test@example.com";
    public string DisplayName { get; set; } = "Test User";
    public Guid TenantId { get; set; } = Guid.NewGuid();
    public IReadOnlyList<string> Roles { get; set; } = [PlatformRoles.TenantAdmin];
    public bool IsInRole(string role) => Roles.Contains(role);
    public bool IsSuperAdmin => IsInRole(PlatformRoles.SuperAdmin);
    public bool IsTenantAdmin => IsInRole(PlatformRoles.TenantAdmin);
    public string? IpAddress { get; set; } = "127.0.0.1";
}

public sealed class FakeTenantContextAccessor : ITenantContextAccessor
{
    public Guid TenantId { get; set; } = Guid.NewGuid();
    public Guid? TenantIdOrDefault => TenantId;
    public bool HasTenantContext => true;
}
```

### 9.2 Testing Authorization Policies

```csharp
[Fact]
public async Task CreateTenant_WithViewerRole_ShouldReturn403()
{
    var client = _factory.CreateClient();
    client.SetFakeAuth(roles: [PlatformRoles.Viewer]);

    var response = await client.PostAsJsonAsync("/api/v1/tenants", new { Name = "Test" });

    response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
}

[Fact]
public async Task CreateTenant_WithSuperAdmin_ShouldReturn201()
{
    var client = _factory.CreateClient();
    client.SetFakeAuth(roles: [PlatformRoles.SuperAdmin]);

    var response = await client.PostAsJsonAsync("/api/v1/tenants", new { Name = "Test" });

    response.StatusCode.Should().Be(HttpStatusCode.Created);
}
```

### 9.3 Testing ServiceAuthInterceptor

```csharp
[Fact]
public async Task ServiceAuthInterceptor_WithValidApiKey_ShouldPass()
{
    var options = Options.Create(new ServiceAuthOptions
    {
        ApiKeys = new() { ["agent-service"] = "valid-key" }
    });
    var interceptor = new ServiceAuthInterceptor(options, Mock.Of<ILogger<ServiceAuthInterceptor>>());

    var context = CreateServerCallContext(metadata: new Metadata
    {
        { HeaderNames.ApiKey, "valid-key" }
    });

    var result = await interceptor.UnaryServerHandler(request, context, continuation);
    // Should not throw
}

[Fact]
public async Task ServiceAuthInterceptor_WithInvalidApiKey_ShouldThrow()
{
    var interceptor = CreateInterceptor();
    var context = CreateServerCallContext(metadata: new Metadata
    {
        { HeaderNames.ApiKey, "wrong-key" }
    });

    var act = () => interceptor.UnaryServerHandler(request, context, continuation);

    await act.Should().ThrowAsync<RpcException>()
        .Where(e => e.StatusCode == StatusCode.Unauthenticated);
}
```

### 9.4 Testing ISecretProvider

```csharp
public sealed class FakeSecretProvider : ISecretProvider
{
    private readonly Dictionary<string, string> _secrets = [];

    public void SetSecret(string name, string value) => _secrets[name] = value;

    public Task<string> GetSecretAsync(string secretName, CancellationToken ct = default) =>
        _secrets.TryGetValue(secretName, out var value)
            ? Task.FromResult(value)
            : throw new KeyNotFoundException($"Secret '{secretName}' not found.");

    public Task<string?> GetSecretOrDefaultAsync(string secretName, CancellationToken ct = default) =>
        Task.FromResult(_secrets.GetValueOrDefault(secretName));

    public void InvalidateCache(string secretName) { }
    public void InvalidateAll() { }
}
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.Security</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Authentication, authorization, and secrets management for SmartSphere.GenAgent</Description>
  <PackageTags>smartsphere;genagent;security;auth;keyvault;jwt</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Bug fix in token validation | Patch | 1.0.0 → 1.0.1 |
| New authorization policy | Minor | 1.0.1 → 1.1.0 |
| Breaking change to ICurrentUserAccessor | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
dotnet pack src/packages/SmartSphere.GenAgent.Platform.Security -c Release -o ./artifacts
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.Security.*.nupkg --source "SmartSphereFeed"
```

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.Security/
├── Authentication/
│   ├── JwtBearerSetup.cs
│   └── ServiceAuthOptions.cs
├── Authorization/
│   ├── PlatformPolicies.cs
│   └── PlatformRoles.cs
├── Context/
│   ├── CurrentUserAccessor.cs
│   ├── ICurrentUserAccessor.cs
│   ├── ITenantContextAccessor.cs
│   └── TenantContextAccessor.cs
├── Cors/
│   └── CorsOptions.cs
├── Encryption/
│   ├── DataEncryptor.cs
│   ├── EncryptedAttribute.cs
│   └── IDataEncryptor.cs
├── Interceptors/
│   ├── ApiKeyInterceptor.cs
│   └── ServiceAuthInterceptor.cs
├── KeyVault/
│   ├── ISecretProvider.cs
│   ├── KeyVaultSecretProvider.cs
│   └── KeyVaultOptions.cs
├── SecurityApplicationBuilderExtensions.cs
└── SecurityServiceCollectionExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Accessors | `I*Accessor` | `ITenantContextAccessor`, `ICurrentUserAccessor` |
| Interceptors | `*Interceptor` | `ServiceAuthInterceptor`, `ApiKeyInterceptor` |
| Policies | Static constants | `PlatformPolicies.RequireSuperAdmin` |
| Roles | Static constants | `PlatformRoles.TenantAdmin` |

### Coding Rules

- JWT validation uses `Microsoft.Identity.Web` — do not implement custom JWT parsing.
- All secret access goes through `ISecretProvider` — never read Key Vault directly.
- Tenant isolation is enforced at the accessor level — services cannot access other tenants' data.
- API keys are never logged, even at Debug level.
- `ICurrentUserAccessor` returns "system" for background jobs where no user context exists.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Security-critical** — any change to JWT validation, authorization policies, or API key validation is high-risk. Test extensively.
2. **Tenant isolation** — `ITenantContextAccessor` is the foundation of multi-tenant data isolation. Any bugs here could expose data across tenants.
3. **Secret caching** — `ISecretProvider` caches secrets. Ensure cache invalidation works correctly on key rotation.
4. **Data Protection keys** — encryption uses ASP.NET Core Data Protection. Key storage must be configured (Azure Blob Storage in production).

### When Using This Package from a Service

1. **Call `AddPlatformKeyVault()` first** (before other registrations that need secrets).
2. **Call `AddPlatformSecurity(configuration)` to register all auth services**.
3. **Call `UsePlatformSecurity()` after `UsePlatformObservability()` in the middleware pipeline**.
4. **Decorate controllers with `[Authorize]`** and use `PlatformPolicies` for role-based access.
5. **Inject `ITenantContextAccessor`** to scope data queries to the current tenant.
6. **Inject `ICurrentUserAccessor`** to get user identity for audit, logging, and business logic.
7. **Inject `ISecretProvider`** to retrieve secrets programmatically (connection strings, API keys).

### Common Mistakes to Avoid

- Do NOT hard-code API keys or secrets — always use `ISecretProvider`.
- Do NOT bypass `ITenantContextAccessor` to access another tenant's data.
- Do NOT log JWT tokens, API keys, or secret values.
- Do NOT implement custom JWT validation — use `Microsoft.Identity.Web`.
- Do NOT skip `[Authorize]` on admin endpoints.
- Do NOT use `ICurrentUserAccessor` in singleton services — it depends on `HttpContext`.

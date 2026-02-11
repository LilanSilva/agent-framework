# SmartSphere.GenAgent.Platform.Observability — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.Observability package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.Observability** provides standardized logging, metrics, distributed tracing, and health check infrastructure for the SmartSphere.GenAgent Multi-Agent Platform. Every service uses this package to ensure consistent, correlated observability across all HTTP, gRPC, and Service Bus interactions.

### Core Responsibilities

| Capability | Description |
|---|---|
| Structured Logging | Serilog configuration with console + Application Insights sinks |
| Correlation ID Propagation | HTTP middleware + gRPC interceptor that propagates `X-Correlation-Id` |
| Log Enrichment | Automatic enrichment with TenantId, UserId, ServiceName, CorrelationId |
| Application Insights | Integration with Azure Application Insights for telemetry |
| Health Check Formatting | Standardized JSON health check response across all services |
| Performance Logging | Middleware that logs request duration and flags slow requests |
| Diagnostic Activity | Helpers for creating custom `System.Diagnostics.Activity` spans |

---

## 2. Architecture & Design Patterns

### Correlation ID Flow

Every request entering the platform gets a correlation ID that propagates across all service-to-service calls:

```
Client Request (X-Correlation-Id: abc-123 or auto-generated)
    │
    ├── HTTP Middleware → extracts/generates correlation ID → stores in ICorrelationIdAccessor
    │       │
    │       ├── Log enricher attaches correlation ID to every Serilog log entry
    │       │
    │       ├── gRPC client interceptor → propagates correlation ID in gRPC metadata
    │       │       │
    │       │       └── gRPC server interceptor → extracts correlation ID from metadata
    │       │
    │       └── Service Bus publisher → attaches correlation ID to message properties
    │               │
    │               └── Service Bus subscriber → extracts correlation ID from message
    │
    └── Response header: X-Correlation-Id: abc-123
```

### Middleware Pipeline Order

```
1. CorrelationIdMiddleware          ← first: establish correlation context
2. PerformanceLoggingMiddleware     ← second: wrap entire request for timing
3. [ASP.NET Core pipeline]
4. Controller/gRPC handler
```

### Log Enrichment Strategy

All log entries are automatically enriched with contextual properties using Serilog enrichers:

```json
{
  "Timestamp": "2026-02-11T10:30:00Z",
  "Level": "Information",
  "Message": "Agent created successfully",
  "Properties": {
    "CorrelationId": "abc-123",
    "TenantId": "tenant-456",
    "UserId": "user-789",
    "ServiceName": "agent-service",
    "RequestPath": "/api/v1/agents",
    "MachineName": "pod-xyz"
  }
}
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
    <PackageId>SmartSphere.GenAgent.Platform.Observability</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageReference Include="Serilog.Sinks.Console" Version="6.0.0" />
    <PackageReference Include="Serilog.Sinks.ApplicationInsights" Version="4.0.0" />
    <PackageReference Include="Serilog.Enrichers.Environment" Version="3.0.1" />
    <PackageReference Include="Serilog.Enrichers.Thread" Version="4.0.0" />
    <PackageReference Include="Serilog.Expressions" Version="5.0.0" />
    <PackageReference Include="Microsoft.ApplicationInsights.AspNetCore" Version="2.23.0" />
    <PackageReference Include="AspNetCore.HealthChecks.UI.Client" Version="9.0.0" />
    <PackageReference Include="Microsoft.Extensions.Diagnostics.HealthChecks" Version="10.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\SmartSphere.GenAgent.Platform.Common.csproj" />
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| Serilog.AspNetCore | 9.0.0 | Structured logging integration with ASP.NET Core |
| Serilog.Sinks.Console | 6.0.0 | Console output sink for local dev and container logs |
| Serilog.Sinks.ApplicationInsights | 4.0.0 | Azure Application Insights telemetry sink |
| Serilog.Enrichers.Environment | 3.0.1 | Machine name, environment enrichment |
| Serilog.Enrichers.Thread | 4.0.0 | Thread ID enrichment |
| Serilog.Expressions | 5.0.0 | Expression-based log filtering |
| Microsoft.ApplicationInsights.AspNetCore | 2.23.0 | Application Insights SDK |
| AspNetCore.HealthChecks.UI.Client | 9.0.0 | Health check JSON response writer |
| Microsoft.Extensions.Diagnostics.HealthChecks | 10.0.0 | Health check framework |
| **Platform.Common** | (project ref) | `HeaderNames`, `ServiceNames`, `ClaimTypes` constants |

---

## 4. Public API Surface

### 4.1 Correlation ID Infrastructure

```csharp
// ── ICorrelationIdAccessor ─────────────────────────────────
public interface ICorrelationIdAccessor
{
    string? CorrelationId { get; set; }
}

// ── Implementation (AsyncLocal-backed) ─────────────────────
public sealed class CorrelationIdAccessor : ICorrelationIdAccessor
{
    private static readonly AsyncLocal<string?> _correlationId = new();
    public string? CorrelationId
    {
        get => _correlationId.Value;
        set => _correlationId.Value = value;
    }
}

// ── HTTP Middleware ─────────────────────────────────────────
public sealed class CorrelationIdMiddleware : IMiddleware
{
    // Extracts X-Correlation-Id from request headers (or generates new GUID)
    // Sets it on ICorrelationIdAccessor
    // Adds it to the response headers
    public async Task InvokeAsync(HttpContext context, RequestDelegate next);
}
```

### 4.2 Serilog Configuration Builder

```csharp
public static class SerilogConfigurationExtensions
{
    /// <summary>
    /// Configures Serilog with platform-standard settings: console sink, Application Insights sink,
    /// environment enrichment, and structured output formatting.
    /// </summary>
    public static LoggerConfiguration ConfigurePlatformLogging(
        this LoggerConfiguration loggerConfig,
        IConfiguration configuration,
        string serviceName);
}
```

### 4.3 Log Enrichers

```csharp
// ── CorrelationIdEnricher ──────────────────────────────────
public sealed class CorrelationIdEnricher(ICorrelationIdAccessor accessor) : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        if (accessor.CorrelationId is not null)
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("CorrelationId", accessor.CorrelationId));
    }
}

// ── TenantIdEnricher ───────────────────────────────────────
public sealed class TenantIdEnricher(IHttpContextAccessor httpContextAccessor) : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var tenantId = httpContextAccessor.HttpContext?.User?.FindFirst(ClaimTypes.TenantId)?.Value;
        if (tenantId is not null)
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("TenantId", tenantId));
    }
}

// ── UserIdEnricher ─────────────────────────────────────────
public sealed class UserIdEnricher(IHttpContextAccessor httpContextAccessor) : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var userId = httpContextAccessor.HttpContext?.User?.FindFirst(ClaimTypes.UserId)?.Value;
        if (userId is not null)
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("UserId", userId));
    }
}

// ── ServiceNameEnricher ────────────────────────────────────
public sealed class ServiceNameEnricher(string serviceName) : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("ServiceName", serviceName));
    }
}
```

### 4.4 Performance Logging Middleware

```csharp
public sealed class PerformanceLoggingMiddleware : IMiddleware
{
    private readonly ILogger<PerformanceLoggingMiddleware> _logger;
    private readonly PerformanceLoggingOptions _options;

    // Logs request duration; emits Warning if request exceeds SlowRequestThreshold
    public async Task InvokeAsync(HttpContext context, RequestDelegate next);
}

public sealed class PerformanceLoggingOptions
{
    /// <summary>Requests exceeding this threshold are logged at Warning level. Default: 500ms.</summary>
    public TimeSpan SlowRequestThreshold { get; set; } = TimeSpan.FromMilliseconds(500);

    /// <summary>Paths to exclude from performance logging (e.g., /health). Default includes /health, /ready.</summary>
    public HashSet<string> ExcludedPaths { get; set; } = ["/health", "/ready", "/liveness"];
}
```

### 4.5 Diagnostic Activity Helpers

```csharp
public static class DiagnosticActivityHelper
{
    private static readonly ActivitySource ActivitySource = new("SmartSphere.GenAgent");

    /// <summary>
    /// Starts a new Activity (distributed tracing span) with the given name and optional tags.
    /// </summary>
    public static Activity? StartActivity(
        string operationName,
        ActivityKind kind = ActivityKind.Internal,
        IEnumerable<KeyValuePair<string, object?>>? tags = null);

    /// <summary>
    /// Adds standard platform tags to an activity (TenantId, CorrelationId, etc.).
    /// </summary>
    public static Activity? AddPlatformTags(this Activity? activity,
        string? tenantId = null,
        string? correlationId = null,
        string? userId = null);
}
```

### 4.6 Health Check Response Formatter

```csharp
public static class HealthCheckExtensions
{
    /// <summary>
    /// Maps health check endpoint with standardized JSON response.
    /// </summary>
    public static IEndpointConventionBuilder MapPlatformHealthChecks(this IEndpointRouteBuilder endpoints);
}
```

Standard response format:

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0234567",
  "entries": {
    "sqlserver": {
      "status": "Healthy",
      "duration": "00:00:00.0123456",
      "description": null,
      "data": {}
    },
    "redis": {
      "status": "Healthy",
      "duration": "00:00:00.0098765",
      "description": null,
      "data": {}
    }
  }
}
```

---

## 5. Configuration & Registration

### Primary Extension Method

```csharp
// In Program.cs of consuming service
var builder = WebApplication.CreateBuilder(args);

// Add platform observability — configures Serilog, correlation ID, enrichers, App Insights
builder.AddPlatformObservability("agent-service");

var app = builder.Build();

// Use middleware (order matters!)
app.UsePlatformObservability();

// Map health checks
app.MapPlatformHealthChecks();
```

### Extension Method Implementations

```csharp
public static class ObservabilityExtensions
{
    /// <summary>
    /// Registers all observability services: Serilog, correlation ID accessor, log enrichers,
    /// Application Insights, and performance logging middleware.
    /// </summary>
    public static WebApplicationBuilder AddPlatformObservability(
        this WebApplicationBuilder builder,
        string serviceName)
    {
        // Configure Serilog
        builder.Host.UseSerilog((context, services, loggerConfig) =>
        {
            loggerConfig.ConfigurePlatformLogging(context.Configuration, serviceName);
        });

        // Register correlation ID
        builder.Services.AddSingleton<ICorrelationIdAccessor, CorrelationIdAccessor>();
        builder.Services.AddTransient<CorrelationIdMiddleware>();

        // Register enrichers
        builder.Services.AddTransient<ILogEventEnricher, CorrelationIdEnricher>();
        builder.Services.AddTransient<ILogEventEnricher, TenantIdEnricher>();
        builder.Services.AddTransient<ILogEventEnricher, UserIdEnricher>();
        builder.Services.AddSingleton<ILogEventEnricher>(new ServiceNameEnricher(serviceName));

        // Register performance middleware
        builder.Services.AddTransient<PerformanceLoggingMiddleware>();
        builder.Services.Configure<PerformanceLoggingOptions>(
            builder.Configuration.GetSection("Observability:Performance"));

        // Application Insights
        builder.Services.AddApplicationInsightsTelemetry(options =>
        {
            options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
        });

        return builder;
    }

    /// <summary>
    /// Adds observability middleware to the HTTP pipeline.
    /// Must be called early in the pipeline — before auth, routing, etc.
    /// </summary>
    public static IApplicationBuilder UsePlatformObservability(this IApplicationBuilder app)
    {
        app.UseMiddleware<CorrelationIdMiddleware>();
        app.UseMiddleware<PerformanceLoggingMiddleware>();
        app.UseSerilogRequestLogging(options =>
        {
            options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
            {
                diagnosticContext.Set("TenantId",
                    httpContext.User?.FindFirst(ClaimTypes.TenantId)?.Value ?? "unknown");
                diagnosticContext.Set("UserId",
                    httpContext.User?.FindFirst(ClaimTypes.UserId)?.Value ?? "anonymous");
            };
        });
        return app;
    }
}
```

### Configuration (appsettings.json)

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "System.Net.Http.HttpClient": "Warning",
        "Grpc": "Warning"
      }
    }
  },
  "ApplicationInsights": {
    "ConnectionString": "InstrumentationKey=xxx;IngestionEndpoint=https://xxx.in.applicationinsights.azure.com/"
  },
  "Observability": {
    "Performance": {
      "SlowRequestThreshold": "00:00:00.500"
    }
  }
}
```

---

## 6. Usage Examples

### 6.1 Basic Setup in a Service

```csharp
// Program.cs (AgentService)
var builder = WebApplication.CreateBuilder(args);

builder.AddPlatformObservability("agent-service");
builder.AddPlatformSecurity();
builder.AddPlatformGrpcServer();

var app = builder.Build();

app.UsePlatformObservability(); // ← first middleware
app.UsePlatformSecurity();
app.MapGrpcService<AgentGrpcService>();
app.MapPlatformHealthChecks();

app.Run();
```

### 6.2 Accessing Correlation ID in Application Code

```csharp
public class AgentService(
    ICorrelationIdAccessor correlationIdAccessor,
    ILogger<AgentService> logger)
{
    public async Task<Result<Agent>> CreateAgentAsync(CreateAgentCommand command, CancellationToken ct)
    {
        logger.LogInformation(
            "Creating agent {AgentName} for tenant {TenantId}, CorrelationId: {CorrelationId}",
            command.Name,
            command.TenantId,
            correlationIdAccessor.CorrelationId);  // ← auto-enriched anyway, but available for explicit use

        // Business logic...
    }
}
```

### 6.3 Creating Custom Diagnostic Activities (Spans)

```csharp
public class LlmClient
{
    public async Task<LlmResponse> InvokeModelAsync(string modelName, string prompt, CancellationToken ct)
    {
        using var activity = DiagnosticActivityHelper.StartActivity(
            "LlmInvocation",
            ActivityKind.Client,
            [
                new("llm.model", modelName),
                new("llm.prompt_length", prompt.Length)
            ]);

        try
        {
            var response = await _httpClient.PostAsync(...);
            activity?.SetTag("llm.response_tokens", response.TokenCount);
            activity?.SetStatus(ActivityStatusCode.Ok);
            return response;
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            throw;
        }
    }
}
```

### 6.4 Performance Logging Configuration Override

```csharp
// Override default slow request threshold for a high-latency service
builder.Services.Configure<PerformanceLoggingOptions>(options =>
{
    options.SlowRequestThreshold = TimeSpan.FromSeconds(5); // RuntimeService handles long LLM calls
    options.ExcludedPaths.Add("/api/v1/streaming"); // exclude streaming endpoints
});
```

### 6.5 Adding Custom Health Checks

```csharp
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, name: "sqlserver", tags: ["db", "ready"])
    .AddRedis(redisConnection, name: "redis", tags: ["cache", "ready"])
    .AddCheck<LlmProviderHealthCheck>("llm-provider", tags: ["external"]);

// In app pipeline
app.MapPlatformHealthChecks(); // uses the standard JSON formatter
```

---

## 7. Integration with Other Platform Packages

| Package | Integration |
|---|---|
| **Platform.Common** | Uses `HeaderNames.CorrelationId`, `ClaimTypes.*`, `ServiceNames.*` |
| **Platform.Security** | Enrichers read `TenantId` and `UserId` from JWT claims set up by Security |
| **Platform.gRPC** | gRPC interceptors in the gRPC package propagate correlation IDs set by this package |
| **Platform.Messaging** | Event publisher attaches `CorrelationId` from `ICorrelationIdAccessor` to Service Bus messages |
| **Platform.AuditLog** | Audit log entries reference `CorrelationId` from `ICorrelationIdAccessor` |
| **Platform.CostTracking** | Cost tracking entries reference `CorrelationId` from `ICorrelationIdAccessor` |
| **Platform.Data** | Database health checks use the health check infrastructure from this package |

### Dependency Direction

```
Platform.Common
    ↑
Platform.Observability  (depends on Common)
    ↑
All services + higher-level packages use Observability
```

---

## 8. Error Handling

### Middleware Error Behavior

| Scenario | Behavior |
|---|---|
| Correlation ID header missing | Auto-generates a new GUID — no error |
| Correlation ID header present but invalid | Uses the provided value as-is (string, not validated as GUID) |
| Application Insights connection string missing | Logs to console only — no crash |
| Health check fails | Returns `503 Service Unavailable` with JSON details |
| Performance middleware encounters exception | Logs the exception with duration, re-throws (does not swallow) |

### Logging Error Strategy

```csharp
// Structured logging with exception details
try
{
    await ProcessAsync(request);
}
catch (Exception ex)
{
    _logger.LogError(ex,
        "Failed to process request {RequestId} for tenant {TenantId}",
        request.Id, request.TenantId);
    throw; // always re-throw; let the global exception handler deal with HTTP response
}
```

### Anti-Patterns

- **Never** use `Console.WriteLine` — always use `ILogger<T>` via Serilog.
- **Never** log sensitive data (passwords, API keys, personal data).
- **Never** catch and swallow exceptions in middleware — always re-throw after logging.
- **Never** create your own correlation ID mechanism — use `ICorrelationIdAccessor`.

---

## 9. Testing Strategy

### 9.1 Testing Correlation ID Middleware

```csharp
[Fact]
public async Task CorrelationIdMiddleware_WithHeader_ShouldSetAccessor()
{
    var accessor = new CorrelationIdAccessor();
    var middleware = new CorrelationIdMiddleware();
    var context = new DefaultHttpContext();
    context.Request.Headers[HeaderNames.CorrelationId] = "test-correlation-123";

    await middleware.InvokeAsync(context, _ => Task.CompletedTask);

    accessor.CorrelationId.Should().Be("test-correlation-123");
    context.Response.Headers[HeaderNames.CorrelationId].ToString().Should().Be("test-correlation-123");
}

[Fact]
public async Task CorrelationIdMiddleware_WithoutHeader_ShouldGenerateNew()
{
    var accessor = new CorrelationIdAccessor();
    var middleware = new CorrelationIdMiddleware();
    var context = new DefaultHttpContext();

    await middleware.InvokeAsync(context, _ => Task.CompletedTask);

    accessor.CorrelationId.Should().NotBeNullOrEmpty();
    Guid.TryParse(accessor.CorrelationId, out _).Should().BeTrue();
}
```

### 9.2 Testing Log Enrichers

```csharp
[Fact]
public void CorrelationIdEnricher_ShouldAddProperty()
{
    var accessor = new CorrelationIdAccessor { CorrelationId = "abc-123" };
    var enricher = new CorrelationIdEnricher(accessor);

    var logEvent = CreateTestLogEvent();
    enricher.Enrich(logEvent, new LogEventPropertyFactory());

    logEvent.Properties.Should().ContainKey("CorrelationId");
    logEvent.Properties["CorrelationId"].ToString().Should().Contain("abc-123");
}
```

### 9.3 Testing Performance Middleware

```csharp
[Fact]
public async Task PerformanceMiddleware_SlowRequest_ShouldLogWarning()
{
    var logger = new FakeLogger<PerformanceLoggingMiddleware>();
    var options = Options.Create(new PerformanceLoggingOptions
    {
        SlowRequestThreshold = TimeSpan.FromMilliseconds(10)
    });

    var middleware = new PerformanceLoggingMiddleware(logger, options);
    var context = new DefaultHttpContext();

    await middleware.InvokeAsync(context, async _ => await Task.Delay(50));

    logger.WarningMessages.Should().ContainSingle()
        .Which.Should().Contain("exceeded threshold");
}
```

### 9.4 Mocking ICorrelationIdAccessor

```csharp
// In unit tests for services that depend on ICorrelationIdAccessor
var mockAccessor = new Mock<ICorrelationIdAccessor>();
mockAccessor.Setup(x => x.CorrelationId).Returns("test-correlation-id");

var service = new MyService(mockAccessor.Object, logger);
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.Observability</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Standardized logging, correlation, metrics, and health checks for SmartSphere.GenAgent</Description>
  <PackageTags>smartsphere;genagent;observability;serilog;correlation</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Bug fix, enricher fix | Patch | 1.0.0 → 1.0.1 |
| New enricher, new middleware option | Minor | 1.0.1 → 1.1.0 |
| Breaking change to ICorrelationIdAccessor | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
dotnet pack src/packages/SmartSphere.GenAgent.Platform.Observability -c Release -o ./artifacts
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.Observability.*.nupkg --source "SmartSphereFeed"
```

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.Observability/
├── Correlation/
│   ├── CorrelationIdAccessor.cs
│   ├── CorrelationIdMiddleware.cs
│   └── ICorrelationIdAccessor.cs
├── Diagnostics/
│   └── DiagnosticActivityHelper.cs
├── Enrichers/
│   ├── CorrelationIdEnricher.cs
│   ├── ServiceNameEnricher.cs
│   ├── TenantIdEnricher.cs
│   └── UserIdEnricher.cs
├── HealthChecks/
│   └── HealthCheckExtensions.cs
├── Logging/
│   └── SerilogConfigurationExtensions.cs
├── Performance/
│   ├── PerformanceLoggingMiddleware.cs
│   └── PerformanceLoggingOptions.cs
└── ObservabilityExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Middleware | `*Middleware` | `CorrelationIdMiddleware` |
| Enrichers | `*Enricher` | `TenantIdEnricher` |
| Configuration | `*Options` | `PerformanceLoggingOptions` |
| Extension methods | `Add*` / `Use*` / `Map*` | `AddPlatformObservability`, `UsePlatformObservability` |

### Coding Rules

- All middleware implements `IMiddleware` for DI-friendly registration.
- All enrichers implement `ILogEventEnricher` for Serilog compatibility.
- `ICorrelationIdAccessor` uses `AsyncLocal<T>` — safe for async/await.
- Log levels: `Debug` for internal tracing, `Information` for business events, `Warning` for slow requests, `Error` for failures.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Correlation ID is critical** — any change to `ICorrelationIdAccessor` or `CorrelationIdMiddleware` affects distributed tracing across the entire platform. Test thoroughly.
2. **Middleware order matters** — `CorrelationIdMiddleware` must be the first middleware. `PerformanceLoggingMiddleware` must wrap the rest.
3. **Application Insights is optional** — the package must function correctly even when the App Insights connection string is not configured (local development).
4. **Serilog configuration is centralized** — do not configure Serilog in individual services. All logging setup flows through `AddPlatformObservability`.

### When Using This Package from a Service

1. **Call `AddPlatformObservability(serviceName)` in Program.cs** — this is the only setup needed.
2. **Call `UsePlatformObservability()` early in the middleware pipeline** — before auth, before routing.
3. **Use `ILogger<T>`** for logging — Serilog is wired behind `ILogger`.
4. **Use `ICorrelationIdAccessor`** if you need the correlation ID in application code.
5. **Use `DiagnosticActivityHelper.StartActivity`** for custom spans in performance-critical paths.
6. **Call `MapPlatformHealthChecks()`** to expose the standard health endpoint.

### Common Mistakes to Avoid

- Do NOT create a new `ILogger` manually — inject `ILogger<T>` via DI.
- Do NOT use `Console.WriteLine` or `Debug.WriteLine`.
- Do NOT store correlation IDs in `HttpContext.Items` — use `ICorrelationIdAccessor`.
- Do NOT configure Serilog in `appsettings.json` of individual services — let the package handle it.
- Do NOT add OpenTelemetry exporters or collectors — this package uses Application Insights directly.

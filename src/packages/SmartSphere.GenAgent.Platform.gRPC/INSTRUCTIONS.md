# SmartSphere.GenAgent.Platform.gRPC — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.gRPC package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.gRPC** provides shared gRPC infrastructure for the SmartSphere.GenAgent Multi-Agent Platform. All 10 microservices use gRPC for inter-service communication, and this package standardizes the interceptor pipeline, client factory configuration, error handling, health checks, and retry policies.

### Core Responsibilities

| Capability | Description |
|---|---|
| Correlation ID Interceptor | Client + Server interceptors to propagate `X-Correlation-Id` via gRPC metadata |
| Service Auth Interceptor | Server-side API key validation for incoming gRPC calls |
| API Key Interceptor | Client-side interceptor that attaches API key to outgoing calls |
| Exception Interceptor | Server-side interceptor that maps domain exceptions to gRPC status codes |
| gRPC Client Factory | Typed client registration with retry policies, deadlines, and interceptors |
| Deadline Propagation | Middleware that propagates and enforces deadlines across service calls |
| Health Check Integration | gRPC health check service registration |
| Response Compression | Gzip compression configuration for gRPC responses |
| Retry Policies | Configurable retry policy for transient gRPC failures |

### Design Philosophy

- **Convention over configuration** — `AddPlatformGrpcServer()` and `AddPlatformGrpcClient<T>()` set up the full interceptor pipeline.
- **Fail-fast with clear errors** — Domain exceptions are mapped to appropriate gRPC status codes with descriptive messages.
- **Resilient communication** — Retry policies, deadlines, and circuit breakers ensure reliable inter-service calls.
- **Consistent metadata** — Correlation ID, API key, tenant context, and cost data flow through gRPC metadata.

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.Platform.gRPC/
├── src/
│   └── Platform.gRPC/
│       ├── Interceptors/
│       │   ├── Server/
│       │   │   ├── CorrelationIdServerInterceptor.cs
│       │   │   ├── ServiceAuthServerInterceptor.cs
│       │   │   ├── ExceptionServerInterceptor.cs
│       │   │   └── DeadlineServerInterceptor.cs
│       │   └── Client/
│       │       ├── CorrelationIdClientInterceptor.cs
│       │       ├── ApiKeyClientInterceptor.cs
│       │       └── DeadlineClientInterceptor.cs
│       ├── ClientFactory/
│       │   └── GrpcClientFactory.cs
│       ├── HealthChecks/
│       │   └── GrpcHealthCheckExtensions.cs
│       ├── Compression/
│       │   └── GrpcCompressionOptions.cs
│       ├── Configuration/
│       │   ├── GrpcServerOptions.cs
│       │   └── GrpcClientOptions.cs
│       ├── Extensions/
│       │   ├── ServerServiceCollectionExtensions.cs
│       │   └── ClientServiceCollectionExtensions.cs
│       └── Platform.gRPC.csproj
├── tests/
│   └── Platform.gRPC.Tests/
│       ├── Interceptors/
│       └── ClientFactory/
└── Platform.gRPC.sln
```

### Key Patterns

- **Interceptor Pipeline** — Server and client interceptors are composed in a specific order to ensure correlation, authentication, and error handling wrap every call.
- **Typed Client Factory** — `AddPlatformGrpcClient<TClient>()` registers a typed gRPC client with all platform interceptors and retry policies pre-configured.
- **Exception-to-Status Mapping** — `ExceptionServerInterceptor` catches domain exceptions and returns appropriate gRPC status codes instead of `StatusCode.Internal`.
- **Deadline Propagation** — Incoming deadline is propagated to downstream gRPC calls, minus a small buffer for local processing.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| gRPC Server | Grpc.AspNetCore | 2.67.x |
| gRPC Client | Grpc.Net.Client | 2.67.x |
| gRPC Client Factory | Grpc.Net.ClientFactory | 2.67.x |
| Health Check | Grpc.AspNetCore.HealthChecks | 2.67.x |
| HTTP Client | Microsoft.Extensions.Http | 10.0 |
| Polly (Retry) | Microsoft.Extensions.Http.Polly | 10.0 |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Observability | latest |
| Platform Packages | SmartSphere.GenAgent.Platform.Security | latest |

---

## 4. Public API Surface

### 4.1 Server-Side Interceptors

#### ExceptionServerInterceptor

```csharp
/// <summary>
/// Maps domain exceptions to appropriate gRPC status codes.
/// This is the outermost server interceptor — it catches all unhandled exceptions.
/// </summary>
public sealed class ExceptionServerInterceptor(
    ILogger<ExceptionServerInterceptor> logger) : Interceptor
{
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        try
        {
            return await continuation(request, context);
        }
        catch (RpcException)
        {
            // Already a gRPC exception — let it propagate as-is
            throw;
        }
        catch (Exception ex)
        {
            var (statusCode, message) = MapException(ex);

            logger.LogError(ex,
                "gRPC error: {StatusCode} — {Message} [Method: {Method}]",
                statusCode, message, context.Method);

            throw new RpcException(new Status(statusCode, message), CreateTrailers(ex));
        }
    }

    private static (StatusCode Code, string Message) MapException(Exception ex) => ex switch
    {
        NotFoundException nf => (StatusCode.NotFound, nf.Message),
        ConflictException cf => (StatusCode.AlreadyExists, cf.Message),
        ValidationException ve => (StatusCode.InvalidArgument, ve.Message),
        ForbiddenException fe => (StatusCode.PermissionDenied, fe.Message),
        UnauthorizedAccessException => (StatusCode.Unauthenticated, "Authentication required."),
        OperationCanceledException => (StatusCode.Cancelled, "Operation was cancelled."),
        TimeoutException => (StatusCode.DeadlineExceeded, "Operation timed out."),
        ArgumentException ae => (StatusCode.InvalidArgument, ae.Message),
        NotImplementedException => (StatusCode.Unimplemented, "This operation is not implemented."),
        _ => (StatusCode.Internal, "An internal error occurred.")
    };

    private static Metadata CreateTrailers(Exception ex)
    {
        var trailers = new Metadata();

        if (ex is ValidationException ve && ve.Errors.Count > 0)
        {
            var errorsJson = JsonSerializer.Serialize(ve.Errors, JsonSerializerOptions.Web);
            trailers.Add("validation-errors-bin", Encoding.UTF8.GetBytes(errorsJson));
        }

        if (ex is NotFoundException nf)
        {
            trailers.Add("entity-type", nf.EntityType);
            trailers.Add("entity-id", nf.EntityId.ToString() ?? "unknown");
        }

        return trailers;
    }
}
```

#### CorrelationIdServerInterceptor

```csharp
/// <summary>
/// Extracts correlation ID from incoming gRPC metadata and sets it in the accessor.
/// </summary>
public sealed class CorrelationIdServerInterceptor(
    ICorrelationIdAccessor correlationIdAccessor) : Interceptor
{
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        var correlationId = context.RequestHeaders
            .GetValue(PlatformHeaderNames.CorrelationId)
            ?? Guid.NewGuid().ToString("N");

        correlationIdAccessor.SetCorrelationId(correlationId);

        // Add to response headers for the caller
        context.ResponseTrailers.Add(PlatformHeaderNames.CorrelationId, correlationId);

        using (LogContext.PushProperty("CorrelationId", correlationId))
        {
            return await continuation(request, context);
        }
    }

    public override async Task<TResponse> ClientStreamingServerHandler<TRequest, TResponse>(
        IAsyncStreamReader<TRequest> requestStream,
        ServerCallContext context,
        ClientStreamingServerMethod<TRequest, TResponse> continuation)
    {
        var correlationId = context.RequestHeaders
            .GetValue(PlatformHeaderNames.CorrelationId)
            ?? Guid.NewGuid().ToString("N");

        correlationIdAccessor.SetCorrelationId(correlationId);

        using (LogContext.PushProperty("CorrelationId", correlationId))
        {
            return await continuation(requestStream, context);
        }
    }
}
```

#### ServiceAuthServerInterceptor

```csharp
/// <summary>
/// Validates API key from incoming gRPC metadata for service-to-service auth.
/// </summary>
public sealed class ServiceAuthServerInterceptor(
    IOptions<GrpcServerOptions> options,
    ILogger<ServiceAuthServerInterceptor> logger) : Interceptor
{
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        // Skip auth for health check and reflection services
        if (IsExcludedMethod(context.Method))
            return await continuation(request, context);

        var apiKey = context.RequestHeaders.GetValue(PlatformHeaderNames.ApiKey);

        if (string.IsNullOrEmpty(apiKey))
        {
            logger.LogWarning(
                "gRPC call to {Method} missing API key from {Peer}",
                context.Method, context.Peer);
            throw new RpcException(new Status(StatusCode.Unauthenticated,
                "API key is required in metadata."));
        }

        if (!options.Value.ValidApiKeys.Contains(apiKey))
        {
            logger.LogWarning(
                "gRPC call to {Method} with invalid API key from {Peer}",
                context.Method, context.Peer);
            throw new RpcException(new Status(StatusCode.Unauthenticated,
                "Invalid API key."));
        }

        logger.LogDebug("gRPC auth succeeded for {Method}", context.Method);
        return await continuation(request, context);
    }

    private static bool IsExcludedMethod(string method) =>
        method.Contains("grpc.health") || method.Contains("grpc.reflection");
}
```

#### DeadlineServerInterceptor

```csharp
/// <summary>
/// Enforces incoming deadlines and logs warnings for tight deadlines.
/// </summary>
public sealed class DeadlineServerInterceptor(
    ILogger<DeadlineServerInterceptor> logger) : Interceptor
{
    private const int WarningThresholdMs = 500;

    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        if (context.Deadline < DateTime.UtcNow)
        {
            logger.LogWarning("gRPC call to {Method} already past deadline", context.Method);
            throw new RpcException(new Status(StatusCode.DeadlineExceeded,
                "Request deadline has already passed."));
        }

        var remainingMs = (context.Deadline - DateTime.UtcNow).TotalMilliseconds;
        if (remainingMs < WarningThresholdMs)
        {
            logger.LogWarning(
                "gRPC call to {Method} has tight deadline: {RemainingMs}ms remaining",
                context.Method, remainingMs);
        }

        return await continuation(request, context);
    }
}
```

### 4.2 Client-Side Interceptors

#### CorrelationIdClientInterceptor

```csharp
/// <summary>
/// Propagates correlation ID to outgoing gRPC calls via metadata.
/// </summary>
public sealed class CorrelationIdClientInterceptor(
    ICorrelationIdAccessor correlationIdAccessor) : Interceptor
{
    public override AsyncUnaryCall<TResponse> AsyncUnaryCall<TRequest, TResponse>(
        TRequest request,
        ClientInterceptorContext<TRequest, TResponse> context,
        AsyncUnaryCallContinuation<TRequest, TResponse> continuation)
    {
        var metadata = context.Options.Headers ?? new Metadata();
        metadata.Add(PlatformHeaderNames.CorrelationId, correlationIdAccessor.CorrelationId);

        var newContext = new ClientInterceptorContext<TRequest, TResponse>(
            context.Method, context.Host,
            context.Options.WithHeaders(metadata));

        return continuation(request, newContext);
    }

    public override AsyncClientStreamingCall<TRequest, TResponse> AsyncClientStreamingCall<TRequest, TResponse>(
        ClientInterceptorContext<TRequest, TResponse> context,
        AsyncClientStreamingCallContinuation<TRequest, TResponse> continuation)
    {
        var metadata = context.Options.Headers ?? new Metadata();
        metadata.Add(PlatformHeaderNames.CorrelationId, correlationIdAccessor.CorrelationId);

        var newContext = new ClientInterceptorContext<TRequest, TResponse>(
            context.Method, context.Host,
            context.Options.WithHeaders(metadata));

        return continuation(newContext);
    }
}
```

#### ApiKeyClientInterceptor

```csharp
/// <summary>
/// Attaches API key to outgoing gRPC calls for service-to-service auth.
/// </summary>
public sealed class ApiKeyClientInterceptor(
    IOptions<GrpcClientOptions> options) : Interceptor
{
    public override AsyncUnaryCall<TResponse> AsyncUnaryCall<TRequest, TResponse>(
        TRequest request,
        ClientInterceptorContext<TRequest, TResponse> context,
        AsyncUnaryCallContinuation<TRequest, TResponse> continuation)
    {
        var metadata = context.Options.Headers ?? new Metadata();
        metadata.Add(PlatformHeaderNames.ApiKey, options.Value.ApiKey);

        var newContext = new ClientInterceptorContext<TRequest, TResponse>(
            context.Method, context.Host,
            context.Options.WithHeaders(metadata));

        return continuation(request, newContext);
    }
}
```

#### DeadlineClientInterceptor

```csharp
/// <summary>
/// Sets a default deadline on outgoing gRPC calls if none is specified.
/// Propagates incoming deadline with a buffer.
/// </summary>
public sealed class DeadlineClientInterceptor(
    IOptions<GrpcClientOptions> options) : Interceptor
{
    public override AsyncUnaryCall<TResponse> AsyncUnaryCall<TRequest, TResponse>(
        TRequest request,
        ClientInterceptorContext<TRequest, TResponse> context,
        AsyncUnaryCallContinuation<TRequest, TResponse> continuation)
    {
        // If no deadline is set, apply default
        if (context.Options.Deadline is null)
        {
            var deadline = DateTime.UtcNow.Add(options.Value.DefaultDeadline);
            var newOptions = context.Options.WithDeadline(deadline);

            var newContext = new ClientInterceptorContext<TRequest, TResponse>(
                context.Method, context.Host, newOptions);

            return continuation(request, newContext);
        }

        return continuation(request, context);
    }
}
```

### 4.3 gRPC Client Factory

```csharp
/// <summary>
/// Helper for registering typed gRPC clients with full platform interceptor pipeline.
/// </summary>
public static class GrpcClientFactory
{
    public static IHttpClientBuilder AddPlatformGrpcClient<TClient>(
        this IServiceCollection services,
        string address,
        Action<GrpcClientOptions>? configureOptions = null)
        where TClient : class
    {
        var clientOptions = new GrpcClientOptions();
        configureOptions?.Invoke(clientOptions);

        services.Configure<GrpcClientOptions>(options =>
        {
            options.ApiKey = clientOptions.ApiKey;
            options.DefaultDeadline = clientOptions.DefaultDeadline;
        });

        return services
            .AddGrpcClient<TClient>(options =>
            {
                options.Address = new Uri(address);
            })
            .ConfigureChannel(channel =>
            {
                channel.MaxReceiveMessageSize = clientOptions.MaxReceiveMessageSizeBytes;
                channel.MaxSendMessageSize = clientOptions.MaxSendMessageSizeBytes;
            })
            .AddInterceptor<CorrelationIdClientInterceptor>()
            .AddInterceptor<ApiKeyClientInterceptor>()
            .AddInterceptor<DeadlineClientInterceptor>()
            .ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
            {
                PooledConnectionIdleTimeout = Timeout.InfiniteTimeSpan,
                KeepAlivePingDelay = TimeSpan.FromSeconds(60),
                KeepAlivePingTimeout = TimeSpan.FromSeconds(30),
                EnableMultipleHttp2Connections = true
            })
            .AddPolicyHandler(GetRetryPolicy(clientOptions));
    }

    private static IAsyncPolicy<HttpResponseMessage> GetRetryPolicy(GrpcClientOptions options)
    {
        return HttpPolicyExtensions
            .HandleTransientHttpError()
            .OrResult(r => r.StatusCode == System.Net.HttpStatusCode.TooManyRequests)
            .WaitAndRetryAsync(
                retryCount: options.RetryCount,
                sleepDurationProvider: retryAttempt =>
                    TimeSpan.FromMilliseconds(options.RetryBaseDelayMs * Math.Pow(2, retryAttempt - 1)),
                onRetry: (outcome, timespan, retryCount, context) =>
                {
                    // Retry logging handled by Polly context
                });
    }
}
```

### 4.4 gRPC Health Check Integration

```csharp
public static class GrpcHealthCheckExtensions
{
    /// <summary>
    /// Registers the gRPC health check service that reflects ASP.NET Core health checks.
    /// </summary>
    public static IServiceCollection AddPlatformGrpcHealthChecks(
        this IServiceCollection services)
    {
        services.AddGrpcHealthChecks(options =>
        {
            options.Services.MapService("", result =>
                result.Status == HealthStatus.Healthy);
        });

        return services;
    }

    /// <summary>
    /// Maps the gRPC health check service endpoint.
    /// </summary>
    public static void MapPlatformGrpcHealthChecks(this IEndpointRouteBuilder endpoints)
    {
        endpoints.MapGrpcHealthChecksService();
    }
}
```

---

## 5. Configuration & Registration

### Server Registration

```csharp
// Program.cs — gRPC server setup
builder.Services.AddPlatformGrpcServer(builder.Configuration);

// Map gRPC services
app.MapGrpcService<TenantGrpcService>();
app.MapPlatformGrpcHealthChecks();
```

### Server Extension Method

```csharp
public static class ServerServiceCollectionExtensions
{
    public static IServiceCollection AddPlatformGrpcServer(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.Configure<GrpcServerOptions>(configuration.GetSection("GrpcServer"));

        services.AddGrpc(options =>
        {
            options.MaxReceiveMessageSize = 4 * 1024 * 1024; // 4 MB
            options.MaxSendMessageSize = 4 * 1024 * 1024;    // 4 MB
            options.EnableDetailedErrors = false;              // Never in production
            options.ResponseCompressionAlgorithm = "gzip";
            options.ResponseCompressionLevel = CompressionLevel.Optimal;

            // Register server interceptors (order matters — outermost first)
            options.Interceptors.Add<ExceptionServerInterceptor>();        // 1st — catches all
            options.Interceptors.Add<CorrelationIdServerInterceptor>();    // 2nd — sets correlation
            options.Interceptors.Add<ServiceAuthServerInterceptor>();      // 3rd — validates auth
            options.Interceptors.Add<DeadlineServerInterceptor>();         // 4th — checks deadline
        });

        // Register interceptor dependencies
        services.AddScoped<CorrelationIdServerInterceptor>();
        services.AddScoped<ServiceAuthServerInterceptor>();
        services.AddSingleton<ExceptionServerInterceptor>();
        services.AddSingleton<DeadlineServerInterceptor>();

        // Register gRPC health checks
        services.AddPlatformGrpcHealthChecks();

        // Enable gRPC reflection (development only)
        services.AddGrpcReflection();

        return services;
    }
}
```

### Client Registration

```csharp
// Program.cs — register typed gRPC clients
builder.Services.AddPlatformGrpcClient<TenantService.TenantServiceClient>(
    builder.Configuration["GrpcEndpoints:TenantService"]!,
    options =>
    {
        options.ApiKey = builder.Configuration["Security:ServiceApiKey"]!;
        options.DefaultDeadline = TimeSpan.FromSeconds(10);
        options.RetryCount = 3;
    });

builder.Services.AddPlatformGrpcClient<AgentCatalogService.AgentCatalogServiceClient>(
    builder.Configuration["GrpcEndpoints:AgentCatalogService"]!,
    options =>
    {
        options.ApiKey = builder.Configuration["Security:ServiceApiKey"]!;
    });
```

### Configuration Options

```csharp
public sealed class GrpcServerOptions
{
    public HashSet<string> ValidApiKeys { get; set; } = [];
    public bool EnableReflection { get; set; } = false;
    public bool EnableDetailedErrors { get; set; } = false;
}

public sealed class GrpcClientOptions
{
    public string ApiKey { get; set; } = string.Empty;
    public TimeSpan DefaultDeadline { get; set; } = TimeSpan.FromSeconds(30);
    public int RetryCount { get; set; } = 3;
    public int RetryBaseDelayMs { get; set; } = 200;
    public int MaxReceiveMessageSizeBytes { get; set; } = 4 * 1024 * 1024;
    public int MaxSendMessageSizeBytes { get; set; } = 4 * 1024 * 1024;
}
```

### appsettings.json Configuration

```json
{
  "GrpcServer": {
    "ValidApiKeys": [
      "admin-portal-key",
      "tenant-service-key",
      "agent-catalog-key",
      "channel-gateway-key",
      "agent-runtime-key"
    ],
    "EnableReflection": false,
    "EnableDetailedErrors": false
  },
  "GrpcEndpoints": {
    "TenantService": "https://tenant-service:5001",
    "AgentCatalogService": "https://agent-catalog-service:5002",
    "SkillRegistryService": "https://skill-registry-service:5003",
    "KnowledgeService": "https://knowledge-service:5004",
    "ChannelGatewayService": "https://channel-gateway-service:5005",
    "AgentRuntimeService": "https://agent-runtime-service:5006"
  }
}
```

---

## 6. Usage Examples

### Implementing a gRPC Service

```csharp
public sealed class TenantGrpcService(ISender sender) : TenantService.TenantServiceBase
{
    public override async Task<GetTenantResponse> GetTenant(
        GetTenantRequest request, ServerCallContext context)
    {
        var result = await sender.Send(
            new GetTenantQuery(Guid.Parse(request.TenantId)),
            context.CancellationToken);

        // If result is failure, throw appropriate exception
        // ExceptionServerInterceptor will map to gRPC status code
        if (result.IsFailure)
        {
            throw result.Error.Type switch
            {
                ErrorType.NotFound => new NotFoundException("Tenant", request.TenantId),
                ErrorType.Forbidden => new ForbiddenException(result.Error.Message),
                _ => new InvalidOperationException(result.Error.Message)
            };
        }

        return MapToResponse(result.Value);
    }

    public override async Task<CheckQuotaResponse> CheckQuota(
        CheckQuotaRequest request, ServerCallContext context)
    {
        var result = await sender.Send(
            new CheckQuotaQuery(request.TenantId),
            context.CancellationToken);

        return new CheckQuotaResponse
        {
            HasQuota = result.Value.HasQuota,
            RemainingBudget = (double)result.Value.RemainingBudget,
            CurrentUsage = (double)result.Value.CurrentUsage
        };
    }
}
```

### Calling a gRPC Service

```csharp
public class TenantValidationService(
    TenantService.TenantServiceClient tenantClient,
    ILogger<TenantValidationService> logger)
{
    public async Task<TenantInfo> ValidateTenantAsync(string tenantId, CancellationToken ct)
    {
        try
        {
            var response = await tenantClient.GetTenantAsync(
                new GetTenantRequest { TenantId = tenantId },
                cancellationToken: ct);

            return new TenantInfo
            {
                Id = response.TenantId,
                Name = response.Name,
                IsActive = response.IsActive
            };
        }
        catch (RpcException ex) when (ex.StatusCode == StatusCode.NotFound)
        {
            logger.LogWarning("Tenant {TenantId} not found", tenantId);
            throw new NotFoundException("Tenant", tenantId);
        }
        catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
        {
            logger.LogError("Deadline exceeded calling TenantService for {TenantId}", tenantId);
            throw new TimeoutException($"TenantService call timed out for tenant {tenantId}");
        }
    }
}
```

### Handling gRPC Errors in REST API Layer

```csharp
// In AdminPortal — translating gRPC errors to HTTP responses
app.MapGet("/api/tenants/{id:guid}", async (Guid id, TenantService.TenantServiceClient client) =>
{
    try
    {
        var response = await client.GetTenantAsync(
            new GetTenantRequest { TenantId = id.ToString() });

        return Results.Ok(response);
    }
    catch (RpcException ex)
    {
        return ex.StatusCode switch
        {
            StatusCode.NotFound => Results.NotFound(new { error = ex.Status.Detail }),
            StatusCode.InvalidArgument => Results.BadRequest(new { error = ex.Status.Detail }),
            StatusCode.PermissionDenied => Results.Forbid(),
            StatusCode.Unauthenticated => Results.Unauthorized(),
            StatusCode.DeadlineExceeded => Results.StatusCode(504),
            _ => Results.Problem(ex.Status.Detail)
        };
    }
});
```

### Using Custom Deadlines

```csharp
// Override default deadline for a specific call
var callOptions = new CallOptions(
    deadline: DateTime.UtcNow.AddSeconds(5)); // 5-second deadline

var response = await tenantClient.CheckQuotaAsync(
    new CheckQuotaRequest { TenantId = tenantId },
    callOptions);
```

---

## 7. Integration with Other Platform Packages

| Package | Relationship |
|---|---|
| **Platform.Common** | Uses domain exceptions (`NotFoundException`, `ConflictException`, etc.) for status code mapping; uses `PlatformHeaderNames` for metadata keys |
| **Platform.Observability** | Uses `ICorrelationIdAccessor` for correlation propagation; `CorrelationIdServerInterceptor` and `CorrelationIdClientInterceptor` are defined in this package (moved from Observability for gRPC-specific logic) |
| **Platform.Security** | Uses `SecurityOptions` for API key validation; `ServiceAuthServerInterceptor` and `ApiKeyClientInterceptor` use `PlatformHeaderNames.ApiKey` |
| **Platform.CostTracking** | `CostReportingGrpcInterceptor` from CostTracking is added to the server pipeline for runtime services |
| **Platform.Data** | Not directly related — gRPC services delegate to MediatR handlers which use repositories |
| **Platform.AuditLog** | gRPC commands flow through MediatR pipeline where `AuditBehavior` captures audit |
| **Platform.Messaging** | Not directly related — gRPC is synchronous; messaging is asynchronous |

### Interceptor Pipeline (Server)

```
Incoming gRPC Request
    │
    ├──► ExceptionServerInterceptor         (catches all exceptions → gRPC status)
    │       │
    │       ├──► CorrelationIdServerInterceptor  (extracts/creates correlation ID)
    │       │       │
    │       │       ├──► ServiceAuthServerInterceptor  (validates API key)
    │       │       │       │
    │       │       │       ├──► DeadlineServerInterceptor  (checks/enforces deadline)
    │       │       │       │       │
    │       │       │       │       └──► [CostReportingGrpcInterceptor]  (runtime services only)
    │       │       │       │               │
    │       │       │       │               └──► Service Handler
    │       │       │       │
    │       │       │       └──► Response / Error
    │       │       └──► (CorrelationId in response trailers)
    │       └──► (Exception mapped to gRPC Status)
    │
    └──► Response to Client
```

### Interceptor Pipeline (Client)

```
Outgoing gRPC Request
    │
    ├──► CorrelationIdClientInterceptor     (attaches correlation ID to metadata)
    │       │
    │       ├──► ApiKeyClientInterceptor     (attaches API key to metadata)
    │       │       │
    │       │       ├──► DeadlineClientInterceptor  (sets default deadline)
    │       │       │       │
    │       │       │       └──► HTTP/2 → Target Service
    │       │       │
    │       │       └──► (Retry policy via Polly)
    │       │
    │       └──► Response
    │
    └──► Response to Caller
```

---

## 8. Error Handling

### Exception-to-gRPC Status Mapping

| Exception | gRPC Status Code | Description |
|---|---|---|
| `NotFoundException` | `NotFound` | Entity not found |
| `ConflictException` | `AlreadyExists` | Entity already exists / concurrency conflict |
| `ValidationException` | `InvalidArgument` | Input validation failed |
| `ForbiddenException` | `PermissionDenied` | User lacks permission |
| `UnauthorizedAccessException` | `Unauthenticated` | No valid auth credentials |
| `OperationCanceledException` | `Cancelled` | Client cancelled the request |
| `TimeoutException` | `DeadlineExceeded` | Operation timed out |
| `ArgumentException` | `InvalidArgument` | Invalid argument |
| `NotImplementedException` | `Unimplemented` | Feature not yet implemented |
| Any other exception | `Internal` | Unexpected server error |

### Validation Errors in Trailers

When a `ValidationException` is thrown, the detailed validation errors are serialized to JSON and sent as binary metadata in the `validation-errors-bin` trailer:

```csharp
// Client-side — extracting validation errors from trailers
catch (RpcException ex) when (ex.StatusCode == StatusCode.InvalidArgument)
{
    var validationTrailer = ex.Trailers.GetValueBytes("validation-errors-bin");
    if (validationTrailer is not null)
    {
        var errors = JsonSerializer.Deserialize<Dictionary<string, string[]>>(
            Encoding.UTF8.GetString(validationTrailer));
        // Use errors for display
    }
}
```

### Retry Policy

The client retry policy handles transient failures:
- HTTP 502, 503, 504 → retry
- HTTP 429 (Too Many Requests) → retry
- Network timeouts → retry
- Exponential backoff: 200ms, 400ms, 800ms (configurable)

---

## 9. Testing Strategy

### Unit Testing the Exception Interceptor

```csharp
public class ExceptionServerInterceptorTests
{
    private readonly ExceptionServerInterceptor _sut;

    public ExceptionServerInterceptorTests()
    {
        _sut = new ExceptionServerInterceptor(
            Substitute.For<ILogger<ExceptionServerInterceptor>>());
    }

    [Fact]
    public async Task Should_MapNotFoundException_ToNotFoundStatus()
    {
        var context = CreateServerCallContext();
        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => throw new NotFoundException("Tenant", "123"));

        var act = () => _sut.UnaryServerHandler(
            new TestRequest(), context, continuation);

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.NotFound);
        ex.Which.Status.Detail.Should().Contain("Tenant");
    }

    [Fact]
    public async Task Should_MapValidationException_ToInvalidArgument()
    {
        var errors = new Dictionary<string, string[]>
        {
            ["Name"] = ["Name is required"]
        };

        var context = CreateServerCallContext();
        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => throw new ValidationException(errors));

        var act = () => _sut.UnaryServerHandler(
            new TestRequest(), context, continuation);

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.InvalidArgument);
    }

    [Fact]
    public async Task Should_PassThrough_RpcException()
    {
        var context = CreateServerCallContext();
        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => throw new RpcException(new Status(StatusCode.ResourceExhausted, "Quota exceeded")));

        var act = () => _sut.UnaryServerHandler(
            new TestRequest(), context, continuation);

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.ResourceExhausted);
    }

    [Fact]
    public async Task Should_MapUnexpectedException_ToInternal()
    {
        var context = CreateServerCallContext();
        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => throw new InvalidOperationException("Something went wrong"));

        var act = () => _sut.UnaryServerHandler(
            new TestRequest(), context, continuation);

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.Internal);
    }
}
```

### Unit Testing the Service Auth Interceptor

```csharp
public class ServiceAuthServerInterceptorTests
{
    [Fact]
    public async Task Should_Allow_ValidApiKey()
    {
        var options = Options.Create(new GrpcServerOptions
        {
            ValidApiKeys = ["valid-key"]
        });

        var interceptor = new ServiceAuthServerInterceptor(
            options, Substitute.For<ILogger<ServiceAuthServerInterceptor>>());

        var context = CreateServerCallContext(metadata: new Metadata
        {
            { PlatformHeaderNames.ApiKey, "valid-key" }
        });

        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => new TestResponse());

        var result = await interceptor.UnaryServerHandler(
            new TestRequest(), context, continuation);

        result.Should().NotBeNull();
    }

    [Fact]
    public async Task Should_Reject_MissingApiKey()
    {
        var options = Options.Create(new GrpcServerOptions
        {
            ValidApiKeys = ["valid-key"]
        });

        var interceptor = new ServiceAuthServerInterceptor(
            options, Substitute.For<ILogger<ServiceAuthServerInterceptor>>());

        var context = CreateServerCallContext();
        var continuation = CreateContinuation<TestRequest, TestResponse>(
            () => new TestResponse());

        var act = () => interceptor.UnaryServerHandler(
            new TestRequest(), context, continuation);

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.Unauthenticated);
    }
}
```

### Integration Testing with TestServer

```csharp
public class GrpcIntegrationTests : IClassFixture<GrpcTestFixture>
{
    private readonly TenantService.TenantServiceClient _client;

    public GrpcIntegrationTests(GrpcTestFixture fixture)
    {
        _client = fixture.CreateClient<TenantService.TenantServiceClient>();
    }

    [Fact]
    public async Task GetTenant_ShouldReturnTenant_WhenExists()
    {
        var response = await _client.GetTenantAsync(
            new GetTenantRequest { TenantId = "known-tenant-id" });

        response.Should().NotBeNull();
        response.Name.Should().NotBeEmpty();
    }

    [Fact]
    public async Task GetTenant_ShouldThrowNotFound_WhenDoesNotExist()
    {
        var act = () => _client.GetTenantAsync(
            new GetTenantRequest { TenantId = "non-existent-id" });

        var ex = await act.Should().ThrowAsync<RpcException>();
        ex.Which.StatusCode.Should().Be(StatusCode.NotFound);
    }
}
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>13</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <PackageId>SmartSphere.GenAgent.Platform.gRPC</PackageId>
    <Version>1.0.0</Version>
    <Authors>SmartSphere</Authors>
    <Description>Shared gRPC infrastructure — interceptors, client factory, health checks for SmartSphere.GenAgent</Description>
    <PackageTags>smartsphere;genagent;grpc;interceptors;rpc</PackageTags>

    <Deterministic>true</Deterministic>
    <IncludeSymbols>true</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Grpc.AspNetCore" Version="2.67.*" />
    <PackageReference Include="Grpc.Net.Client" Version="2.67.*" />
    <PackageReference Include="Grpc.Net.ClientFactory" Version="2.67.*" />
    <PackageReference Include="Grpc.AspNetCore.HealthChecks" Version="2.67.*" />
    <PackageReference Include="Microsoft.Extensions.Http.Polly" Version="10.0.*" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\Platform.Common.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Observability\Platform.Observability.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Security\Platform.Security.csproj" />
  </ItemGroup>
</Project>
```

### Versioning Strategy

- **SemVer 2.0** — `MAJOR.MINOR.PATCH`
- **MAJOR** — Breaking changes to interceptor pipeline, client factory API
- **MINOR** — New interceptors, new client options, new health check features
- **PATCH** — Bug fixes, retry policy improvements

### Build Commands

```bash
dotnet build src/Platform.gRPC/Platform.gRPC.csproj -c Release
dotnet test tests/Platform.gRPC.Tests/Platform.gRPC.Tests.csproj
dotnet pack src/Platform.gRPC/Platform.gRPC.csproj -c Release -o ./nupkg
```

---

## 11. Code Standards

### General Rules

- **Nullable reference types enabled** — `<Nullable>enable</Nullable>`.
- **File-scoped namespaces** — `namespace SmartSphere.GenAgent.Platform.gRPC;`
- **Sealed classes** — All interceptors are `sealed`.
- **Interceptor naming** — `{Purpose}{Side}Interceptor` (e.g., `CorrelationIdServerInterceptor`, `ApiKeyClientInterceptor`).
- **Interceptor order matters** — Exception interceptor must be outermost on server; correlation must be set before auth.

### Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Server interceptor | `{Purpose}ServerInterceptor` | `ExceptionServerInterceptor` |
| Client interceptor | `{Purpose}ClientInterceptor` | `ApiKeyClientInterceptor` |
| Extension class | `{Scope}ServiceCollectionExtensions` | `ServerServiceCollectionExtensions` |
| Options class | `Grpc{Scope}Options` | `GrpcServerOptions`, `GrpcClientOptions` |

### Metadata Key Conventions

All gRPC metadata keys use the same constants from `Platform.Common`:
- `X-Correlation-Id` — correlation ID
- `X-Api-Key` — service-to-service API key
- `X-Tenant-Id` — tenant context (when propagated)
- `X-Request-Cost` — cost of the request (response trailer)
- Binary trailers use `-bin` suffix: `validation-errors-bin`

---

## 12. Notes for AI Agents

### Key Decision Points

1. **Server vs Client interceptor** — Server interceptors process incoming calls. Client interceptors augment outgoing calls. They come in pairs for cross-cutting concerns (e.g., correlation propagation needs both).
2. **Interceptor order** — On the server, the order is: Exception → Correlation → Auth → Deadline → [CostReporting]. On the client: Correlation → ApiKey → Deadline. The outermost interceptor processes first for incoming requests and last for responses.
3. **Retry scope** — Only retry transient network errors and 5xx responses. Never retry 4xx errors (they indicate client-side issues that won't be fixed by retrying).
4. **Deadline propagation** — Always set deadlines. A missing deadline means infinite wait. Default is 30 seconds. For fast queries (health check, quota check), use 5 seconds. For slow operations (agent execution), use 120 seconds.

### Common Patterns to Follow

- Every new gRPC service implementation should use the Result pattern and let `ExceptionServerInterceptor` handle error mapping.
- Every new service that makes gRPC calls should register clients via `AddPlatformGrpcClient<T>()`.
- Never catch `RpcException` inside interceptors unless you're re-throwing or transforming it.
- Never log request/response payloads in interceptors (PII risk). Log only metadata (method, status, duration).

### What NOT to Put Here

- No business logic — interceptors are pure infrastructure.
- No Protobuf definitions — those live in each service's Contracts project.
- No HTTP/REST middleware — that's in `Platform.Observability` and `Platform.Security`.
- No Service Bus messaging — that's in `Platform.Messaging`.

### Adding New Interceptors

When adding a new interceptor:
1. Create both server and client variants if the concern is bidirectional.
2. Register in `AddPlatformGrpcServer()` / `AddPlatformGrpcClient<T>()` at the correct position.
3. Document the position in the pipeline diagram above.
4. Add unit tests for all success/failure paths.
5. Update this INSTRUCTIONS.md.

# SmartSphere.GenAgent.Platform.CostTracking — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.CostTracking package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.CostTracking** provides request-level cost calculation and tracking for runtime services in the SmartSphere.GenAgent Multi-Agent Platform. Every LLM invocation, tool execution, and agent interaction has a cost that is calculated, accumulated, and reported to the TenantService for quota enforcement and billing.

### Core Responsibilities

| Capability | Description |
|---|---|
| Cost Calculation | Per-model pricing: calculates cost from input/output tokens and model name |
| Cost Tracking | Records cost entries with tenant, agent, skill, model, and correlation context |
| Request Cost Context | Accumulates cost across multiple LLM calls and tool executions within a single request |
| Model Pricing Config | Configurable per-model cost rates (per 1K input tokens, per 1K output tokens) |
| gRPC Cost Interceptor | Auto-reports accumulated request cost to TenantService after request completion |
| Cost Breakdown | Detailed breakdown: model cost, tool execution cost, total cost |

### Cost Tracking Flow

```
User Request → RuntimeService
    │
    ├── LLM Call #1 (GPT-4o, 500 input, 200 output)  → ICostCalculator → $0.0065
    │       └── RequestCostContext.Add($0.0065)
    ├── Tool Execution (web search)                    → fixed cost → $0.001
    │       └── RequestCostContext.Add($0.001)
    ├── LLM Call #2 (GPT-4o, 800 input, 400 output)   → ICostCalculator → $0.012
    │       └── RequestCostContext.Add($0.012)
    │
    └── Request completes → gRPC interceptor → TenantService.RecordUsage(total: $0.0195)
```

---

## 2. Architecture & Design Patterns

### Cost Accumulation Pattern

A single user request may trigger multiple LLM calls and tool executions. `RequestCostContext` is a scoped service that accumulates all costs during a request:

```
RequestCostContext (scoped per-request)
    │
    ├── AddModelCost(modelName, inputTokens, outputTokens, cost)
    ├── AddToolExecutionCost(toolName, cost)
    ├── AddModelCost(...)  // second LLM call
    │
    └── GetBreakdown() → CostBreakdown
            ├── ModelCosts: [{ Model: "gpt-4o", Cost: $0.0185 }]
            ├── ToolCosts: [{ Tool: "web-search", Cost: $0.001 }]
            └── TotalCost: $0.0195
```

### Pricing Strategy

Model pricing is configuration-driven and hot-reloadable:

```json
{
  "CostTracking": {
    "ModelPricing": {
      "gpt-4o": { "InputPer1K": 0.005, "OutputPer1K": 0.015 },
      "gpt-4o-mini": { "InputPer1K": 0.00015, "OutputPer1K": 0.0006 },
      "claude-3.5-sonnet": { "InputPer1K": 0.003, "OutputPer1K": 0.015 },
      "claude-3.5-haiku": { "InputPer1K": 0.001, "OutputPer1K": 0.005 }
    },
    "DefaultToolExecutionCost": 0.001
  }
}
```

### gRPC Interceptor Flow

```
gRPC Request (server-side)
    │
    ├── Handler processes request (accumulating costs in RequestCostContext)
    │
    └── CostReportingInterceptor (runs after handler)
            │
            ├── Reads RequestCostContext.GetBreakdown()
            ├── Calls ICostTracker.TrackAsync(tenantId, agentId, breakdown)
            └── Calls TenantService.RecordUsage via gRPC (fire-and-forget with retry)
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
    <PackageId>SmartSphere.GenAgent.Platform.CostTracking</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Grpc.AspNetCore" Version="2.67.0" />
    <PackageReference Include="Microsoft.Extensions.Options.ConfigurationExtensions" Version="10.0.0" />
    <PackageReference Include="Microsoft.Extensions.Http" Version="10.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\SmartSphere.GenAgent.Platform.Common.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Observability\SmartSphere.GenAgent.Platform.Observability.csproj" />
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Security\SmartSphere.GenAgent.Platform.Security.csproj" />
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| Grpc.AspNetCore | 2.67.0 | gRPC interceptor for auto-reporting cost |
| Microsoft.Extensions.Options.ConfigurationExtensions | 10.0.0 | Bind model pricing from configuration |
| Microsoft.Extensions.Http | 10.0.0 | HTTP client factory for fallback reporting |
| **Platform.Common** | (project ref) | `Result<T>`, `Guard`, base types |
| **Platform.Observability** | (project ref) | `ICorrelationIdAccessor` for correlation context |
| **Platform.Security** | (project ref) | `ITenantContextAccessor` for tenant context |

---

## 4. Public API Surface

### 4.1 ICostCalculator

```csharp
/// <summary>
/// Calculates the cost of an LLM invocation based on model pricing.
/// </summary>
public interface ICostCalculator
{
    /// <summary>
    /// Calculates cost for a model invocation.
    /// </summary>
    /// <param name="modelName">The model identifier (e.g., "gpt-4o")</param>
    /// <param name="inputTokens">Number of input/prompt tokens</param>
    /// <param name="outputTokens">Number of output/completion tokens</param>
    /// <returns>Cost in decimal (USD)</returns>
    decimal CalculateCost(string modelName, int inputTokens, int outputTokens);

    /// <summary>
    /// Gets the pricing configuration for a specific model.
    /// </summary>
    ModelPricing? GetModelPricing(string modelName);
}
```

### 4.2 ICostTracker

```csharp
/// <summary>
/// Persists cost tracking entries and reports usage to TenantService.
/// </summary>
public interface ICostTracker
{
    /// <summary>
    /// Records a cost entry for a specific request.
    /// </summary>
    Task TrackAsync(
        Guid tenantId,
        Guid? agentId,
        Guid? skillId,
        string correlationId,
        CostBreakdown breakdown,
        CancellationToken ct = default);

    /// <summary>
    /// Reports accumulated cost to TenantService for quota tracking.
    /// </summary>
    Task ReportUsageAsync(
        Guid tenantId,
        decimal totalCost,
        int totalTokens,
        string modelName,
        CancellationToken ct = default);
}
```

### 4.3 CostBreakdown Model

```csharp
public sealed record CostBreakdown
{
    public required IReadOnlyList<ModelCostEntry> ModelCosts { get; init; }
    public required IReadOnlyList<ToolCostEntry> ToolCosts { get; init; }
    public decimal TotalModelCost => ModelCosts.Sum(x => x.Cost);
    public decimal TotalToolCost => ToolCosts.Sum(x => x.Cost);
    public decimal TotalCost => TotalModelCost + TotalToolCost;
    public int TotalInputTokens => ModelCosts.Sum(x => x.InputTokens);
    public int TotalOutputTokens => ModelCosts.Sum(x => x.OutputTokens);
    public int TotalTokens => TotalInputTokens + TotalOutputTokens;
}

public sealed record ModelCostEntry(
    string ModelName,
    int InputTokens,
    int OutputTokens,
    decimal Cost);

public sealed record ToolCostEntry(
    string ToolName,
    decimal Cost);
```

### 4.4 RequestCostContext

```csharp
/// <summary>
/// Scoped service that accumulates cost across multiple LLM calls and tool executions
/// within a single request. One instance per request scope.
/// </summary>
public sealed class RequestCostContext
{
    private readonly List<ModelCostEntry> _modelCosts = [];
    private readonly List<ToolCostEntry> _toolCosts = [];
    private readonly ICostCalculator _calculator;

    /// <summary>
    /// Records an LLM invocation cost. Auto-calculates cost from model pricing.
    /// </summary>
    public void AddModelCost(string modelName, int inputTokens, int outputTokens)
    {
        var cost = _calculator.CalculateCost(modelName, inputTokens, outputTokens);
        _modelCosts.Add(new ModelCostEntry(modelName, inputTokens, outputTokens, cost));
    }

    /// <summary>
    /// Records an explicit model cost (when cost is already calculated externally).
    /// </summary>
    public void AddModelCost(string modelName, int inputTokens, int outputTokens, decimal cost)
    {
        _modelCosts.Add(new ModelCostEntry(modelName, inputTokens, outputTokens, cost));
    }

    /// <summary>
    /// Records a tool execution cost.
    /// </summary>
    public void AddToolExecutionCost(string toolName, decimal? cost = null)
    {
        _toolCosts.Add(new ToolCostEntry(toolName, cost ?? _options.DefaultToolExecutionCost));
    }

    /// <summary>
    /// Gets the complete cost breakdown for the current request.
    /// </summary>
    public CostBreakdown GetBreakdown() => new()
    {
        ModelCosts = _modelCosts.AsReadOnly(),
        ToolCosts = _toolCosts.AsReadOnly()
    };

    /// <summary>
    /// Whether any costs have been recorded in this context.
    /// </summary>
    public bool HasCosts => _modelCosts.Count > 0 || _toolCosts.Count > 0;
}
```

### 4.5 Model Pricing Configuration

```csharp
public sealed class ModelPricing
{
    /// <summary>Cost per 1,000 input tokens in USD.</summary>
    public required decimal InputPer1K { get; init; }

    /// <summary>Cost per 1,000 output tokens in USD.</summary>
    public required decimal OutputPer1K { get; init; }
}

public sealed class CostTrackingOptions
{
    /// <summary>Per-model pricing configuration.</summary>
    public Dictionary<string, ModelPricing> ModelPricing { get; set; } = [];

    /// <summary>Default cost for tool executions when not specified. Default: $0.001.</summary>
    public decimal DefaultToolExecutionCost { get; set; } = 0.001m;

    /// <summary>Whether to report usage to TenantService. Default: true.</summary>
    public bool ReportUsageEnabled { get; set; } = true;
}
```

### 4.6 gRPC Cost Reporting Interceptor

```csharp
/// <summary>
/// Server-side gRPC interceptor that auto-reports accumulated request cost
/// to TenantService after each request completes.
/// </summary>
public sealed class CostReportingInterceptor : Interceptor
{
    // After the handler completes:
    // 1. Reads RequestCostContext from scoped DI
    // 2. If HasCosts, calls ICostTracker.TrackAsync
    // 3. Fire-and-forget reports to TenantService.RecordUsage
    // 4. Logs cost breakdown at Debug level
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation);
}
```

### 4.7 Extension Method

```csharp
public static class CostTrackingServiceCollectionExtensions
{
    /// <summary>
    /// Registers cost tracking services: ICostCalculator, ICostTracker,
    /// RequestCostContext (scoped), and CostReportingInterceptor.
    /// </summary>
    public static IServiceCollection AddPlatformCostTracking(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.Configure<CostTrackingOptions>(configuration.GetSection("CostTracking"));
        services.AddSingleton<ICostCalculator, CostCalculator>();
        services.AddScoped<RequestCostContext>();
        services.AddScoped<ICostTracker, CostTracker>();
        services.AddSingleton<CostReportingInterceptor>();
        return services;
    }
}
```

---

## 5. Configuration & Registration

### Service Registration

```csharp
// Program.cs of consuming service (RuntimeService, AgentService, etc.)
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddPlatformCostTracking(builder.Configuration);
```

### Configuration (appsettings.json)

```json
{
  "CostTracking": {
    "ModelPricing": {
      "gpt-4o": {
        "InputPer1K": 0.005,
        "OutputPer1K": 0.015
      },
      "gpt-4o-mini": {
        "InputPer1K": 0.00015,
        "OutputPer1K": 0.0006
      },
      "claude-3.5-sonnet": {
        "InputPer1K": 0.003,
        "OutputPer1K": 0.015
      },
      "claude-3.5-haiku": {
        "InputPer1K": 0.001,
        "OutputPer1K": 0.005
      },
      "gemini-2.0-flash": {
        "InputPer1K": 0.0001,
        "OutputPer1K": 0.0004
      }
    },
    "DefaultToolExecutionCost": 0.001,
    "ReportUsageEnabled": true
  }
}
```

### gRPC Server Integration

```csharp
// When configuring gRPC server, add the cost reporting interceptor
builder.Services.AddGrpc(options =>
{
    options.Interceptors.Add<CostReportingInterceptor>();
});
```

---

## 6. Usage Examples

### 6.1 Basic Cost Calculation

```csharp
public class LlmInvoker(ICostCalculator costCalculator)
{
    public decimal CalculateInvocationCost(string model, int inputTokens, int outputTokens)
    {
        return costCalculator.CalculateCost(model, inputTokens, outputTokens);
        // For gpt-4o with 1000 input, 500 output:
        // (1000 / 1000 * 0.005) + (500 / 1000 * 0.015) = $0.0125
    }
}
```

### 6.2 Accumulating Cost in a Request

```csharp
public class AgentExecutionService(
    RequestCostContext costContext,
    ILlmClient llmClient,
    IToolExecutor toolExecutor)
{
    public async Task<ExecutionResult> ExecuteAgentAsync(ExecuteAgentRequest request, CancellationToken ct)
    {
        // Step 1: Initial LLM call to plan
        var planResponse = await llmClient.InvokeAsync("gpt-4o", request.Prompt, ct);
        costContext.AddModelCost("gpt-4o", planResponse.InputTokens, planResponse.OutputTokens);

        // Step 2: Execute tools identified in the plan
        foreach (var toolCall in planResponse.ToolCalls)
        {
            var toolResult = await toolExecutor.ExecuteAsync(toolCall, ct);
            costContext.AddToolExecutionCost(toolCall.ToolName);
        }

        // Step 3: Final LLM call with tool results
        var finalResponse = await llmClient.InvokeAsync("gpt-4o", buildFinalPrompt(planResponse, toolResults), ct);
        costContext.AddModelCost("gpt-4o", finalResponse.InputTokens, finalResponse.OutputTokens);

        // Cost breakdown is auto-reported by CostReportingInterceptor when request completes
        var breakdown = costContext.GetBreakdown();

        return new ExecutionResult
        {
            Response = finalResponse.Content,
            TotalCost = breakdown.TotalCost,
            TotalTokens = breakdown.TotalTokens
        };
    }
}
```

### 6.3 Explicit Cost Tracking

```csharp
public class ModelRouterService(ICostTracker costTracker, RequestCostContext costContext)
{
    public async Task<RoutingResult> RouteAndInvokeAsync(RoutingRequest request, CancellationToken ct)
    {
        // ... model routing and invocation logic ...

        // Explicitly track cost (in addition to auto-reporting)
        await costTracker.TrackAsync(
            tenantId: request.TenantId,
            agentId: request.AgentId,
            skillId: request.SkillId,
            correlationId: request.CorrelationId,
            breakdown: costContext.GetBreakdown(),
            ct: ct);
    }
}
```

### 6.4 Checking Model Pricing

```csharp
public class PricingController(ICostCalculator calculator)
{
    [HttpGet("pricing/{modelName}")]
    public IActionResult GetModelPricing(string modelName)
    {
        var pricing = calculator.GetModelPricing(modelName);
        if (pricing is null)
            return NotFound($"No pricing configured for model '{modelName}'");

        return Ok(new
        {
            Model = modelName,
            InputCostPer1KTokens = pricing.InputPer1K,
            OutputCostPer1KTokens = pricing.OutputPer1K,
            EstimatedCostFor1KRoundTrip = pricing.InputPer1K + pricing.OutputPer1K
        });
    }
}
```

---

## 7. Integration with Other Platform Packages

| Package | Integration |
|---|---|
| **Platform.Common** | Uses `Result<T>` for cost calculation outcomes, `Guard` for validation |
| **Platform.Observability** | Uses `ICorrelationIdAccessor` to tag cost entries with correlation ID |
| **Platform.Security** | Uses `ITenantContextAccessor` to identify which tenant incurred the cost |
| **Platform.gRPC** | `CostReportingInterceptor` runs as a gRPC server interceptor; uses gRPC client to call TenantService |
| **Platform.AuditLog** | Independent — cost tracking is runtime; audit is admin. No direct integration. |
| **Platform.Messaging** | Cost events could be published via Service Bus for async processing (optional) |
| **Platform.Data** | N/A — cost tracking does not use EF Core; reports to TenantService via gRPC |

### Dependency Direction

```
Platform.Common + Platform.Observability + Platform.Security
    ↑
Platform.CostTracking
    ↑
RuntimeService, ModelRouterService (primary consumers)
```

---

## 8. Error Handling

### Cost Calculation Errors

| Scenario | Behavior |
|---|---|
| Unknown model name | Returns `0m` cost, logs warning — does not fail the request |
| Negative token count | Guard throws `ArgumentOutOfRangeException` — programmer error |
| Pricing config missing | Falls back to zero cost with warning log |

### Cost Reporting Errors

| Scenario | Behavior |
|---|---|
| TenantService unavailable | Retries with exponential backoff (3 attempts), then logs error and continues |
| RequestCostContext has no costs | Interceptor skips reporting silently |
| Cost tracker persistence fails | Logs error, does NOT fail the business request |

### Design Principle: Cost Tracking Failures Must Not Block Business Operations

```csharp
// CostReportingInterceptor — fire-and-forget with error handling
try
{
    var breakdown = costContext.GetBreakdown();
    if (costContext.HasCosts)
    {
        await costTracker.TrackAsync(tenantId, agentId, skillId, correlationId, breakdown, ct);
    }
}
catch (Exception ex)
{
    _logger.LogError(ex, "Failed to report cost for correlation {CorrelationId}. Total: {TotalCost:C4}",
        correlationId, breakdown.TotalCost);
    // Do NOT re-throw — cost reporting failure must not affect the user's request
}
```

---

## 9. Testing Strategy

### 9.1 Testing Cost Calculation

```csharp
[Fact]
public void CalculateCost_Gpt4o_ShouldCalculateCorrectly()
{
    var options = Options.Create(new CostTrackingOptions
    {
        ModelPricing = new()
        {
            ["gpt-4o"] = new ModelPricing { InputPer1K = 0.005m, OutputPer1K = 0.015m }
        }
    });
    var calculator = new CostCalculator(options);

    var cost = calculator.CalculateCost("gpt-4o", inputTokens: 1000, outputTokens: 500);

    cost.Should().Be(0.0125m); // (1000/1000 * 0.005) + (500/1000 * 0.015)
}

[Fact]
public void CalculateCost_UnknownModel_ShouldReturnZero()
{
    var calculator = new CostCalculator(Options.Create(new CostTrackingOptions()));

    var cost = calculator.CalculateCost("unknown-model", 1000, 500);

    cost.Should().Be(0m);
}
```

### 9.2 Testing RequestCostContext

```csharp
[Fact]
public void RequestCostContext_ShouldAccumulateCosts()
{
    var context = CreateRequestCostContext();

    context.AddModelCost("gpt-4o", 1000, 500);
    context.AddModelCost("gpt-4o", 800, 300);
    context.AddToolExecutionCost("web-search");

    var breakdown = context.GetBreakdown();

    breakdown.ModelCosts.Should().HaveCount(2);
    breakdown.ToolCosts.Should().HaveCount(1);
    breakdown.TotalTokens.Should().Be(2600); // 1000+500+800+300
    breakdown.TotalCost.Should().BeGreaterThan(0);
}
```

### 9.3 Testing gRPC Interceptor

```csharp
[Fact]
public async Task CostReportingInterceptor_WithCosts_ShouldReport()
{
    var mockTracker = new Mock<ICostTracker>();
    var costContext = CreateRequestCostContext();
    costContext.AddModelCost("gpt-4o", 500, 200);

    var interceptor = new CostReportingInterceptor(mockTracker.Object, costContext, ...);

    await interceptor.UnaryServerHandler(request, context, continuation);

    mockTracker.Verify(x => x.TrackAsync(
        It.IsAny<Guid>(), It.IsAny<Guid?>(), It.IsAny<Guid?>(),
        It.IsAny<string>(), It.Is<CostBreakdown>(b => b.TotalCost > 0),
        It.IsAny<CancellationToken>()), Times.Once);
}
```

### 9.4 Testing with Mock Cost Context

```csharp
// In service unit tests, mock RequestCostContext
var mockContext = new Mock<RequestCostContext>();
mockContext.Setup(x => x.HasCosts).Returns(true);
mockContext.Setup(x => x.GetBreakdown()).Returns(new CostBreakdown
{
    ModelCosts = [new ModelCostEntry("gpt-4o", 100, 50, 0.00125m)],
    ToolCosts = []
});
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.CostTracking</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Cost calculation and tracking for SmartSphere.GenAgent runtime services</Description>
  <PackageTags>smartsphere;genagent;cost;tracking;billing;tokens</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Pricing config fix | Patch | 1.0.0 → 1.0.1 |
| New cost calculation method | Minor | 1.0.1 → 1.1.0 |
| Breaking change to ICostCalculator | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
dotnet pack src/packages/SmartSphere.GenAgent.Platform.CostTracking -c Release -o ./artifacts
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.CostTracking.*.nupkg --source "SmartSphereFeed"
```

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.CostTracking/
├── Calculation/
│   ├── CostCalculator.cs
│   └── ICostCalculator.cs
├── Configuration/
│   ├── CostTrackingOptions.cs
│   └── ModelPricing.cs
├── Context/
│   └── RequestCostContext.cs
├── Interceptors/
│   └── CostReportingInterceptor.cs
├── Models/
│   ├── CostBreakdown.cs
│   ├── ModelCostEntry.cs
│   └── ToolCostEntry.cs
├── Tracking/
│   ├── CostTracker.cs
│   └── ICostTracker.cs
└── CostTrackingServiceCollectionExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Interfaces | `I` prefix | `ICostCalculator`, `ICostTracker` |
| Scoped contexts | `*Context` | `RequestCostContext` |
| Configuration | `*Options` / `*Pricing` | `CostTrackingOptions`, `ModelPricing` |
| Interceptors | `*Interceptor` | `CostReportingInterceptor` |

### Coding Rules

- All monetary values use `decimal` — never `float` or `double`.
- `RequestCostContext` is **scoped** — one instance per request/scope.
- Token counts are `int` — never negative (guarded at input).
- Model pricing is **configuration-driven** — never hard-coded.
- Cost reporting failures are logged but never propagated.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Decimal precision** — all cost calculations must use `decimal` to avoid floating-point errors. Never use `double`.
2. **Scoped context** — `RequestCostContext` must remain scoped. Changing to singleton or transient would break cost accumulation.
3. **Fire-and-forget reporting** — the gRPC interceptor must never fail the business request due to cost reporting errors.
4. **Pricing config is hot-reloadable** — use `IOptionsMonitor<CostTrackingOptions>` to pick up config changes without restart.

### When Using This Package from a Service

1. **Call `AddPlatformCostTracking(configuration)` in Program.cs**.
2. **Inject `RequestCostContext`** in any service that makes LLM calls or executes tools.
3. **Call `AddModelCost()` after each LLM invocation** with the token counts from the response.
4. **Call `AddToolExecutionCost()` after each tool execution**.
5. **The gRPC interceptor handles reporting** — you do not need to explicitly report costs.
6. **Configure model pricing** in `appsettings.json` under `CostTracking:ModelPricing`.

### Common Mistakes to Avoid

- Do NOT use `double` or `float` for costs — always `decimal`.
- Do NOT forget to add model pricing config for new models — unknown models get zero cost.
- Do NOT create a new `RequestCostContext` manually — always inject the scoped instance.
- Do NOT report cost explicitly if the gRPC interceptor is active — it would double-count.
- Do NOT hard-code model pricing — it must come from configuration.

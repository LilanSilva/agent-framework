# SmartSphere.GenAgent.Platform.Common — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.Common package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.Common** is the foundational shared library of the SmartSphere.GenAgent Multi-Agent Platform. It provides base building blocks consumed by **every** service and **every other platform package**. This package has **zero infrastructure dependencies** — it contains only abstractions, primitives, and utilities.

### Core Responsibilities

| Capability | Description |
|---|---|
| Result Pattern | `Result<T>` monad for operation outcomes — eliminates exceptions for expected failures |
| Base Entities | `BaseEntity`, `AuditableEntity` — consistent Id, timestamps, concurrency tokens |
| Value Objects | `ValueObject` base class with structural equality |
| Repository Abstractions | `IRepository<T>`, `IUnitOfWork` interfaces consumed by `Platform.Data` |
| Pagination | `PagedRequest`, `PagedResponse<T>` for consistent list endpoints |
| Guard Clauses | `Guard.Against.Null`, `Guard.Against.Empty`, `Guard.Against.OutOfRange`, etc. |
| Common Exceptions | `NotFoundException`, `ConflictException`, `ValidationException`, `ForbiddenException` |
| Date/Time Abstraction | `ISystemClock` for deterministic testing |
| Extension Methods | String, GUID, enumerable, and dictionary helpers |
| Constants | Error codes, HTTP header names, JWT claim types, service names |

### What This Package Is NOT

- **Not an infrastructure package** — no EF Core, no Redis, no HTTP clients
- **Not a configuration package** — no `IConfiguration` or `IOptions<T>` usage
- **Not deployed** — consumed as a NuGet reference; no startup, no DI registration required for core types

---

## 2. Architecture & Design Patterns

### Result Pattern (Railway-Oriented Programming)

All service-layer methods return `Result<T>` instead of throwing exceptions for business rule violations. This forces callers to handle both success and failure paths explicitly.

```
Controller/Handler
    │
    ▼
Service method returns Result<T>
    │
    ├── Success(T value)  →  200 OK / map to response DTO
    │
    └── Failure(Error)    →  map Error.Code to HTTP status
```

### Base Entity Hierarchy

```
BaseEntity (Id: Guid, ConcurrencyToken: byte[])
    │
    └── AuditableEntity (CreatedAt, UpdatedAt, CreatedBy, UpdatedBy)
            │
            └── SoftDeletableEntity (IsActive, DeletedAt, DeletedBy)
```

### Value Object Pattern

Value objects override `Equals` and `GetHashCode` based on component values, not reference identity. Used for domain concepts like `Money`, `EmailAddress`, `TenantId`.

### Specification Pattern (Abstractions)

`ISpecification<T>` defines a composable query predicate with optional includes, ordering, and pagination. Concrete implementation lives in `Platform.Data`.

### Guard Clause Pattern

Fail-fast validation at method boundaries. Guard methods throw `ArgumentException` or `ArgumentNullException` — used for programmer errors, not user input validation.

---

## 3. Complete Technology Stack

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>13</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PackageId>SmartSphere.GenAgent.Platform.Common</PackageId>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <!-- ZERO external dependencies — only BCL -->
    <!-- This package intentionally has no NuGet dependencies -->
    <!-- to remain the lightest possible shared reference -->
  </ItemGroup>
</Project>
```

| Dependency | Version | Purpose |
|---|---|---|
| *(none)* | — | This package depends only on the .NET 10 BCL |

> **Design Decision**: Platform.Common intentionally has zero NuGet dependencies. Any functionality that would require an external package belongs in a higher-level platform package.

---

## 4. Public API Surface

### 4.1 Result Pattern

```csharp
// ── Result<T> ──────────────────────────────────────────────
public class Result<T>
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public T Value { get; }            // throws if IsFailure
    public Error Error { get; }        // throws if IsSuccess

    public static Result<T> Success(T value);
    public static Result<T> Failure(Error error);
    public static Result<T> Failure(string code, string message);

    // Monadic operations
    public Result<TNext> Map<TNext>(Func<T, TNext> mapper);
    public Result<TNext> Bind<TNext>(Func<T, Result<TNext>> binder);
    public T GetValueOrDefault(T defaultValue);
    public Result<T> Ensure(Func<T, bool> predicate, Error error);
    public Result<T> Tap(Action<T> action);
}

// ── Non-generic Result ─────────────────────────────────────
public class Result
{
    public static Result Success();
    public static Result Failure(Error error);
    public static Result<T> Success<T>(T value);
    public static Result<T> Failure<T>(Error error);
}

// ── Error ──────────────────────────────────────────────────
public sealed record Error(string Code, string Message)
{
    public static readonly Error None = new(string.Empty, string.Empty);
    public static Error Validation(string message) => new(ErrorCodes.Validation, message);
    public static Error NotFound(string entity, object id) =>
        new(ErrorCodes.NotFound, $"{entity} with id '{id}' was not found.");
    public static Error Conflict(string message) => new(ErrorCodes.Conflict, message);
    public static Error Forbidden(string message) => new(ErrorCodes.Forbidden, message);
    public static Error Unexpected(string message) => new(ErrorCodes.Unexpected, message);
}
```

### 4.2 Base Entity Classes

```csharp
// ── BaseEntity ─────────────────────────────────────────────
public abstract class BaseEntity
{
    public Guid Id { get; protected set; } = Guid.NewGuid();

    [Timestamp]
    public byte[] ConcurrencyToken { get; set; } = [];

    private readonly List<IDomainEvent> _domainEvents = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    public void AddDomainEvent(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}

// ── AuditableEntity ────────────────────────────────────────
public abstract class AuditableEntity : BaseEntity
{
    public DateTimeOffset CreatedAt { get; set; }
    public string? CreatedBy { get; set; }
    public DateTimeOffset? UpdatedAt { get; set; }
    public string? UpdatedBy { get; set; }
}

// ── SoftDeletableEntity ────────────────────────────────────
public abstract class SoftDeletableEntity : AuditableEntity
{
    public bool IsActive { get; set; } = true;
    public DateTimeOffset? DeletedAt { get; set; }
    public string? DeletedBy { get; set; }
}
```

### 4.3 Value Object Base Class

```csharp
public abstract class ValueObject : IEquatable<ValueObject>
{
    protected abstract IEnumerable<object?> GetEqualityComponents();

    public bool Equals(ValueObject? other)
    {
        if (other is null || other.GetType() != GetType()) return false;
        return GetEqualityComponents().SequenceEqual(other.GetEqualityComponents());
    }

    public override bool Equals(object? obj) => Equals(obj as ValueObject);
    public override int GetHashCode() =>
        GetEqualityComponents()
            .Aggregate(0, (hash, component) =>
                HashCode.Combine(hash, component?.GetHashCode() ?? 0));

    public static bool operator ==(ValueObject? left, ValueObject? right) =>
        Equals(left, right);
    public static bool operator !=(ValueObject? left, ValueObject? right) =>
        !Equals(left, right);
}
```

### 4.4 Domain Event Interface

```csharp
public interface IDomainEvent
{
    Guid EventId { get; }
    DateTimeOffset OccurredAt { get; }
}

public abstract record DomainEventBase : IDomainEvent
{
    public Guid EventId { get; init; } = Guid.NewGuid();
    public DateTimeOffset OccurredAt { get; init; } = DateTimeOffset.UtcNow;
}
```

### 4.5 Repository & Unit of Work Interfaces

```csharp
public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<IReadOnlyList<T>> GetAllAsync(CancellationToken ct = default);
    Task<IReadOnlyList<T>> FindAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task<T?> FindOneAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task<int> CountAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task<bool> ExistsAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task<PagedResponse<T>> GetPagedAsync(ISpecification<T> spec, PagedRequest paging, CancellationToken ct = default);
    void Add(T entity);
    void Update(T entity);
    void Remove(T entity);
}

public interface IUnitOfWork : IDisposable
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
    Task BeginTransactionAsync(CancellationToken ct = default);
    Task CommitTransactionAsync(CancellationToken ct = default);
    Task RollbackTransactionAsync(CancellationToken ct = default);
}
```

### 4.6 Specification Pattern

```csharp
public interface ISpecification<T> where T : BaseEntity
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    List<string> IncludeStrings { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    Expression<Func<T, object>>? OrderByDescending { get; }
    int? Skip { get; }
    int? Take { get; }
    bool AsNoTracking { get; }
}

public abstract class Specification<T> : ISpecification<T> where T : BaseEntity
{
    public Expression<Func<T, bool>>? Criteria { get; private set; }
    public List<Expression<Func<T, object>>> Includes { get; } = [];
    public List<string> IncludeStrings { get; } = [];
    public Expression<Func<T, object>>? OrderBy { get; private set; }
    public Expression<Func<T, object>>? OrderByDescending { get; private set; }
    public int? Skip { get; private set; }
    public int? Take { get; private set; }
    public bool AsNoTracking { get; private set; } = true;

    protected void Where(Expression<Func<T, bool>> criteria) => Criteria = criteria;
    protected void AddInclude(Expression<Func<T, object>> include) => Includes.Add(include);
    protected void AddInclude(string includeString) => IncludeStrings.Add(includeString);
    protected void ApplyOrderBy(Expression<Func<T, object>> orderBy) => OrderBy = orderBy;
    protected void ApplyOrderByDescending(Expression<Func<T, object>> orderBy) => OrderByDescending = orderBy;
    protected void ApplyPaging(int skip, int take) { Skip = skip; Take = take; }
    protected void ApplyAsNoTracking(bool asNoTracking = true) => AsNoTracking = asNoTracking;
}
```

### 4.7 Pagination Models

```csharp
public sealed record PagedRequest
{
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 20;
    public string? SortBy { get; init; }
    public bool SortDescending { get; init; }

    public int Skip => (Page - 1) * PageSize;

    // Enforce limits
    public const int MaxPageSize = 100;

    public PagedRequest Sanitize() => this with
    {
        Page = Math.Max(1, Page),
        PageSize = Math.Clamp(PageSize, 1, MaxPageSize)
    };
}

public sealed record PagedResponse<T>
{
    public required IReadOnlyList<T> Items { get; init; }
    public required int TotalCount { get; init; }
    public required int Page { get; init; }
    public required int PageSize { get; init; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPreviousPage => Page > 1;
    public bool HasNextPage => Page < TotalPages;
}
```

### 4.8 Guard Clauses

```csharp
public static class Guard
{
    public static class Against
    {
        public static T Null<T>(T? value, [CallerArgumentExpression(nameof(value))] string? paramName = null)
            where T : class
        {
            ArgumentNullException.ThrowIfNull(value, paramName);
            return value;
        }

        public static string Empty(string? value, [CallerArgumentExpression(nameof(value))] string? paramName = null)
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Value cannot be null or empty.", paramName);
            return value;
        }

        public static Guid EmptyGuid(Guid value, [CallerArgumentExpression(nameof(value))] string? paramName = null)
        {
            if (value == Guid.Empty)
                throw new ArgumentException("GUID cannot be empty.", paramName);
            return value;
        }

        public static T OutOfRange<T>(T value, T min, T max, [CallerArgumentExpression(nameof(value))] string? paramName = null)
            where T : IComparable<T>
        {
            if (value.CompareTo(min) < 0 || value.CompareTo(max) > 0)
                throw new ArgumentOutOfRangeException(paramName, value, $"Value must be between {min} and {max}.");
            return value;
        }

        public static int Negative(int value, [CallerArgumentExpression(nameof(value))] string? paramName = null)
        {
            if (value < 0)
                throw new ArgumentOutOfRangeException(paramName, value, "Value cannot be negative.");
            return value;
        }

        public static IReadOnlyCollection<T> EmptyCollection<T>(IReadOnlyCollection<T> collection,
            [CallerArgumentExpression(nameof(collection))] string? paramName = null)
        {
            if (collection.Count == 0)
                throw new ArgumentException("Collection cannot be empty.", paramName);
            return collection;
        }
    }
}
```

### 4.9 Common Exceptions

```csharp
public class NotFoundException : Exception
{
    public string EntityType { get; }
    public object EntityId { get; }

    public NotFoundException(string entityType, object entityId)
        : base($"{entityType} with id '{entityId}' was not found.")
    {
        EntityType = entityType;
        EntityId = entityId;
    }
}

public class ConflictException : Exception
{
    public ConflictException(string message) : base(message) { }
}

public class ValidationException : Exception
{
    public IReadOnlyDictionary<string, string[]> Errors { get; }

    public ValidationException(IReadOnlyDictionary<string, string[]> errors)
        : base("One or more validation errors occurred.")
    {
        Errors = errors;
    }

    public ValidationException(string field, string error)
        : this(new Dictionary<string, string[]> { [field] = [error] }) { }
}

public class ForbiddenException : Exception
{
    public ForbiddenException(string message = "Access denied.") : base(message) { }
}
```

### 4.10 Date/Time Abstraction

```csharp
public interface ISystemClock
{
    DateTimeOffset UtcNow { get; }
}

public sealed class SystemClock : ISystemClock
{
    public DateTimeOffset UtcNow => DateTimeOffset.UtcNow;
}
```

### 4.11 Extension Methods

```csharp
// ── String Extensions ──────────────────────────────────────
public static class StringExtensions
{
    public static string ToSnakeCase(this string value);
    public static string ToCamelCase(this string value);
    public static string Truncate(this string value, int maxLength, string suffix = "...");
    public static bool IsNullOrEmpty(this string? value);
    public static string? NullIfEmpty(this string? value);
    public static string ToSlug(this string value);
}

// ── GUID Extensions ────────────────────────────────────────
public static class GuidExtensions
{
    public static bool IsEmpty(this Guid value) => value == Guid.Empty;
    public static bool IsNotEmpty(this Guid value) => value != Guid.Empty;
    public static string ToShortString(this Guid value) => value.ToString("N")[..8];
}

// ── Enumerable Extensions ──────────────────────────────────
public static class EnumerableExtensions
{
    public static bool IsNullOrEmpty<T>(this IEnumerable<T>? source);
    public static IEnumerable<IEnumerable<T>> Batch<T>(this IEnumerable<T> source, int batchSize);
    public static async Task<List<TResult>> SelectAsync<T, TResult>(
        this IEnumerable<T> source, Func<T, Task<TResult>> selector);
}

// ── Dictionary Extensions ──────────────────────────────────
public static class DictionaryExtensions
{
    public static TValue GetOrAdd<TKey, TValue>(this IDictionary<TKey, TValue> dict,
        TKey key, Func<TKey, TValue> factory);
    public static TValue? GetValueOrDefault<TKey, TValue>(this IReadOnlyDictionary<TKey, TValue> dict,
        TKey key, TValue? defaultValue = default);
}
```

### 4.12 Constants

```csharp
public static class ErrorCodes
{
    public const string Validation = "VALIDATION_ERROR";
    public const string NotFound = "NOT_FOUND";
    public const string Conflict = "CONFLICT";
    public const string Forbidden = "FORBIDDEN";
    public const string Unauthorized = "UNAUTHORIZED";
    public const string Unexpected = "UNEXPECTED_ERROR";
    public const string RateLimited = "RATE_LIMITED";
    public const string QuotaExceeded = "QUOTA_EXCEEDED";
    public const string ServiceUnavailable = "SERVICE_UNAVAILABLE";
    public const string ExternalServiceError = "EXTERNAL_SERVICE_ERROR";
}

public static class HeaderNames
{
    public const string CorrelationId = "X-Correlation-Id";
    public const string TenantId = "X-Tenant-Id";
    public const string ApiKey = "X-Api-Key";
    public const string RequestedBy = "X-Requested-By";
    public const string ServiceName = "X-Service-Name";
}

public static class ClaimTypes
{
    public const string TenantId = "tenant_id";
    public const string UserId = "sub";
    public const string Email = "email";
    public const string Role = "role";
    public const string DisplayName = "name";
}

public static class ServiceNames
{
    public const string TenantService = "tenant-service";
    public const string AgentService = "agent-service";
    public const string SkillService = "skill-service";
    public const string ModelRouterService = "model-router-service";
    public const string RuntimeService = "runtime-service";
    public const string KnowledgeBaseService = "knowledge-base-service";
    public const string SchedulerService = "scheduler-service";
    public const string AuditService = "audit-service";
    public const string NotificationService = "notification-service";
    public const string GatewayService = "gateway-service";
}
```

---

## 5. Configuration & Registration

Platform.Common requires **no DI registration** for its core types — they are plain C# classes, records, and interfaces. However, a convenience method is provided for the `ISystemClock` abstraction:

```csharp
// In Program.cs or Startup.cs of consuming service
using SmartSphere.GenAgent.Platform.Common;

builder.Services.AddPlatformCommon();
```

### Extension Method Implementation

```csharp
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddPlatformCommon(this IServiceCollection services)
    {
        services.TryAddSingleton<ISystemClock, SystemClock>();
        return services;
    }
}
```

> **Note**: Most types (Result, Guard, base entities, extensions) are used directly without DI. Only `ISystemClock` benefits from registration for testability.

---

## 6. Usage Examples

### 6.1 Returning Results from Service Methods

```csharp
public class AgentService
{
    private readonly IRepository<Agent> _repository;
    private readonly IUnitOfWork _unitOfWork;

    public async Task<Result<AgentResponse>> GetByIdAsync(Guid id, CancellationToken ct)
    {
        var agent = await _repository.GetByIdAsync(id, ct);
        if (agent is null)
            return Result<AgentResponse>.Failure(Error.NotFound("Agent", id));

        return Result<AgentResponse>.Success(agent.ToResponse());
    }

    public async Task<Result<AgentResponse>> CreateAsync(CreateAgentCommand command, CancellationToken ct)
    {
        Guard.Against.Empty(command.Name);
        Guard.Against.EmptyGuid(command.TenantId);

        var existing = await _repository.FindOneAsync(
            new AgentByNameSpec(command.TenantId, command.Name), ct);
        if (existing is not null)
            return Result<AgentResponse>.Failure(
                Error.Conflict($"Agent with name '{command.Name}' already exists."));

        var agent = new Agent(command.Name, command.TenantId, command.Description);
        _repository.Add(agent);
        await _unitOfWork.SaveChangesAsync(ct);

        return Result<AgentResponse>.Success(agent.ToResponse());
    }
}
```

### 6.2 Chaining Results with Map and Bind

```csharp
public async Task<Result<AgentDetailResponse>> GetAgentWithSkillsAsync(Guid agentId, CancellationToken ct)
{
    var agentResult = await GetByIdAsync(agentId, ct);

    return await agentResult
        .Map(agent => new AgentDetailResponse
        {
            Id = agent.Id,
            Name = agent.Name,
            Description = agent.Description
        })
        .Bind(async response =>
        {
            var skills = await _skillClient.GetSkillsForAgentAsync(agentId, ct);
            return skills.Map(s =>
            {
                response.Skills = s;
                return response;
            });
        });
}
```

### 6.3 Creating Custom Value Objects

```csharp
public sealed class EmailAddress : ValueObject
{
    public string Value { get; }

    private EmailAddress(string value) => Value = value;

    public static Result<EmailAddress> Create(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return Result<EmailAddress>.Failure(Error.Validation("Email is required."));

        if (!email.Contains('@'))
            return Result<EmailAddress>.Failure(Error.Validation("Invalid email format."));

        return Result<EmailAddress>.Success(new EmailAddress(email.ToLowerInvariant()));
    }

    protected override IEnumerable<object?> GetEqualityComponents()
    {
        yield return Value;
    }

    public override string ToString() => Value;
    public static implicit operator string(EmailAddress email) => email.Value;
}
```

### 6.4 Building Specifications

```csharp
public sealed class ActiveAgentsByTenantSpec : Specification<Agent>
{
    public ActiveAgentsByTenantSpec(Guid tenantId, string? searchTerm = null)
    {
        Where(a => a.TenantId == tenantId && a.IsActive);

        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            Where(a => a.TenantId == tenantId
                     && a.IsActive
                     && a.Name.Contains(searchTerm));
        }

        AddInclude(a => a.Skills);
        ApplyOrderByDescending(a => a.CreatedAt);
    }
}

// Usage
var spec = new ActiveAgentsByTenantSpec(tenantId, "chatbot");
var agents = await _repository.FindAsync(spec, ct);
var paged = await _repository.GetPagedAsync(spec, new PagedRequest { Page = 1, PageSize = 20 }, ct);
```

### 6.5 Using Guard Clauses

```csharp
public class SkillService
{
    public async Task<Result<Skill>> AssignSkillAsync(Guid agentId, Guid skillId, int priority)
    {
        Guard.Against.EmptyGuid(agentId);
        Guard.Against.EmptyGuid(skillId);
        Guard.Against.OutOfRange(priority, 1, 100);

        // Business logic follows...
    }
}
```

### 6.6 Pagination in API Controllers

```csharp
[HttpGet]
public async Task<IActionResult> GetAgents([FromQuery] PagedRequest request)
{
    var sanitized = request.Sanitize();
    var result = await _agentService.GetPagedAsync(sanitized, HttpContext.RequestAborted);

    return result.IsSuccess
        ? Ok(result.Value)
        : result.Error.Code switch
        {
            ErrorCodes.Validation => BadRequest(result.Error),
            ErrorCodes.NotFound => NotFound(result.Error),
            _ => StatusCode(500, result.Error)
        };
}
```

---

## 7. Integration with Other Platform Packages

| Package | How It Uses Platform.Common |
|---|---|
| **Platform.Data** | Implements `IRepository<T>`, `IUnitOfWork`, `ISpecification<T>` evaluator against EF Core |
| **Platform.AuditLog** | Uses `AuditableEntity`, `ISystemClock`, `ErrorCodes` |
| **Platform.Security** | Uses `ClaimTypes`, `HeaderNames`, common exceptions for auth failures |
| **Platform.Observability** | Uses `HeaderNames.CorrelationId`, `ServiceNames` for log enrichment |
| **Platform.Messaging** | Uses `IDomainEvent` as base for integration events, `Guard` clauses |
| **Platform.CostTracking** | Uses `Result<T>` for cost calculation outcomes, `Guard` for validation |
| **Platform.gRPC** | Uses `HeaderNames`, common exceptions for status code mapping |
| **All Services** | Use `Result<T>`, base entities, pagination, guard clauses, constants |

### Dependency Direction

```
Platform.Common  ← has NO dependencies on other platform packages
      ↑
      │  referenced by
      │
All other Platform.* packages + all services
```

---

## 8. Error Handling

### Exception Philosophy

| Error Type | Mechanism | When to Use |
|---|---|---|
| Expected business failures | `Result<T>.Failure(Error)` | Entity not found, validation fails, duplicate detected |
| Programmer errors | `Guard.Against.*` → `ArgumentException` | Null arguments, empty GUIDs, out-of-range values |
| Truly exceptional situations | Typed exceptions (`NotFoundException`, etc.) | Infrastructure failures, invariant violations |

### Error Code to HTTP Status Mapping

```csharp
public static int ToHttpStatusCode(this Error error) => error.Code switch
{
    ErrorCodes.Validation => 400,
    ErrorCodes.Unauthorized => 401,
    ErrorCodes.Forbidden => 403,
    ErrorCodes.NotFound => 404,
    ErrorCodes.Conflict => 409,
    ErrorCodes.RateLimited => 429,
    ErrorCodes.QuotaExceeded => 429,
    ErrorCodes.Unexpected => 500,
    ErrorCodes.ServiceUnavailable => 503,
    ErrorCodes.ExternalServiceError => 502,
    _ => 500
};
```

### Anti-Patterns to Avoid

- **Never** throw exceptions for expected business failures — use `Result<T>`
- **Never** catch `Exception` broadly — catch specific types
- **Never** return `null` from service methods where `Result<T>` is appropriate
- **Never** use string error messages as control flow — use `Error.Code`

---

## 9. Testing Strategy

### 9.1 Testing Result<T> Flows

```csharp
[Fact]
public void Success_ShouldContainValue()
{
    var result = Result<int>.Success(42);

    result.IsSuccess.Should().BeTrue();
    result.Value.Should().Be(42);
}

[Fact]
public void Failure_ShouldContainError()
{
    var result = Result<int>.Failure(Error.NotFound("Agent", Guid.NewGuid()));

    result.IsFailure.Should().BeTrue();
    result.Error.Code.Should().Be(ErrorCodes.NotFound);
}

[Fact]
public void Map_OnSuccess_ShouldTransformValue()
{
    var result = Result<int>.Success(42)
        .Map(x => x.ToString());

    result.IsSuccess.Should().BeTrue();
    result.Value.Should().Be("42");
}

[Fact]
public void Map_OnFailure_ShouldPropagateError()
{
    var error = Error.Validation("bad input");
    var result = Result<int>.Failure(error)
        .Map(x => x.ToString());

    result.IsFailure.Should().BeTrue();
    result.Error.Should().Be(error);
}
```

### 9.2 Testing Value Objects

```csharp
[Fact]
public void ValueObjects_WithSameComponents_ShouldBeEqual()
{
    var email1 = EmailAddress.Create("test@example.com").Value;
    var email2 = EmailAddress.Create("TEST@example.com").Value;

    email1.Should().Be(email2); // both lowercased
}

[Fact]
public void ValueObjects_WithDifferentComponents_ShouldNotBeEqual()
{
    var email1 = EmailAddress.Create("a@example.com").Value;
    var email2 = EmailAddress.Create("b@example.com").Value;

    email1.Should().NotBe(email2);
}
```

### 9.3 Testing with ISystemClock

```csharp
public sealed class FakeSystemClock : ISystemClock
{
    public DateTimeOffset UtcNow { get; set; } = DateTimeOffset.UtcNow;
    public void Advance(TimeSpan duration) => UtcNow = UtcNow.Add(duration);
}

[Fact]
public void Entity_ShouldUseInjectedClock()
{
    var clock = new FakeSystemClock { UtcNow = new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero) };
    var entity = new TestEntity { CreatedAt = clock.UtcNow };

    entity.CreatedAt.Year.Should().Be(2026);
}
```

### 9.4 Testing Guard Clauses

```csharp
[Fact]
public void Guard_Null_ShouldThrowForNullValue()
{
    string? value = null;
    var act = () => Guard.Against.Null(value);
    act.Should().Throw<ArgumentNullException>();
}

[Fact]
public void Guard_Empty_ShouldThrowForEmptyString()
{
    var act = () => Guard.Against.Empty("");
    act.Should().Throw<ArgumentException>();
}

[Fact]
public void Guard_OutOfRange_ShouldThrowWhenBelowMin()
{
    var act = () => Guard.Against.OutOfRange(0, 1, 100);
    act.Should().Throw<ArgumentOutOfRangeException>();
}
```

---

## 10. Build & Packaging

### NuGet Package Configuration

```xml
<PropertyGroup>
  <PackageId>SmartSphere.GenAgent.Platform.Common</PackageId>
  <Version>1.0.0</Version>
  <Authors>SmartSphere</Authors>
  <Description>Base building blocks for the SmartSphere.GenAgent Multi-Agent Platform</Description>
  <PackageTags>smartsphere;genagent;platform;common</PackageTags>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <RepositoryType>git</RepositoryType>
</PropertyGroup>
```

### Versioning Strategy

| Change Type | Version Bump | Example |
|---|---|---|
| Bug fix, no API change | Patch | 1.0.0 → 1.0.1 |
| New API addition (backward compatible) | Minor | 1.0.1 → 1.1.0 |
| Breaking API change | Major | 1.1.0 → 2.0.0 |

### Build Commands

```bash
# Pack the NuGet package
dotnet pack src/packages/SmartSphere.GenAgent.Platform.Common -c Release -o ./artifacts

# Push to private feed
dotnet nuget push ./artifacts/SmartSphere.GenAgent.Platform.Common.*.nupkg --source "SmartSphereFeed"
```

### Dependency Discipline

- This package must **NEVER** take a dependency on any other `SmartSphere.GenAgent.Platform.*` package.
- This package must **NEVER** take a dependency on any external NuGet package.
- Any new utility must be a pure .NET BCL implementation.

---

## 11. Code Standards

### File Organization

```
SmartSphere.GenAgent.Platform.Common/
├── Constants/
│   ├── ClaimTypes.cs
│   ├── ErrorCodes.cs
│   ├── HeaderNames.cs
│   └── ServiceNames.cs
├── Domain/
│   ├── BaseEntity.cs
│   ├── AuditableEntity.cs
│   ├── SoftDeletableEntity.cs
│   ├── IDomainEvent.cs
│   ├── DomainEventBase.cs
│   └── ValueObject.cs
├── Errors/
│   ├── Error.cs
│   ├── Result.cs
│   └── ResultT.cs
├── Exceptions/
│   ├── ConflictException.cs
│   ├── ForbiddenException.cs
│   ├── NotFoundException.cs
│   └── ValidationException.cs
├── Extensions/
│   ├── DictionaryExtensions.cs
│   ├── EnumerableExtensions.cs
│   ├── GuidExtensions.cs
│   └── StringExtensions.cs
├── Guards/
│   └── Guard.cs
├── Interfaces/
│   ├── IRepository.cs
│   ├── ISpecification.cs
│   ├── ISystemClock.cs
│   └── IUnitOfWork.cs
├── Pagination/
│   ├── PagedRequest.cs
│   └── PagedResponse.cs
├── Specifications/
│   └── Specification.cs
├── Time/
│   └── SystemClock.cs
└── ServiceCollectionExtensions.cs
```

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Interfaces | `I` prefix | `IRepository<T>`, `ISystemClock` |
| Abstract classes | Descriptive noun | `BaseEntity`, `ValueObject`, `Specification<T>` |
| Static utility classes | `*Extensions` or `Guard` | `StringExtensions`, `Guard.Against` |
| Records | `PascalCase` | `Error`, `PagedRequest`, `PagedResponse<T>` |
| Constants | `PascalCase` static fields | `ErrorCodes.NotFound`, `HeaderNames.CorrelationId` |

### Coding Rules

- All public members require XML documentation comments.
- All types are in the `SmartSphere.GenAgent.Platform.Common` namespace (or logical sub-namespace).
- `nullable` is enabled — all reference type nullability must be annotated.
- Use `sealed` on classes that are not designed for inheritance.
- Use `record` for immutable data carriers (Error, PagedRequest, PagedResponse).
- Use C# 13 features: primary constructors, collection expressions `[]`, `required` properties.

---

## 12. Notes for AI Agents

### When Modifying This Package

1. **Zero dependencies rule** — This package must never depend on external NuGet packages or other platform packages. If a feature requires an external dependency, it belongs in a different platform package.
2. **Backward compatibility** — Changes to `Result<T>`, `BaseEntity`, `IRepository<T>`, or `IUnitOfWork` affect ALL services and ALL other packages. Always consider backward compatibility.
3. **No infrastructure concerns** — Do not add EF Core, HTTP, gRPC, or any I/O-related code. This package is pure domain primitives.
4. **Test everything** — Every public type and method must have unit tests. This is the most widely consumed package.

### When Using This Package from a Service

1. **Always return `Result<T>`** from service methods — never throw exceptions for business logic failures.
2. **Use Guard clauses** at method boundaries for precondition validation.
3. **Extend `AuditableEntity`** (or `SoftDeletableEntity`) for all domain entities.
4. **Use `ISpecification<T>`** for complex queries — do not scatter LINQ across the codebase.
5. **Reference `ErrorCodes`** constants — do not hard-code error code strings.
6. **Reference `HeaderNames`** and `ClaimTypes` — do not hard-code header/claim strings.

### Common Mistakes to Avoid

- Do NOT add `ILogger`, `IConfiguration`, or `IOptions<T>` to this package.
- Do NOT add `using Microsoft.EntityFrameworkCore` — that belongs in `Platform.Data`.
- Do NOT create concrete repository implementations — those belong in `Platform.Data`.
- Do NOT put HTTP or gRPC-specific code here — use `Platform.gRPC` or service-level code.
- Do NOT modify `Result<T>` without updating all consuming services' pattern-matching code.

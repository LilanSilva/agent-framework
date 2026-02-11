# SmartSphere.GenAgent.Platform.Data — INSTRUCTIONS.md

> **AI Agent Knowledge Base** — This file contains everything needed to develop, maintain, and extend the Platform.Data package. It is the single source of truth for Cursor, Copilot, and any AI-assisted development on this package.

---

## 1. Package Overview & Purpose

**SmartSphere.GenAgent.Platform.Data** provides database and caching abstractions for the SmartSphere.GenAgent Multi-Agent Platform. It implements the repository and unit of work patterns defined in `Platform.Common`, provides a base EF Core DbContext with automatic audit field population, and wraps Redis for distributed caching and locking.

### Core Responsibilities

| Capability | Description |
|---|---|
| Base DbContext | `PlatformDbContext` with auto-population of CreatedAt, UpdatedAt, CreatedBy, ConcurrencyToken |
| Repository Implementation | Generic `Repository<T>` implementing `IRepository<T>` from Platform.Common |
| Unit of Work | `UnitOfWork` wrapping EF Core's `SaveChangesAsync` with transaction support and domain event dispatching |
| Specification Pattern | `ISpecification<T>` for flexible, composable queries |
| Pagination | `IQueryable<T>` extension methods for pagination |
| Redis Cache | `ICacheService` — typed get/set/remove/increment with serialization |
| Distributed Lock | `IDistributedLock` — Redis-based distributed locking for concurrency control |
| Connection Strings | Resolution from Azure Key Vault via `ISecretProvider` |
| Health Checks | Database and Redis health check registration helpers |
| Soft Delete | Global query filter for `IsActive` on `SoftDeletableEntity` |

### Design Philosophy

- **Convention over configuration** — One call to `AddPlatformData<TContext>()` sets up EF Core, repositories, and audit field auto-population.
- **Infrastructure agnostic interfaces** — Services depend on `IRepository<T>`, `ICacheService`, not on EF Core or Redis directly.
- **Specification pattern** — Complex queries are encapsulated in specification objects, keeping repositories clean.

---

## 2. Architecture & Design Patterns

### Project Structure

```
SmartSphere.GenAgent.Platform.Data/
├── src/
│   └── Platform.Data/
│       ├── Abstractions/
│       │   ├── ICacheService.cs
│       │   ├── IDistributedLock.cs
│       │   └── ISpecification.cs
│       ├── Context/
│       │   └── PlatformDbContext.cs
│       ├── Repositories/
│       │   └── Repository.cs
│       ├── UnitOfWork/
│       │   └── UnitOfWork.cs
│       ├── Specifications/
│       │   ├── Specification.cs
│       │   └── SpecificationEvaluator.cs
│       ├── Caching/
│       │   ├── RedisCacheService.cs
│       │   └── RedisDistributedLock.cs
│       ├── Pagination/
│       │   └── QueryablePaginationExtensions.cs
│       ├── Configuration/
│       │   ├── DataOptions.cs
│       │   └── RedisOptions.cs
│       ├── HealthChecks/
│       │   └── HealthCheckExtensions.cs
│       ├── Extensions/
│       │   └── ServiceCollectionExtensions.cs
│       └── Platform.Data.csproj
├── tests/
│   └── Platform.Data.Tests/
│       ├── Repositories/
│       ├── Specifications/
│       ├── Caching/
│       └── Context/
└── Platform.Data.sln
```

### Key Patterns

- **Repository Pattern** — Generic `Repository<T>` provides CRUD operations for any `BaseEntity`. Services can extend with domain-specific repositories.
- **Unit of Work** — Wraps EF Core `SaveChangesAsync`; dispatches domain events after saving; manages transactions.
- **Specification Pattern** — `ISpecification<T>` encapsulates query criteria, includes, ordering, and pagination.
- **Global Query Filters** — Automatic soft-delete filtering via `SoftDeletableEntity.IsActive`.
- **Interceptor Pipeline** — `PlatformDbContext` applies audit fields via `SaveChangesInterceptor`.

---

## 3. Complete Technology Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Language | C# | 13 |
| ORM | Entity Framework Core | 10.0 |
| Database Provider | Microsoft.EntityFrameworkCore.SqlServer | 10.0 |
| Caching | StackExchange.Redis | 2.8.x |
| JSON | System.Text.Json | 10.0 |
| Health Checks | AspNetCore.HealthChecks.SqlServer | 8.0.x |
| Health Checks | AspNetCore.HealthChecks.Redis | 8.0.x |
| Testing | xUnit | 2.9.x |
| Testing | NSubstitute | 5.3.x |
| Testing | FluentAssertions | 7.0.x |
| Testing | Microsoft.EntityFrameworkCore.InMemory | 10.0 |
| Platform Packages | SmartSphere.GenAgent.Platform.Common | latest |

---

## 4. Public API Surface

### 4.1 PlatformDbContext

```csharp
/// <summary>
/// Base DbContext that auto-populates audit fields on SaveChanges.
/// All service DbContexts should inherit from this.
/// </summary>
public abstract class PlatformDbContext(
    DbContextOptions options,
    ICurrentUserAccessor currentUser,
    ISystemClock systemClock) : DbContext(options)
{
    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        ApplyAuditFields();
        ApplySoftDeleteFields();
        ApplyConcurrencyTokens();

        return await base.SaveChangesAsync(cancellationToken);
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Apply global query filter for soft-delete
        foreach (var entityType in modelBuilder.Model.GetEntityTypes())
        {
            if (typeof(SoftDeletableEntity).IsAssignableFrom(entityType.ClrType))
            {
                modelBuilder.Entity(entityType.ClrType)
                    .HasQueryFilter(
                        BuildSoftDeleteFilter(entityType.ClrType));
            }
        }
    }

    private void ApplyAuditFields()
    {
        var entries = ChangeTracker.Entries<AuditableEntity>();

        foreach (var entry in entries)
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = systemClock.UtcNow;
                    entry.Entity.CreatedBy = currentUser.UserId;
                    break;

                case EntityState.Modified:
                    entry.Entity.UpdatedAt = systemClock.UtcNow;
                    entry.Entity.UpdatedBy = currentUser.UserId;
                    break;
            }
        }
    }

    private void ApplySoftDeleteFields()
    {
        var deletedEntries = ChangeTracker.Entries<SoftDeletableEntity>()
            .Where(e => e.State == EntityState.Deleted);

        foreach (var entry in deletedEntries)
        {
            // Convert hard delete to soft delete
            entry.State = EntityState.Modified;
            entry.Entity.IsActive = false;
            entry.Entity.DeletedAt = systemClock.UtcNow;
            entry.Entity.DeletedBy = currentUser.UserId;
        }
    }

    private void ApplyConcurrencyTokens()
    {
        var entries = ChangeTracker.Entries<BaseEntity>()
            .Where(e => e.State is EntityState.Modified);

        foreach (var entry in entries)
        {
            entry.Entity.ConcurrencyToken = Guid.NewGuid().ToByteArray();
        }
    }

    private static LambdaExpression BuildSoftDeleteFilter(Type entityType)
    {
        var parameter = Expression.Parameter(entityType, "e");
        var property = Expression.Property(parameter, nameof(SoftDeletableEntity.IsActive));
        var condition = Expression.Equal(property, Expression.Constant(true));
        return Expression.Lambda(condition, parameter);
    }
}
```

### 4.2 Generic Repository Implementation

```csharp
public class Repository<T>(PlatformDbContext context) : IRepository<T>
    where T : BaseEntity
{
    protected readonly PlatformDbContext Context = context;
    protected readonly DbSet<T> DbSet = context.Set<T>();

    public virtual async Task<T?> GetByIdAsync(Guid id, CancellationToken ct = default) =>
        await DbSet.FindAsync([id], ct);

    public virtual async Task<IReadOnlyList<T>> GetAllAsync(CancellationToken ct = default) =>
        await DbSet.ToListAsync(ct);

    public virtual async Task<T> AddAsync(T entity, CancellationToken ct = default)
    {
        var entry = await DbSet.AddAsync(entity, ct);
        return entry.Entity;
    }

    public virtual void Update(T entity) =>
        DbSet.Update(entity);

    public virtual void Remove(T entity) =>
        DbSet.Remove(entity);

    public virtual async Task<bool> ExistsAsync(Guid id, CancellationToken ct = default) =>
        await DbSet.AnyAsync(e => e.Id == id, ct);

    public virtual async Task<int> CountAsync(CancellationToken ct = default) =>
        await DbSet.CountAsync(ct);

    /// <summary>
    /// Queries using a specification for flexible filtering, ordering, and includes.
    /// </summary>
    public virtual async Task<IReadOnlyList<T>> ListAsync(
        ISpecification<T> specification, CancellationToken ct = default)
    {
        var query = SpecificationEvaluator<T>.GetQuery(DbSet.AsQueryable(), specification);
        return await query.ToListAsync(ct);
    }

    /// <summary>
    /// Gets a single entity matching a specification.
    /// </summary>
    public virtual async Task<T?> FirstOrDefaultAsync(
        ISpecification<T> specification, CancellationToken ct = default)
    {
        var query = SpecificationEvaluator<T>.GetQuery(DbSet.AsQueryable(), specification);
        return await query.FirstOrDefaultAsync(ct);
    }

    /// <summary>
    /// Gets paged results using a specification.
    /// </summary>
    public virtual async Task<(IReadOnlyList<T> Items, int TotalCount)> GetPagedAsync(
        ISpecification<T> specification,
        PagedRequest pagedRequest,
        CancellationToken ct = default)
    {
        var query = SpecificationEvaluator<T>.GetQuery(DbSet.AsQueryable(), specification);
        var totalCount = await query.CountAsync(ct);
        var items = await query
            .Skip(pagedRequest.Skip)
            .Take(pagedRequest.PageSize)
            .ToListAsync(ct);

        return (items, totalCount);
    }
}
```

### 4.3 Unit of Work Implementation

```csharp
public sealed class UnitOfWork(
    PlatformDbContext context,
    IDomainEventDispatcher? domainEventDispatcher = null) : IUnitOfWork
{
    private IDbContextTransaction? _transaction;

    public async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        // Dispatch domain events before saving
        var domainEvents = ExtractDomainEvents();

        var result = await context.SaveChangesAsync(ct);

        // Dispatch domain events after successful save
        if (domainEventDispatcher is not null && domainEvents.Count > 0)
        {
            await domainEventDispatcher.DispatchAsync(domainEvents, ct);
        }

        return result;
    }

    public async Task BeginTransactionAsync(CancellationToken ct = default) =>
        _transaction = await context.Database.BeginTransactionAsync(ct);

    public async Task CommitTransactionAsync(CancellationToken ct = default)
    {
        if (_transaction is null)
            throw new InvalidOperationException("No active transaction.");

        await _transaction.CommitAsync(ct);
        await _transaction.DisposeAsync();
        _transaction = null;
    }

    public async Task RollbackTransactionAsync(CancellationToken ct = default)
    {
        if (_transaction is null) return;

        await _transaction.RollbackAsync(ct);
        await _transaction.DisposeAsync();
        _transaction = null;
    }

    private List<IDomainEvent> ExtractDomainEvents()
    {
        var aggregateRoots = context.ChangeTracker
            .Entries<AggregateRoot>()
            .Where(e => e.Entity.DomainEvents.Count > 0)
            .Select(e => e.Entity)
            .ToList();

        var domainEvents = aggregateRoots
            .SelectMany(ar => ar.DomainEvents)
            .ToList();

        aggregateRoots.ForEach(ar => ar.ClearDomainEvents());

        return domainEvents;
    }

    public void Dispose()
    {
        _transaction?.Dispose();
        context.Dispose();
    }
}
```

### 4.4 Specification Pattern

```csharp
/// <summary>
/// Specification interface for composable queries.
/// </summary>
public interface ISpecification<T> where T : BaseEntity
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    List<string> IncludeStrings { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    Expression<Func<T, object>>? OrderByDescending { get; }
    bool IsPagingEnabled { get; }
    int Skip { get; }
    int Take { get; }
}

/// <summary>
/// Base specification class with fluent builder API.
/// </summary>
public abstract class Specification<T> : ISpecification<T> where T : BaseEntity
{
    public Expression<Func<T, bool>>? Criteria { get; private set; }
    public List<Expression<Func<T, object>>> Includes { get; } = [];
    public List<string> IncludeStrings { get; } = [];
    public Expression<Func<T, object>>? OrderBy { get; private set; }
    public Expression<Func<T, object>>? OrderByDescending { get; private set; }
    public bool IsPagingEnabled { get; private set; }
    public int Skip { get; private set; }
    public int Take { get; private set; }

    protected void AddCriteria(Expression<Func<T, bool>> criteria) =>
        Criteria = criteria;

    protected void AddInclude(Expression<Func<T, object>> includeExpression) =>
        Includes.Add(includeExpression);

    protected void AddInclude(string includeString) =>
        IncludeStrings.Add(includeString);

    protected void AddOrderBy(Expression<Func<T, object>> orderByExpression) =>
        OrderBy = orderByExpression;

    protected void AddOrderByDescending(Expression<Func<T, object>> orderByDescExpression) =>
        OrderByDescending = orderByDescExpression;

    protected void ApplyPaging(int skip, int take)
    {
        IsPagingEnabled = true;
        Skip = skip;
        Take = take;
    }
}

/// <summary>
/// Evaluates a specification against an IQueryable.
/// </summary>
public static class SpecificationEvaluator<T> where T : BaseEntity
{
    public static IQueryable<T> GetQuery(IQueryable<T> inputQuery, ISpecification<T> specification)
    {
        var query = inputQuery;

        if (specification.Criteria is not null)
            query = query.Where(specification.Criteria);

        query = specification.Includes
            .Aggregate(query, (current, include) => current.Include(include));

        query = specification.IncludeStrings
            .Aggregate(query, (current, include) => current.Include(include));

        if (specification.OrderBy is not null)
            query = query.OrderBy(specification.OrderBy);
        else if (specification.OrderByDescending is not null)
            query = query.OrderByDescending(specification.OrderByDescending);

        if (specification.IsPagingEnabled)
            query = query.Skip(specification.Skip).Take(specification.Take);

        return query;
    }
}
```

### 4.5 ICacheService (Redis)

```csharp
/// <summary>
/// Typed caching abstraction backed by Redis.
/// </summary>
public interface ICacheService
{
    Task<T?> GetAsync<T>(string key, CancellationToken ct = default);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken ct = default);
    Task RemoveAsync(string key, CancellationToken ct = default);
    Task<bool> ExistsAsync(string key, CancellationToken ct = default);
    Task<long> IncrementAsync(string key, long value = 1, CancellationToken ct = default);
    Task<long> DecrementAsync(string key, long value = 1, CancellationToken ct = default);

    /// <summary>
    /// Gets a value from cache, or creates and caches it if not found.
    /// </summary>
    Task<T> GetOrSetAsync<T>(
        string key,
        Func<CancellationToken, Task<T>> factory,
        TimeSpan? expiration = null,
        CancellationToken ct = default);

    /// <summary>
    /// Removes all keys matching a pattern.
    /// </summary>
    Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default);
}
```

### 4.6 RedisCacheService Implementation

```csharp
public sealed class RedisCacheService(
    IConnectionMultiplexer redis,
    IOptions<RedisOptions> options,
    ILogger<RedisCacheService> logger) : ICacheService
{
    private readonly IDatabase _db = redis.GetDatabase();
    private readonly RedisOptions _options = options.Value;

    public async Task<T?> GetAsync<T>(string key, CancellationToken ct = default)
    {
        var prefixedKey = PrefixKey(key);
        var value = await _db.StringGetAsync(prefixedKey);

        if (value.IsNullOrEmpty)
        {
            logger.LogDebug("Cache MISS: {Key}", prefixedKey);
            return default;
        }

        logger.LogDebug("Cache HIT: {Key}", prefixedKey);
        return JsonSerializer.Deserialize<T>(value!, JsonSerializerOptions.Web);
    }

    public async Task SetAsync<T>(
        string key, T value, TimeSpan? expiration = null, CancellationToken ct = default)
    {
        var prefixedKey = PrefixKey(key);
        var json = JsonSerializer.Serialize(value, JsonSerializerOptions.Web);
        var ttl = expiration ?? _options.DefaultExpiration;

        await _db.StringSetAsync(prefixedKey, json, ttl);
        logger.LogDebug("Cache SET: {Key} (TTL: {TTL})", prefixedKey, ttl);
    }

    public async Task RemoveAsync(string key, CancellationToken ct = default)
    {
        var prefixedKey = PrefixKey(key);
        await _db.KeyDeleteAsync(prefixedKey);
        logger.LogDebug("Cache REMOVE: {Key}", prefixedKey);
    }

    public async Task<bool> ExistsAsync(string key, CancellationToken ct = default) =>
        await _db.KeyExistsAsync(PrefixKey(key));

    public async Task<long> IncrementAsync(string key, long value = 1, CancellationToken ct = default) =>
        await _db.StringIncrementAsync(PrefixKey(key), value);

    public async Task<long> DecrementAsync(string key, long value = 1, CancellationToken ct = default) =>
        await _db.StringDecrementAsync(PrefixKey(key), value);

    public async Task<T> GetOrSetAsync<T>(
        string key,
        Func<CancellationToken, Task<T>> factory,
        TimeSpan? expiration = null,
        CancellationToken ct = default)
    {
        var cached = await GetAsync<T>(key, ct);
        if (cached is not null) return cached;

        var value = await factory(ct);
        await SetAsync(key, value, expiration, ct);
        return value;
    }

    public async Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default)
    {
        var prefixedPattern = PrefixKey($"{prefix}*");
        var endpoints = redis.GetEndPoints();
        var server = redis.GetServer(endpoints.First());

        await foreach (var key in server.KeysAsync(pattern: prefixedPattern))
        {
            await _db.KeyDeleteAsync(key);
        }

        logger.LogInformation("Cache REMOVE by prefix: {Prefix}", prefixedPattern);
    }

    private string PrefixKey(string key) => $"{_options.KeyPrefix}:{key}";
}
```

### 4.7 IDistributedLock (Redis)

```csharp
/// <summary>
/// Redis-based distributed lock for concurrency control across service instances.
/// </summary>
public interface IDistributedLock
{
    /// <summary>
    /// Acquires a distributed lock. Returns a disposable handle.
    /// Throws if the lock cannot be acquired within the timeout.
    /// </summary>
    Task<IAsyncDisposable> AcquireAsync(
        string lockKey,
        TimeSpan expiration,
        TimeSpan? timeout = null,
        CancellationToken ct = default);

    /// <summary>
    /// Tries to acquire a distributed lock. Returns null if the lock is already held.
    /// </summary>
    Task<IAsyncDisposable?> TryAcquireAsync(
        string lockKey,
        TimeSpan expiration,
        CancellationToken ct = default);
}

public sealed class RedisDistributedLock(
    IConnectionMultiplexer redis,
    IOptions<RedisOptions> options,
    ILogger<RedisDistributedLock> logger) : IDistributedLock
{
    private readonly IDatabase _db = redis.GetDatabase();

    public async Task<IAsyncDisposable> AcquireAsync(
        string lockKey,
        TimeSpan expiration,
        TimeSpan? timeout = null,
        CancellationToken ct = default)
    {
        var prefixedKey = $"{options.Value.KeyPrefix}:lock:{lockKey}";
        var lockValue = Guid.NewGuid().ToString();
        var deadline = DateTime.UtcNow + (timeout ?? TimeSpan.FromSeconds(30));

        while (DateTime.UtcNow < deadline)
        {
            if (await _db.StringSetAsync(prefixedKey, lockValue, expiration, When.NotExists))
            {
                logger.LogDebug("Acquired lock: {LockKey}", prefixedKey);
                return new LockHandle(_db, prefixedKey, lockValue, logger);
            }

            await Task.Delay(100, ct);
        }

        throw new TimeoutException($"Failed to acquire lock '{lockKey}' within timeout.");
    }

    public async Task<IAsyncDisposable?> TryAcquireAsync(
        string lockKey,
        TimeSpan expiration,
        CancellationToken ct = default)
    {
        var prefixedKey = $"{options.Value.KeyPrefix}:lock:{lockKey}";
        var lockValue = Guid.NewGuid().ToString();

        if (await _db.StringSetAsync(prefixedKey, lockValue, expiration, When.NotExists))
        {
            logger.LogDebug("Acquired lock: {LockKey}", prefixedKey);
            return new LockHandle(_db, prefixedKey, lockValue, logger);
        }

        logger.LogDebug("Failed to acquire lock: {LockKey} (already held)", prefixedKey);
        return null;
    }

    private sealed class LockHandle(
        IDatabase db, string key, string value,
        ILogger logger) : IAsyncDisposable
    {
        public async ValueTask DisposeAsync()
        {
            // Only release if we still hold the lock (compare value)
            var script = """
                if redis.call('get', KEYS[1]) == ARGV[1] then
                    return redis.call('del', KEYS[1])
                end
                return 0
                """;

            await db.ScriptEvaluateAsync(script,
                keys: [key],
                values: [value]);

            logger.LogDebug("Released lock: {LockKey}", key);
        }
    }
}
```

### 4.8 Pagination Extensions

```csharp
public static class QueryablePaginationExtensions
{
    /// <summary>
    /// Applies pagination to an IQueryable and returns items with total count.
    /// </summary>
    public static async Task<(IReadOnlyList<T> Items, int TotalCount)> ToPagedListAsync<T>(
        this IQueryable<T> query,
        PagedRequest request,
        CancellationToken ct = default)
    {
        var totalCount = await query.CountAsync(ct);

        var items = await query
            .Skip(request.Skip)
            .Take(request.PageSize)
            .ToListAsync(ct);

        return (items, totalCount);
    }

    /// <summary>
    /// Applies pagination and returns a PagedResponse.
    /// </summary>
    public static async Task<PagedResponse<T>> ToPagedResponseAsync<T>(
        this IQueryable<T> query,
        PagedRequest request,
        CancellationToken ct = default)
    {
        var (items, totalCount) = await query.ToPagedListAsync(request, ct);
        return PagedResponse<T>.Create(items, totalCount, request);
    }
}
```

---

## 5. Configuration & Registration

### Service Registration

```csharp
// Program.cs — register EF Core + repositories + Redis
builder.Services.AddPlatformData<TenantDbContext>(builder.Configuration);
builder.Services.AddPlatformRedis(builder.Configuration);
```

### AddPlatformData Extension Method

```csharp
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddPlatformData<TContext>(
        this IServiceCollection services,
        IConfiguration configuration)
        where TContext : PlatformDbContext
    {
        // Bind options
        services.Configure<DataOptions>(configuration.GetSection("Data"));

        var dataOptions = configuration.GetSection("Data").Get<DataOptions>()
            ?? throw new InvalidOperationException("Data configuration is required.");

        // Register DbContext
        services.AddDbContext<TContext>((sp, options) =>
        {
            options.UseSqlServer(dataOptions.ConnectionString, sqlOptions =>
            {
                sqlOptions.EnableRetryOnFailure(
                    maxRetryCount: 3,
                    maxRetryDelay: TimeSpan.FromSeconds(10),
                    errorNumbersToAdd: null);
                sqlOptions.CommandTimeout(30);
                sqlOptions.MigrationsHistoryTable("__EFMigrationsHistory");
            });

            // Register audit interceptors
            var auditInterceptor = sp.GetService<AuditSaveChangesInterceptor>();
            if (auditInterceptor is not null)
                options.AddInterceptors(auditInterceptor);
        });

        // Register PlatformDbContext as the concrete context
        services.AddScoped<PlatformDbContext>(sp => sp.GetRequiredService<TContext>());

        // Register generic repository and unit of work
        services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
        services.AddScoped<IUnitOfWork, UnitOfWork>();

        // Register system clock
        services.AddSingleton<ISystemClock, SystemClock>();

        // Register database health check
        services.AddHealthChecks()
            .AddSqlServer(
                dataOptions.ConnectionString,
                name: "database",
                tags: ["ready"]);

        return services;
    }

    public static IServiceCollection AddPlatformRedis(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        var redisOptions = configuration.GetSection("Redis").Get<RedisOptions>()
            ?? throw new InvalidOperationException("Redis configuration is required.");

        services.Configure<RedisOptions>(configuration.GetSection("Redis"));

        // Register Redis connection (singleton — multiplexed, thread-safe)
        services.AddSingleton<IConnectionMultiplexer>(_ =>
            ConnectionMultiplexer.Connect(redisOptions.ConnectionString));

        // Register cache service and distributed lock
        services.AddScoped<ICacheService, RedisCacheService>();
        services.AddScoped<IDistributedLock, RedisDistributedLock>();

        // Register Redis health check
        services.AddHealthChecks()
            .AddRedis(
                redisOptions.ConnectionString,
                name: "redis",
                tags: ["ready"]);

        return services;
    }
}
```

### Configuration Options

```csharp
public sealed class DataOptions
{
    public required string ConnectionString { get; set; }
}

public sealed class RedisOptions
{
    public required string ConnectionString { get; set; }
    public string KeyPrefix { get; set; } = "genagent";
    public TimeSpan DefaultExpiration { get; set; } = TimeSpan.FromMinutes(30);
}
```

### appsettings.json Configuration

```json
{
  "Data": {
    "ConnectionString": "Server=localhost;Database=TenantService;Trusted_Connection=true;TrustServerCertificate=true;"
  },
  "Redis": {
    "ConnectionString": "localhost:6379",
    "KeyPrefix": "genagent:tenantservice",
    "DefaultExpiration": "00:30:00"
  }
}
```

---

## 6. Usage Examples

### Defining a Service DbContext

```csharp
public class TenantDbContext(
    DbContextOptions<TenantDbContext> options,
    ICurrentUserAccessor currentUser,
    ISystemClock systemClock)
    : PlatformDbContext(options, currentUser, systemClock)
{
    public DbSet<Tenant> Tenants => Set<Tenant>();
    public DbSet<TenantSettings> TenantSettings => Set<TenantSettings>();
    public DbSet<BillingContact> BillingContacts => Set<BillingContact>();
    public DbSet<AuditLogEntry> AuditLogs => Set<AuditLogEntry>();
    public DbSet<OutboxMessage> OutboxMessages => Set<OutboxMessage>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder); // Applies soft-delete filters
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(TenantDbContext).Assembly);
    }
}
```

### Using the Specification Pattern

```csharp
// Define a specification
public sealed class ActiveTenantsByNameSpec : Specification<Tenant>
{
    public ActiveTenantsByNameSpec(string? searchTerm = null)
    {
        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            AddCriteria(t => t.Name.Contains(searchTerm));
        }

        AddInclude(t => t.Settings);
        AddOrderBy(t => t.Name);
    }
}

// Use it in a query handler
public class ListTenantsQueryHandler(IRepository<Tenant> repository)
{
    public async Task<Result<PagedResponse<TenantDto>>> Handle(
        ListTenantsQuery query, CancellationToken ct)
    {
        var spec = new ActiveTenantsByNameSpec(query.SearchTerm);
        var (items, totalCount) = await repository.GetPagedAsync(spec, query.Request, ct);

        var dtos = items.Select(t => t.ToDto()).ToList();
        return PagedResponse<TenantDto>.Create(dtos, totalCount, query.Request);
    }
}
```

### Using the Cache Service

```csharp
public class TenantCacheService(
    ICacheService cacheService,
    ITenantRepository tenantRepository)
{
    private const string TenantCachePrefix = "tenant";

    public async Task<Tenant?> GetTenantAsync(Guid tenantId, CancellationToken ct)
    {
        return await cacheService.GetOrSetAsync(
            $"{TenantCachePrefix}:{tenantId}",
            async ct => await tenantRepository.GetByIdAsync(tenantId, ct),
            expiration: TimeSpan.FromMinutes(15),
            ct: ct);
    }

    public async Task InvalidateTenantCacheAsync(Guid tenantId, CancellationToken ct)
    {
        await cacheService.RemoveAsync($"{TenantCachePrefix}:{tenantId}", ct);
    }

    public async Task InvalidateAllTenantCacheAsync(CancellationToken ct)
    {
        await cacheService.RemoveByPrefixAsync(TenantCachePrefix, ct);
    }
}
```

### Using the Distributed Lock

```csharp
public class QuotaEnforcementService(
    IDistributedLock distributedLock,
    ITenantRepository tenantRepository,
    IUnitOfWork unitOfWork)
{
    public async Task RecordUsageAsync(string tenantId, decimal cost, CancellationToken ct)
    {
        // Acquire lock to prevent concurrent quota updates
        await using var lockHandle = await distributedLock.AcquireAsync(
            lockKey: $"quota:{tenantId}",
            expiration: TimeSpan.FromSeconds(10),
            timeout: TimeSpan.FromSeconds(5),
            ct: ct);

        var tenant = await tenantRepository.GetByIdAsync(Guid.Parse(tenantId), ct);
        tenant!.RecordUsage(cost);

        await unitOfWork.SaveChangesAsync(ct);
    }
}
```

### Using Transactions

```csharp
public class TransferTenantCommandHandler(
    IUnitOfWork unitOfWork,
    ITenantRepository tenantRepository)
{
    public async Task<Result> Handle(TransferTenantCommand command, CancellationToken ct)
    {
        await unitOfWork.BeginTransactionAsync(ct);

        try
        {
            var sourceTenant = await tenantRepository.GetByIdAsync(command.SourceTenantId, ct);
            var targetTenant = await tenantRepository.GetByIdAsync(command.TargetTenantId, ct);

            sourceTenant!.TransferAgentsTo(targetTenant!, command.AgentIds);

            await unitOfWork.SaveChangesAsync(ct);
            await unitOfWork.CommitTransactionAsync(ct);

            return Result.Success();
        }
        catch
        {
            await unitOfWork.RollbackTransactionAsync(ct);
            throw;
        }
    }
}
```

---

## 7. Integration with Other Platform Packages

| Package | Relationship |
|---|---|
| **Platform.Common** | Implements `IRepository<T>`, `IUnitOfWork` defined in Common; uses `BaseEntity`, `AuditableEntity`, `SoftDeletableEntity`, `PagedRequest`, `PagedResponse`, `ISystemClock`, `IDomainEvent`, `IDomainEventDispatcher` |
| **Platform.Security** | Uses `ICurrentUserAccessor` for audit field population (CreatedBy, UpdatedBy) |
| **Platform.AuditLog** | `AuditSaveChangesInterceptor` registered with the DbContext; `AuditLogEntry` and `AuditLogEntityConfiguration` applied to the DbContext |
| **Platform.Messaging** | `OutboxMessage` and `OutboxEntityConfiguration` applied to the DbContext for outbox pattern |
| **Platform.Observability** | Database and Redis health checks use health check response writer |
| **Platform.gRPC** | Not directly related (data access is behind repository abstraction) |

### Data Flow

```
Command Handler
    │
    ├──► IRepository<T>.AddAsync() / Update() / Remove()
    │       └──► DbSet<T> operations
    │
    └──► IUnitOfWork.SaveChangesAsync()
            │
            ├──► PlatformDbContext.SaveChangesAsync()
            │       ├──► ApplyAuditFields() — sets CreatedAt/UpdatedAt/CreatedBy
            │       ├──► ApplySoftDeleteFields() — converts Delete → soft delete
            │       ├──► ApplyConcurrencyTokens()
            │       └──► AuditSaveChangesInterceptor — writes AuditLogEntry
            │
            └──► IDomainEventDispatcher.DispatchAsync() — dispatches domain events
```

---

## 8. Error Handling

### Concurrency Conflicts

```csharp
// EF Core throws DbUpdateConcurrencyException when ConcurrencyToken doesn't match
try
{
    await unitOfWork.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    return Result.Failure(Error.Conflict(ErrorCodes.Conflict,
        "The entity was modified by another user. Please refresh and try again."));
}
```

### Connection Resilience

EF Core SQL Server provider is configured with automatic retry:
```csharp
sqlOptions.EnableRetryOnFailure(maxRetryCount: 3, maxRetryDelay: TimeSpan.FromSeconds(10));
```

### Redis Connection Failures

```csharp
// RedisCacheService gracefully handles Redis unavailability
try
{
    return await _db.StringGetAsync(key);
}
catch (RedisConnectionException ex)
{
    logger.LogWarning(ex, "Redis unavailable, cache miss for {Key}", key);
    return default; // Fallback to database
}
```

### Distributed Lock Timeout

```csharp
// AcquireAsync throws TimeoutException if lock not acquired within timeout
// TryAcquireAsync returns null instead of throwing
```

---

## 9. Testing Strategy

### Unit Testing with In-Memory Database

```csharp
public class RepositoryTests : IAsyncLifetime
{
    private TestDbContext _context = null!;
    private Repository<TestEntity> _repository = null!;

    public Task InitializeAsync()
    {
        var options = new DbContextOptionsBuilder<TestDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString())
            .Options;

        _context = new TestDbContext(options,
            new FakeCurrentUserAccessor(),
            new FakeSystemClock());
        _repository = new Repository<TestEntity>(_context);
        return Task.CompletedTask;
    }

    [Fact]
    public async Task AddAsync_ShouldPersistEntity()
    {
        var entity = new TestEntity { Name = "Test" };
        await _repository.AddAsync(entity);
        await _context.SaveChangesAsync();

        var result = await _repository.GetByIdAsync(entity.Id);
        result.Should().NotBeNull();
        result!.Name.Should().Be("Test");
    }

    [Fact]
    public async Task SoftDelete_ShouldSetIsActiveFalse()
    {
        var entity = new TestSoftDeletableEntity { Name = "Test" };
        _context.Add(entity);
        await _context.SaveChangesAsync();

        _context.Remove(entity);
        await _context.SaveChangesAsync();

        // Query without filter
        var result = await _context.Set<TestSoftDeletableEntity>()
            .IgnoreQueryFilters()
            .FirstOrDefaultAsync(e => e.Id == entity.Id);

        result.Should().NotBeNull();
        result!.IsActive.Should().BeFalse();
        result.DeletedAt.Should().NotBeNull();
    }

    public Task DisposeAsync()
    {
        _context.Dispose();
        return Task.CompletedTask;
    }
}
```

### Unit Testing Cache Service

```csharp
public class RedisCacheServiceTests
{
    [Fact]
    public async Task GetOrSetAsync_ShouldReturnCachedValue()
    {
        var cache = CreateRedisCacheService(); // Uses test Redis or mock

        var value1 = await cache.GetOrSetAsync("key",
            _ => Task.FromResult("computed-value"),
            TimeSpan.FromMinutes(5));

        var value2 = await cache.GetOrSetAsync("key",
            _ => Task.FromResult("should-not-compute"),
            TimeSpan.FromMinutes(5));

        value1.Should().Be("computed-value");
        value2.Should().Be("computed-value"); // Served from cache
    }
}
```

### Test Doubles

```csharp
// In-memory cache service for unit tests
public class InMemoryCacheService : ICacheService
{
    private readonly ConcurrentDictionary<string, (object Value, DateTime? Expiry)> _cache = new();

    public Task<T?> GetAsync<T>(string key, CancellationToken ct = default)
    {
        if (_cache.TryGetValue(key, out var entry))
        {
            if (entry.Expiry.HasValue && entry.Expiry < DateTime.UtcNow)
            {
                _cache.TryRemove(key, out _);
                return Task.FromResult<T?>(default);
            }
            return Task.FromResult((T?)entry.Value);
        }
        return Task.FromResult<T?>(default);
    }

    public Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken ct = default)
    {
        var expiry = expiration.HasValue ? DateTime.UtcNow + expiration : null;
        _cache[key] = (value!, expiry);
        return Task.CompletedTask;
    }

    public Task RemoveAsync(string key, CancellationToken ct = default)
    {
        _cache.TryRemove(key, out _);
        return Task.CompletedTask;
    }

    public Task<bool> ExistsAsync(string key, CancellationToken ct = default) =>
        Task.FromResult(_cache.ContainsKey(key));

    public Task<long> IncrementAsync(string key, long value = 1, CancellationToken ct = default) =>
        Task.FromResult(value);

    public Task<long> DecrementAsync(string key, long value = 1, CancellationToken ct = default) =>
        Task.FromResult(-value);

    public async Task<T> GetOrSetAsync<T>(string key, Func<CancellationToken, Task<T>> factory,
        TimeSpan? expiration = null, CancellationToken ct = default)
    {
        var cached = await GetAsync<T>(key, ct);
        if (cached is not null) return cached;

        var value = await factory(ct);
        await SetAsync(key, value, expiration, ct);
        return value;
    }

    public Task RemoveByPrefixAsync(string prefix, CancellationToken ct = default)
    {
        var keysToRemove = _cache.Keys.Where(k => k.StartsWith(prefix)).ToList();
        foreach (var key in keysToRemove) _cache.TryRemove(key, out _);
        return Task.CompletedTask;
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

    <PackageId>SmartSphere.GenAgent.Platform.Data</PackageId>
    <Version>1.0.0</Version>
    <Authors>SmartSphere</Authors>
    <Description>Database and caching abstractions for SmartSphere.GenAgent — EF Core, Redis, specifications</Description>
    <PackageTags>smartsphere;genagent;data;efcore;redis;repository;cache</PackageTags>

    <Deterministic>true</Deterministic>
    <IncludeSymbols>true</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="10.0.*" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.*" />
    <PackageReference Include="StackExchange.Redis" Version="2.8.*" />
    <PackageReference Include="AspNetCore.HealthChecks.SqlServer" Version="8.0.*" />
    <PackageReference Include="AspNetCore.HealthChecks.Redis" Version="8.0.*" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SmartSphere.GenAgent.Platform.Common\Platform.Common.csproj" />
  </ItemGroup>
</Project>
```

### Versioning Strategy

- **SemVer 2.0** — `MAJOR.MINOR.PATCH`
- **MAJOR** — Breaking changes to `PlatformDbContext`, `ICacheService`, `IDistributedLock`
- **MINOR** — New specification features, new cache operations, new query extensions
- **PATCH** — Bug fixes, performance improvements

### Build Commands

```bash
dotnet build src/Platform.Data/Platform.Data.csproj -c Release
dotnet test tests/Platform.Data.Tests/Platform.Data.Tests.csproj
dotnet pack src/Platform.Data/Platform.Data.csproj -c Release -o ./nupkg
```

---

## 11. Code Standards

### General Rules

- **Nullable reference types enabled** — `<Nullable>enable</Nullable>`.
- **File-scoped namespaces** — `namespace SmartSphere.GenAgent.Platform.Data;`
- **Virtual methods on Repository** — Repository methods are `virtual` to allow service-specific overrides.
- **IAsyncDisposable** — Distributed lock handles implement `IAsyncDisposable`.
- **Thread safety** — `IConnectionMultiplexer` is singleton and thread-safe. `ICacheService` is scoped.

### Cache Key Conventions

| Pattern | Example |
|---|---|
| Entity by ID | `{prefix}:{entity}:{id}` → `genagent:tenant:abc-123` |
| Entity list | `{prefix}:{entity}:list:{filter}` → `genagent:tenant:list:active` |
| Lock key | `{prefix}:lock:{resource}` → `genagent:lock:quota:tenant-1` |
| Rate limit | `{prefix}:ratelimit:{key}` → `genagent:ratelimit:tenant-1:minute` |

---

## 12. Notes for AI Agents

### Key Decision Points

1. **Repository vs Direct DbContext** — Always use `IRepository<T>` for standard CRUD. Only use `DbContext` directly for complex queries that can't be expressed via specifications. Never expose `DbContext` from the domain or application layer.
2. **Specification vs LINQ** — Use specifications for reusable, composable queries. Use inline LINQ only in the repository implementation layer for one-off queries.
3. **Cache-aside vs Write-through** — This package uses cache-aside (`GetOrSetAsync`). The application reads from cache first, falls back to database, and populates cache. Write operations invalidate cache — they do not update it.
4. **Distributed lock scope** — Only use distributed locks for operations that must be serialized across service instances (e.g., quota updates, counter increments). Most operations don't need it.

### Common Patterns to Follow

- Every service DbContext inherits from `PlatformDbContext`.
- Every service calls `base.OnModelCreating(modelBuilder)` to get soft-delete filters.
- Cache invalidation should happen in domain event handlers, not in command handlers.
- Connection strings should come from Key Vault in production (`ISecretProvider`).

### What NOT to Put Here

- No business logic — this is pure infrastructure.
- No API/controller code — data access is behind the repository abstraction.
- No messaging — that's in `Platform.Messaging` (though outbox entities live in the service's DbContext).
- No authentication — that's in `Platform.Security`.

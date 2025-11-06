# Persistence

The Conduit Framework provides flexible persistence capabilities with support for multiple database technologies, caching strategies, and data access patterns. The persistence layer is designed to be database-agnostic while supporting specific database features when needed.

## Core Persistence Architecture

### Persistence Layer Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
├─────────────────────────────────────────────────────────────┤
│                  Repository Pattern                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │   Entity    │ │  Aggregate  │ │   Domain    │           │
│  │ Repository  │ │ Repository  │ │  Repository │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                    Data Access Layer                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │     ORM     │ │    Cache    │ │   Search    │           │
│  │  Adapter    │ │   Manager   │ │   Engine    │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                 Database Providers                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ PostgreSQL  │ │   MongoDB   │ │    Redis    │           │
│  │  Provider   │ │  Provider   │ │  Provider   │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

## Repository Pattern

### Base Repository Interface

```csharp
public interface IRepository<TEntity, TKey> where TEntity : class
{
    // Read operations
    Task<TEntity?> GetByIdAsync(TKey id, CancellationToken cancellationToken = default);
    Task<IEnumerable<TEntity>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<IEnumerable<TEntity>> FindAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default);
    Task<PagedResult<TEntity>> FindPagedAsync(Expression<Func<TEntity, bool>>? predicate, int pageNumber, int pageSize, CancellationToken cancellationToken = default);

    // Write operations
    Task<TEntity> CreateAsync(TEntity entity, CancellationToken cancellationToken = default);
    Task<TEntity> UpdateAsync(TEntity entity, CancellationToken cancellationToken = default);
    Task DeleteAsync(TKey id, CancellationToken cancellationToken = default);
    Task DeleteAsync(TEntity entity, CancellationToken cancellationToken = default);

    // Bulk operations
    Task CreateManyAsync(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default);
    Task UpdateManyAsync(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default);
    Task DeleteManyAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default);

    // Query operations
    Task<int> CountAsync(Expression<Func<TEntity, bool>>? predicate = null, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default);

    // Advanced queries
    IQueryable<TEntity> Query();
    Task<TResult> ExecuteQueryAsync<TResult>(Func<IQueryable<TEntity>, Task<TResult>> query, CancellationToken cancellationToken = default);
}

// Domain-specific repository interface
public interface IUserRepository : IRepository<User, Guid>
{
    Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default);
    Task<User?> GetByUsernameAsync(string username, CancellationToken cancellationToken = default);
    Task<IEnumerable<User>> GetByRoleAsync(string role, CancellationToken cancellationToken = default);
    Task<bool> IsEmailUniqueAsync(string email, Guid? excludeUserId = null, CancellationToken cancellationToken = default);
    Task<bool> IsUsernameUniqueAsync(string username, Guid? excludeUserId = null, CancellationToken cancellationToken = default);
}
```

### Entity Framework Core Implementation

```csharp
public class EfCoreRepository<TEntity, TKey> : IRepository<TEntity, TKey>
    where TEntity : class, IEntity<TKey>
    where TKey : notnull
{
    protected readonly DbContext _context;
    protected readonly DbSet<TEntity> _dbSet;
    protected readonly ILogger<EfCoreRepository<TEntity, TKey>> _logger;

    public EfCoreRepository(DbContext context, ILogger<EfCoreRepository<TEntity, TKey>> logger)
    {
        _context = context;
        _dbSet = context.Set<TEntity>();
        _logger = logger;
    }

    public virtual async Task<TEntity?> GetByIdAsync(TKey id, CancellationToken cancellationToken = default)
    {
        try
        {
            return await _dbSet.FindAsync(new object[] { id }, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting entity {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            throw;
        }
    }

    public virtual async Task<IEnumerable<TEntity>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            return await _dbSet.ToListAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting all entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<IEnumerable<TEntity>> FindAsync(
        Expression<Func<TEntity, bool>> predicate,
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await _dbSet.Where(predicate).ToListAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error finding entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<PagedResult<TEntity>> FindPagedAsync(
        Expression<Func<TEntity, bool>>? predicate,
        int pageNumber,
        int pageSize,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var query = _dbSet.AsQueryable();

            if (predicate != null)
            {
                query = query.Where(predicate);
            }

            var totalCount = await query.CountAsync(cancellationToken);

            var items = await query
                .Skip((pageNumber - 1) * pageSize)
                .Take(pageSize)
                .ToListAsync(cancellationToken);

            return new PagedResult<TEntity>
            {
                Items = items,
                TotalCount = totalCount,
                PageNumber = pageNumber,
                PageSize = pageSize
            };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error finding paged entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<TEntity> CreateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Set audit fields if entity supports it
            if (entity is IAuditable auditable)
            {
                auditable.CreatedAt = DateTime.UtcNow;
                auditable.UpdatedAt = DateTime.UtcNow;
            }

            _dbSet.Add(entity);
            await _context.SaveChangesAsync(cancellationToken);

            _logger.LogDebug("Created entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            return entity;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating entity {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<TEntity> UpdateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Set audit fields if entity supports it
            if (entity is IAuditable auditable)
            {
                auditable.UpdatedAt = DateTime.UtcNow;
            }

            _context.Entry(entity).State = EntityState.Modified;
            await _context.SaveChangesAsync(cancellationToken);

            _logger.LogDebug("Updated entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            return entity;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error updating entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            throw;
        }
    }

    public virtual async Task DeleteAsync(TKey id, CancellationToken cancellationToken = default)
    {
        try
        {
            var entity = await GetByIdAsync(id, cancellationToken);
            if (entity != null)
            {
                await DeleteAsync(entity, cancellationToken);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting entity {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            throw;
        }
    }

    public virtual async Task DeleteAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Soft delete if entity supports it
            if (entity is ISoftDeletable softDeletable)
            {
                softDeletable.IsDeleted = true;
                softDeletable.DeletedAt = DateTime.UtcNow;
                await UpdateAsync(entity, cancellationToken);
            }
            else
            {
                _dbSet.Remove(entity);
                await _context.SaveChangesAsync(cancellationToken);
            }

            _logger.LogDebug("Deleted entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            throw;
        }
    }

    public virtual async Task<int> CountAsync(
        Expression<Func<TEntity, bool>>? predicate = null,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var query = _dbSet.AsQueryable();

            if (predicate != null)
            {
                query = query.Where(predicate);
            }

            return await query.CountAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error counting entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<bool> ExistsAsync(
        Expression<Func<TEntity, bool>> predicate,
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await _dbSet.AnyAsync(predicate, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error checking existence of entity {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual IQueryable<TEntity> Query()
    {
        return _dbSet.AsQueryable();
    }

    public virtual async Task<TResult> ExecuteQueryAsync<TResult>(
        Func<IQueryable<TEntity>, Task<TResult>> query,
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await query(_dbSet.AsQueryable());
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error executing query on entity {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    // Bulk operations
    public virtual async Task CreateManyAsync(
        IEnumerable<TEntity> entities,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var entityList = entities.ToList();

            foreach (var entity in entityList)
            {
                if (entity is IAuditable auditable)
                {
                    auditable.CreatedAt = DateTime.UtcNow;
                    auditable.UpdatedAt = DateTime.UtcNow;
                }
            }

            _dbSet.AddRange(entityList);
            await _context.SaveChangesAsync(cancellationToken);

            _logger.LogDebug("Created {Count} entities of type {EntityType}", entityList.Count, typeof(TEntity).Name);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating multiple entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task UpdateManyAsync(
        IEnumerable<TEntity> entities,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var entityList = entities.ToList();

            foreach (var entity in entityList)
            {
                if (entity is IAuditable auditable)
                {
                    auditable.UpdatedAt = DateTime.UtcNow;
                }

                _context.Entry(entity).State = EntityState.Modified;
            }

            await _context.SaveChangesAsync(cancellationToken);

            _logger.LogDebug("Updated {Count} entities of type {EntityType}", entityList.Count, typeof(TEntity).Name);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error updating multiple entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task DeleteManyAsync(
        Expression<Func<TEntity, bool>> predicate,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var entities = await _dbSet.Where(predicate).ToListAsync(cancellationToken);

            foreach (var entity in entities)
            {
                await DeleteAsync(entity, cancellationToken);
            }

            _logger.LogDebug("Deleted {Count} entities of type {EntityType}", entities.Count, typeof(TEntity).Name);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting multiple entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }
}

// Domain-specific repository implementation
public class UserRepository : EfCoreRepository<User, Guid>, IUserRepository
{
    public UserRepository(ApplicationDbContext context, ILogger<UserRepository> logger)
        : base(context, logger)
    {
    }

    public async Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default)
    {
        return await _dbSet
            .FirstOrDefaultAsync(u => u.Email.ToLower() == email.ToLower(), cancellationToken);
    }

    public async Task<User?> GetByUsernameAsync(string username, CancellationToken cancellationToken = default)
    {
        return await _dbSet
            .FirstOrDefaultAsync(u => u.Username.ToLower() == username.ToLower(), cancellationToken);
    }

    public async Task<IEnumerable<User>> GetByRoleAsync(string role, CancellationToken cancellationToken = default)
    {
        return await _dbSet
            .Where(u => u.Roles.Any(r => r.Name == role))
            .ToListAsync(cancellationToken);
    }

    public async Task<bool> IsEmailUniqueAsync(string email, Guid? excludeUserId = null, CancellationToken cancellationToken = default)
    {
        var query = _dbSet.Where(u => u.Email.ToLower() == email.ToLower());

        if (excludeUserId.HasValue)
        {
            query = query.Where(u => u.Id != excludeUserId.Value);
        }

        return !await query.AnyAsync(cancellationToken);
    }

    public async Task<bool> IsUsernameUniqueAsync(string username, Guid? excludeUserId = null, CancellationToken cancellationToken = default)
    {
        var query = _dbSet.Where(u => u.Username.ToLower() == username.ToLower());

        if (excludeUserId.HasValue)
        {
            query = query.Where(u => u.Id != excludeUserId.Value);
        }

        return !await query.AnyAsync(cancellationToken);
    }
}
```

### MongoDB Implementation

```csharp
public class MongoRepository<TEntity, TKey> : IRepository<TEntity, TKey>
    where TEntity : class, IEntity<TKey>
    where TKey : notnull
{
    protected readonly IMongoCollection<TEntity> _collection;
    protected readonly ILogger<MongoRepository<TEntity, TKey>> _logger;

    public MongoRepository(IMongoDatabase database, ILogger<MongoRepository<TEntity, TKey>> logger)
    {
        _collection = database.GetCollection<TEntity>(GetCollectionName());
        _logger = logger;
    }

    protected virtual string GetCollectionName()
    {
        // Use collection name attribute or default to entity name
        var collectionAttribute = typeof(TEntity).GetCustomAttribute<CollectionNameAttribute>();
        return collectionAttribute?.Name ?? typeof(TEntity).Name.ToLowerInvariant();
    }

    public virtual async Task<TEntity?> GetByIdAsync(TKey id, CancellationToken cancellationToken = default)
    {
        try
        {
            var filter = Builders<TEntity>.Filter.Eq(e => e.Id, id);
            return await _collection.Find(filter).FirstOrDefaultAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting entity {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            throw;
        }
    }

    public virtual async Task<IEnumerable<TEntity>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            return await _collection.Find(_ => true).ToListAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting all entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<IEnumerable<TEntity>> FindAsync(
        Expression<Func<TEntity, bool>> predicate,
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await _collection.Find(predicate).ToListAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error finding entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<PagedResult<TEntity>> FindPagedAsync(
        Expression<Func<TEntity, bool>>? predicate,
        int pageNumber,
        int pageSize,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var filter = predicate != null
                ? Builders<TEntity>.Filter.Where(predicate)
                : Builders<TEntity>.Filter.Empty;

            var totalCount = await _collection.CountDocumentsAsync(filter, cancellationToken: cancellationToken);

            var items = await _collection
                .Find(filter)
                .Skip((pageNumber - 1) * pageSize)
                .Limit(pageSize)
                .ToListAsync(cancellationToken);

            return new PagedResult<TEntity>
            {
                Items = items,
                TotalCount = (int)totalCount,
                PageNumber = pageNumber,
                PageSize = pageSize
            };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error finding paged entities of type {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<TEntity> CreateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Set audit fields if entity supports it
            if (entity is IAuditable auditable)
            {
                auditable.CreatedAt = DateTime.UtcNow;
                auditable.UpdatedAt = DateTime.UtcNow;
            }

            await _collection.InsertOneAsync(entity, cancellationToken: cancellationToken);

            _logger.LogDebug("Created entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            return entity;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating entity {EntityType}", typeof(TEntity).Name);
            throw;
        }
    }

    public virtual async Task<TEntity> UpdateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Set audit fields if entity supports it
            if (entity is IAuditable auditable)
            {
                auditable.UpdatedAt = DateTime.UtcNow;
            }

            var filter = Builders<TEntity>.Filter.Eq(e => e.Id, entity.Id);
            await _collection.ReplaceOneAsync(filter, entity, cancellationToken: cancellationToken);

            _logger.LogDebug("Updated entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            return entity;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error updating entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            throw;
        }
    }

    public virtual async Task DeleteAsync(TKey id, CancellationToken cancellationToken = default)
    {
        try
        {
            var entity = await GetByIdAsync(id, cancellationToken);
            if (entity != null)
            {
                await DeleteAsync(entity, cancellationToken);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting entity {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            throw;
        }
    }

    public virtual async Task DeleteAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        try
        {
            // Soft delete if entity supports it
            if (entity is ISoftDeletable softDeletable)
            {
                softDeletable.IsDeleted = true;
                softDeletable.DeletedAt = DateTime.UtcNow;
                await UpdateAsync(entity, cancellationToken);
            }
            else
            {
                var filter = Builders<TEntity>.Filter.Eq(e => e.Id, entity.Id);
                await _collection.DeleteOneAsync(filter, cancellationToken);
            }

            _logger.LogDebug("Deleted entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting entity {EntityType} with ID {Id}", typeof(TEntity).Name, entity.Id);
            throw;
        }
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class CollectionNameAttribute : Attribute
{
    public string Name { get; }

    public CollectionNameAttribute(string name)
    {
        Name = name;
    }
}
```

## Entity Definitions

### Base Entity Interfaces

```csharp
public interface IEntity<TKey>
{
    TKey Id { get; set; }
}

public interface IAuditable
{
    DateTime CreatedAt { get; set; }
    DateTime UpdatedAt { get; set; }
    string? CreatedBy { get; set; }
    string? UpdatedBy { get; set; }
}

public interface ISoftDeletable
{
    bool IsDeleted { get; set; }
    DateTime? DeletedAt { get; set; }
    string? DeletedBy { get; set; }
}

public interface ITenantAware
{
    string TenantId { get; set; }
}

public interface IVersioned
{
    byte[] RowVersion { get; set; }
}
```

### Example Entity

```csharp
public class User : IEntity<Guid>, IAuditable, ISoftDeletable, ITenantAware
{
    public Guid Id { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public bool IsActive { get; set; } = true;
    public DateTime? LastLoginAt { get; set; }

    // Auditable
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    public string? CreatedBy { get; set; }
    public string? UpdatedBy { get; set; }

    // Soft Deletable
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
    public string? DeletedBy { get; set; }

    // Tenant Aware
    public string TenantId { get; set; } = string.Empty;

    // Navigation properties
    public virtual ICollection<UserRole> Roles { get; set; } = new List<UserRole>();
    public virtual UserProfile? Profile { get; set; }

    // Computed properties
    public string FullName => $"{FirstName} {LastName}".Trim();
    public bool IsEmailVerified => EmailVerifiedAt.HasValue;
    public DateTime? EmailVerifiedAt { get; set; }
}

public class UserProfile : IEntity<Guid>
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public string? Bio { get; set; }
    public string? Website { get; set; }
    public string? Location { get; set; }
    public DateTime? BirthDate { get; set; }
    public string? AvatarUrl { get; set; }

    // Navigation properties
    public virtual User User { get; set; } = null!;
}

public class UserRole : IEntity<Guid>
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public string RoleName { get; set; } = string.Empty;
    public DateTime AssignedAt { get; set; }
    public string? AssignedBy { get; set; }

    // Navigation properties
    public virtual User User { get; set; } = null!;
}
```

## Caching Strategy

### Cache-Aside Pattern

```csharp
public interface ICachedRepository<TEntity, TKey> : IRepository<TEntity, TKey>
    where TEntity : class
{
    Task InvalidateCacheAsync(TKey id);
    Task InvalidateCacheAsync(Expression<Func<TEntity, bool>> predicate);
    Task RefreshCacheAsync(TKey id);
}

public class CachedRepository<TEntity, TKey> : ICachedRepository<TEntity, TKey>
    where TEntity : class, IEntity<TKey>
    where TKey : notnull
{
    private readonly IRepository<TEntity, TKey> _repository;
    private readonly IMemoryCache _cache;
    private readonly CacheSettings _settings;
    private readonly ILogger<CachedRepository<TEntity, TKey>> _logger;

    public CachedRepository(
        IRepository<TEntity, TKey> repository,
        IMemoryCache cache,
        CacheSettings settings,
        ILogger<CachedRepository<TEntity, TKey>> logger)
    {
        _repository = repository;
        _cache = cache;
        _settings = settings;
        _logger = logger;
    }

    public async Task<TEntity?> GetByIdAsync(TKey id, CancellationToken cancellationToken = default)
    {
        var cacheKey = GetCacheKey("id", id.ToString()!);

        if (_cache.TryGetValue(cacheKey, out TEntity? cachedEntity))
        {
            _logger.LogDebug("Cache hit for {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            return cachedEntity;
        }

        _logger.LogDebug("Cache miss for {EntityType} with ID {Id}", typeof(TEntity).Name, id);

        var entity = await _repository.GetByIdAsync(id, cancellationToken);

        if (entity != null)
        {
            var cacheOptions = new MemoryCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = _settings.AbsoluteExpiration,
                SlidingExpiration = _settings.SlidingExpiration,
                Priority = CacheItemPriority.Normal
            };

            _cache.Set(cacheKey, entity, cacheOptions);
        }

        return entity;
    }

    public async Task<TEntity> CreateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        var result = await _repository.CreateAsync(entity, cancellationToken);

        // Cache the newly created entity
        var cacheKey = GetCacheKey("id", result.Id.ToString()!);
        var cacheOptions = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = _settings.AbsoluteExpiration,
            SlidingExpiration = _settings.SlidingExpiration,
            Priority = CacheItemPriority.Normal
        };

        _cache.Set(cacheKey, result, cacheOptions);

        // Invalidate related caches
        await InvalidateRelatedCachesAsync(result);

        return result;
    }

    public async Task<TEntity> UpdateAsync(TEntity entity, CancellationToken cancellationToken = default)
    {
        var result = await _repository.UpdateAsync(entity, cancellationToken);

        // Update cache
        var cacheKey = GetCacheKey("id", result.Id.ToString()!);
        var cacheOptions = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = _settings.AbsoluteExpiration,
            SlidingExpiration = _settings.SlidingExpiration,
            Priority = CacheItemPriority.Normal
        };

        _cache.Set(cacheKey, result, cacheOptions);

        // Invalidate related caches
        await InvalidateRelatedCachesAsync(result);

        return result;
    }

    public async Task DeleteAsync(TKey id, CancellationToken cancellationToken = default)
    {
        await _repository.DeleteAsync(id, cancellationToken);

        // Remove from cache
        await InvalidateCacheAsync(id);
    }

    public async Task InvalidateCacheAsync(TKey id)
    {
        var cacheKey = GetCacheKey("id", id.ToString()!);
        _cache.Remove(cacheKey);

        _logger.LogDebug("Invalidated cache for {EntityType} with ID {Id}", typeof(TEntity).Name, id);
    }

    public async Task InvalidateCacheAsync(Expression<Func<TEntity, bool>> predicate)
    {
        // For complex predicates, we might need to clear all related cache entries
        // This is a simplified implementation
        var predicateString = predicate.ToString();
        var cacheKey = GetCacheKey("query", predicateString);
        _cache.Remove(cacheKey);

        _logger.LogDebug("Invalidated cache for {EntityType} with predicate {Predicate}", typeof(TEntity).Name, predicateString);
    }

    public async Task RefreshCacheAsync(TKey id)
    {
        await InvalidateCacheAsync(id);
        await GetByIdAsync(id);
    }

    private string GetCacheKey(string operation, string identifier)
    {
        return $"{typeof(TEntity).Name}:{operation}:{identifier}";
    }

    private async Task InvalidateRelatedCachesAsync(TEntity entity)
    {
        // Invalidate caches that might be affected by this entity change
        // This would be customized based on entity relationships

        // Example: If updating a user, invalidate user lists, role caches, etc.
        if (entity is User user)
        {
            _cache.Remove($"User:email:{user.Email}");
            _cache.Remove($"User:username:{user.Username}");
            _cache.Remove("User:list:all");
        }
    }

    // Delegate other methods to the underlying repository
    public Task<IEnumerable<TEntity>> GetAllAsync(CancellationToken cancellationToken = default)
        => _repository.GetAllAsync(cancellationToken);

    public Task<IEnumerable<TEntity>> FindAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default)
        => _repository.FindAsync(predicate, cancellationToken);

    public Task<PagedResult<TEntity>> FindPagedAsync(Expression<Func<TEntity, bool>>? predicate, int pageNumber, int pageSize, CancellationToken cancellationToken = default)
        => _repository.FindPagedAsync(predicate, pageNumber, pageSize, cancellationToken);

    public Task CreateManyAsync(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)
        => _repository.CreateManyAsync(entities, cancellationToken);

    public Task UpdateManyAsync(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)
        => _repository.UpdateManyAsync(entities, cancellationToken);

    public Task DeleteManyAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default)
        => _repository.DeleteManyAsync(predicate, cancellationToken);

    public Task DeleteAsync(TEntity entity, CancellationToken cancellationToken = default)
        => _repository.DeleteAsync(entity, cancellationToken);

    public Task<int> CountAsync(Expression<Func<TEntity, bool>>? predicate = null, CancellationToken cancellationToken = default)
        => _repository.CountAsync(predicate, cancellationToken);

    public Task<bool> ExistsAsync(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default)
        => _repository.ExistsAsync(predicate, cancellationToken);

    public IQueryable<TEntity> Query()
        => _repository.Query();

    public Task<TResult> ExecuteQueryAsync<TResult>(Func<IQueryable<TEntity>, Task<TResult>> query, CancellationToken cancellationToken = default)
        => _repository.ExecuteQueryAsync(query, cancellationToken);
}

public class CacheSettings
{
    public TimeSpan? AbsoluteExpiration { get; set; } = TimeSpan.FromMinutes(30);
    public TimeSpan? SlidingExpiration { get; set; } = TimeSpan.FromMinutes(5);
    public bool EnableCaching { get; set; } = true;
}
```

## Unit of Work Pattern

### Unit of Work Implementation

```csharp
public interface IUnitOfWork : IDisposable
{
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
    Task BeginTransactionAsync(CancellationToken cancellationToken = default);
    Task CommitTransactionAsync(CancellationToken cancellationToken = default);
    Task RollbackTransactionAsync(CancellationToken cancellationToken = default);

    // Repository factories
    IUserRepository Users { get; }
    IOrderRepository Orders { get; }
    IProductRepository Products { get; }
}

public class EfCoreUnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;
    private readonly IServiceProvider _serviceProvider;
    private IDbContextTransaction? _transaction;
    private bool _disposed;

    // Lazy-loaded repositories
    private IUserRepository? _users;
    private IOrderRepository? _orders;
    private IProductRepository? _products;

    public EfCoreUnitOfWork(ApplicationDbContext context, IServiceProvider serviceProvider)
    {
        _context = context;
        _serviceProvider = serviceProvider;
    }

    public IUserRepository Users =>
        _users ??= _serviceProvider.GetRequiredService<IUserRepository>();

    public IOrderRepository Orders =>
        _orders ??= _serviceProvider.GetRequiredService<IOrderRepository>();

    public IProductRepository Products =>
        _products ??= _serviceProvider.GetRequiredService<IProductRepository>();

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        return await _context.SaveChangesAsync(cancellationToken);
    }

    public async Task BeginTransactionAsync(CancellationToken cancellationToken = default)
    {
        _transaction = await _context.Database.BeginTransactionAsync(cancellationToken);
    }

    public async Task CommitTransactionAsync(CancellationToken cancellationToken = default)
    {
        if (_transaction != null)
        {
            await _transaction.CommitAsync(cancellationToken);
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }

    public async Task RollbackTransactionAsync(CancellationToken cancellationToken = default)
    {
        if (_transaction != null)
        {
            await _transaction.RollbackAsync(cancellationToken);
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            _transaction?.Dispose();
            _context.Dispose();
            _disposed = true;
        }
    }
}
```

## Database Migrations

### Migration Management

```csharp
public interface IMigrationService
{
    Task MigrateAsync(CancellationToken cancellationToken = default);
    Task<IEnumerable<string>> GetPendingMigrationsAsync(CancellationToken cancellationToken = default);
    Task<IEnumerable<string>> GetAppliedMigrationsAsync(CancellationToken cancellationToken = default);
    Task SeedDataAsync(CancellationToken cancellationToken = default);
}

public class EfCoreMigrationService : IMigrationService
{
    private readonly ApplicationDbContext _context;
    private readonly ILogger<EfCoreMigrationService> _logger;

    public EfCoreMigrationService(ApplicationDbContext context, ILogger<EfCoreMigrationService> logger)
    {
        _context = context;
        _logger = logger;
    }

    public async Task MigrateAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Starting database migration");

            var pendingMigrations = await _context.Database.GetPendingMigrationsAsync(cancellationToken);

            if (pendingMigrations.Any())
            {
                _logger.LogInformation("Applying {Count} pending migrations", pendingMigrations.Count());
                await _context.Database.MigrateAsync(cancellationToken);
                _logger.LogInformation("Database migration completed successfully");
            }
            else
            {
                _logger.LogInformation("No pending migrations found");
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Database migration failed");
            throw;
        }
    }

    public async Task<IEnumerable<string>> GetPendingMigrationsAsync(CancellationToken cancellationToken = default)
    {
        return await _context.Database.GetPendingMigrationsAsync(cancellationToken);
    }

    public async Task<IEnumerable<string>> GetAppliedMigrationsAsync(CancellationToken cancellationToken = default)
    {
        return await _context.Database.GetAppliedMigrationsAsync(cancellationToken);
    }

    public async Task SeedDataAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Starting data seeding");

            // Seed roles
            await SeedRolesAsync(cancellationToken);

            // Seed admin user
            await SeedAdminUserAsync(cancellationToken);

            // Seed sample data if in development
            if (Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT") == "Development")
            {
                await SeedSampleDataAsync(cancellationToken);
            }

            await _context.SaveChangesAsync(cancellationToken);

            _logger.LogInformation("Data seeding completed successfully");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Data seeding failed");
            throw;
        }
    }

    private async Task SeedRolesAsync(CancellationToken cancellationToken)
    {
        var roles = new[] { "Admin", "User", "Moderator" };

        foreach (var roleName in roles)
        {
            if (!await _context.Roles.AnyAsync(r => r.Name == roleName, cancellationToken))
            {
                _context.Roles.Add(new Role
                {
                    Id = Guid.NewGuid(),
                    Name = roleName,
                    CreatedAt = DateTime.UtcNow
                });
            }
        }
    }

    private async Task SeedAdminUserAsync(CancellationToken cancellationToken)
    {
        if (!await _context.Users.AnyAsync(u => u.Username == "admin", cancellationToken))
        {
            var adminUser = new User
            {
                Id = Guid.NewGuid(),
                Username = "admin",
                Email = "admin@example.com",
                FirstName = "System",
                LastName = "Administrator",
                PasswordHash = BCrypt.Net.BCrypt.HashPassword("admin123"),
                IsActive = true,
                CreatedAt = DateTime.UtcNow,
                UpdatedAt = DateTime.UtcNow
            };

            _context.Users.Add(adminUser);
        }
    }

    private async Task SeedSampleDataAsync(CancellationToken cancellationToken)
    {
        // Add sample data for development/testing
        if (!await _context.Users.AnyAsync(u => u.Username.StartsWith("user"), cancellationToken))
        {
            for (int i = 1; i <= 10; i++)
            {
                _context.Users.Add(new User
                {
                    Id = Guid.NewGuid(),
                    Username = $"user{i}",
                    Email = $"user{i}@example.com",
                    FirstName = $"User",
                    LastName = $"{i}",
                    PasswordHash = BCrypt.Net.BCrypt.HashPassword("password123"),
                    IsActive = true,
                    CreatedAt = DateTime.UtcNow,
                    UpdatedAt = DateTime.UtcNow
                });
            }
        }
    }
}
```

## Database Configuration

### Connection Management

```csharp
public class DatabaseConfiguration
{
    public string ConnectionString { get; set; } = string.Empty;
    public string Provider { get; set; } = "PostgreSQL";
    public int CommandTimeout { get; set; } = 30;
    public bool EnableSensitiveDataLogging { get; set; } = false;
    public bool EnableDetailedErrors { get; set; } = false;
    public RetryPolicy RetryPolicy { get; set; } = new();
    public ConnectionPool ConnectionPool { get; set; } = new();
}

public class RetryPolicy
{
    public int MaxRetryCount { get; set; } = 3;
    public TimeSpan MaxRetryDelay { get; set; } = TimeSpan.FromSeconds(30);
}

public class ConnectionPool
{
    public int MaxPoolSize { get; set; } = 100;
    public int MinPoolSize { get; set; } = 5;
    public TimeSpan ConnectionTimeout { get; set; } = TimeSpan.FromSeconds(30);
    public TimeSpan CommandTimeout { get; set; } = TimeSpan.FromSeconds(30);
}
```

### Configuration

```yaml
conduit:
  persistence:
    default:
      provider: "PostgreSQL"
      connectionString: "${DATABASE_CONNECTION_STRING}"
      commandTimeout: 30
      enableSensitiveDataLogging: false
      enableDetailedErrors: true
      retryPolicy:
        maxRetryCount: 3
        maxRetryDelaySeconds: 30
      connectionPool:
        maxPoolSize: 100
        minPoolSize: 5
        connectionTimeoutSeconds: 30

    caching:
      enabled: true
      provider: "Memory" # Memory, Redis, Distributed
      absoluteExpirationMinutes: 30
      slidingExpirationMinutes: 5
      connectionString: "${REDIS_CONNECTION_STRING}"

    readReplicas:
      - connectionString: "${READ_REPLICA_1_CONNECTION_STRING}"
        weight: 1
      - connectionString: "${READ_REPLICA_2_CONNECTION_STRING}"
        weight: 1

    migrations:
      autoMigrate: true
      seedData: true
      backupBeforeMigration: true
```

## Best Practices

### Repository Design
- **Single Responsibility** - Each repository manages one aggregate root
- **Interface Segregation** - Define specific repository interfaces
- **Async Operations** - Use async/await for all database operations
- **Error Handling** - Properly handle and log database exceptions

### Entity Design
- **Rich Domain Models** - Include business logic in entities
- **Value Objects** - Use value objects for immutable data
- **Aggregate Boundaries** - Maintain consistency within aggregates
- **Auditing** - Implement audit trails for important entities

### Performance
- **Query Optimization** - Use proper indexes and query patterns
- **Batch Operations** - Use bulk operations for multiple entities
- **Connection Pooling** - Configure appropriate connection pools
- **Caching Strategy** - Implement appropriate caching levels

### Data Integrity
- **Transactions** - Use transactions for multi-step operations
- **Constraints** - Implement database constraints
- **Validation** - Validate data at entity level
- **Concurrency** - Handle optimistic/pessimistic concurrency

## Next Steps

- **[Security](Security)** - Secure your data access layer
- **[Configuration](Configuration)** - Configure persistence settings
- **[Testing Guide](Testing-Guide)** - Test repository and data access code
- **[Metrics & Monitoring](Metrics-and-Monitoring)** - Monitor database performance
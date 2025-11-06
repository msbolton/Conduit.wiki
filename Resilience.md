# Resilience

The Conduit Framework provides comprehensive resilience patterns to handle failures gracefully and maintain system stability. This includes circuit breakers, retry policies, rate limiting, timeout management, and bulkhead isolation patterns.

## Core Resilience Patterns

### Resilience Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Resilience Layer                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │Circuit      │ │ Retry       │ │ Rate        │           │
│  │Breaker      │ │ Policy      │ │ Limiter     │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Timeout     │ │ Bulkhead    │ │ Cache       │           │
│  │ Manager     │ │ Isolation   │ │ Aside       │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                  Health Monitoring                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Health      │ │ Metrics     │ │ Dead Letter │           │
│  │ Checks      │ │ Collector   │ │ Queue       │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

## Circuit Breaker Pattern

### Circuit Breaker Implementation

```csharp
public interface ICircuitBreaker
{
    CircuitBreakerState State { get; }
    Task<T> ExecuteAsync<T>(Func<Task<T>> operation);
    Task ExecuteAsync(Func<Task> operation);
    void Reset();
    void Trip();
}

public class CircuitBreaker : ICircuitBreaker
{
    private readonly CircuitBreakerSettings _settings;
    private readonly ILogger<CircuitBreaker> _logger;
    private readonly object _lock = new();

    private CircuitBreakerState _state = CircuitBreakerState.Closed;
    private int _failureCount = 0;
    private DateTime _lastFailureTime = DateTime.MinValue;
    private DateTime _nextAttemptTime = DateTime.MinValue;

    public CircuitBreakerState State
    {
        get
        {
            lock (_lock)
            {
                if (_state == CircuitBreakerState.HalfOpen)
                {
                    return _state;
                }

                if (_state == CircuitBreakerState.Open && DateTime.UtcNow >= _nextAttemptTime)
                {
                    _state = CircuitBreakerState.HalfOpen;
                    _logger.LogInformation("Circuit breaker {Name} transitioned to Half-Open", _settings.Name);
                }

                return _state;
            }
        }
    }

    public CircuitBreaker(CircuitBreakerSettings settings, ILogger<CircuitBreaker> logger)
    {
        _settings = settings;
        _logger = logger;
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation)
    {
        if (!CanExecute())
        {
            throw new CircuitBreakerOpenException($"Circuit breaker {_settings.Name} is open");
        }

        try
        {
            var result = await operation();
            OnSuccess();
            return result;
        }
        catch (Exception ex)
        {
            OnFailure(ex);
            throw;
        }
    }

    public async Task ExecuteAsync(Func<Task> operation)
    {
        await ExecuteAsync(async () =>
        {
            await operation();
            return true; // Return dummy value for Task<T> signature
        });
    }

    private bool CanExecute()
    {
        lock (_lock)
        {
            return State != CircuitBreakerState.Open;
        }
    }

    private void OnSuccess()
    {
        lock (_lock)
        {
            _failureCount = 0;
            _lastFailureTime = DateTime.MinValue;

            if (_state == CircuitBreakerState.HalfOpen)
            {
                _state = CircuitBreakerState.Closed;
                _logger.LogInformation("Circuit breaker {Name} transitioned to Closed", _settings.Name);
            }
        }
    }

    private void OnFailure(Exception exception)
    {
        lock (_lock)
        {
            _failureCount++;
            _lastFailureTime = DateTime.UtcNow;

            _logger.LogWarning(exception, "Circuit breaker {Name} recorded failure {FailureCount}/{Threshold}",
                _settings.Name, _failureCount, _settings.FailureThreshold);

            if (_failureCount >= _settings.FailureThreshold)
            {
                Trip();
            }
        }
    }

    public void Reset()
    {
        lock (_lock)
        {
            _state = CircuitBreakerState.Closed;
            _failureCount = 0;
            _lastFailureTime = DateTime.MinValue;
            _nextAttemptTime = DateTime.MinValue;

            _logger.LogInformation("Circuit breaker {Name} manually reset", _settings.Name);
        }
    }

    public void Trip()
    {
        lock (_lock)
        {
            _state = CircuitBreakerState.Open;
            _nextAttemptTime = DateTime.UtcNow.Add(_settings.OpenTimeout);

            _logger.LogWarning("Circuit breaker {Name} tripped - will retry after {RetryTime}",
                _settings.Name, _nextAttemptTime);
        }
    }
}

public enum CircuitBreakerState
{
    Closed,   // Normal operation
    Open,     // Failing fast
    HalfOpen  // Testing if service recovered
}

public class CircuitBreakerSettings
{
    public string Name { get; set; } = string.Empty;
    public int FailureThreshold { get; set; } = 5;
    public TimeSpan OpenTimeout { get; set; } = TimeSpan.FromMinutes(1);
    public TimeSpan SamplingDuration { get; set; } = TimeSpan.FromMinutes(2);
    public int MinimumThroughput { get; set; } = 20;
}

public class CircuitBreakerOpenException : Exception
{
    public CircuitBreakerOpenException(string message) : base(message) { }
}
```

### Circuit Breaker Service

```csharp
public interface ICircuitBreakerService
{
    ICircuitBreaker GetCircuitBreaker(string name);
    Task<T> ExecuteAsync<T>(string circuitBreakerName, Func<Task<T>> operation);
    CircuitBreakerMetrics GetMetrics(string name);
    IEnumerable<CircuitBreakerStatus> GetAllStatuses();
}

public class CircuitBreakerService : ICircuitBreakerService
{
    private readonly ConcurrentDictionary<string, ICircuitBreaker> _circuitBreakers;
    private readonly CircuitBreakerConfiguration _configuration;
    private readonly ILogger<CircuitBreakerService> _logger;

    public CircuitBreakerService(
        CircuitBreakerConfiguration configuration,
        ILogger<CircuitBreakerService> logger)
    {
        _circuitBreakers = new ConcurrentDictionary<string, ICircuitBreaker>();
        _configuration = configuration;
        _logger = logger;
    }

    public ICircuitBreaker GetCircuitBreaker(string name)
    {
        return _circuitBreakers.GetOrAdd(name, CreateCircuitBreaker);
    }

    public async Task<T> ExecuteAsync<T>(string circuitBreakerName, Func<Task<T>> operation)
    {
        var circuitBreaker = GetCircuitBreaker(circuitBreakerName);
        return await circuitBreaker.ExecuteAsync(operation);
    }

    private ICircuitBreaker CreateCircuitBreaker(string name)
    {
        var settings = _configuration.GetSettings(name) ?? new CircuitBreakerSettings
        {
            Name = name,
            FailureThreshold = 5,
            OpenTimeout = TimeSpan.FromMinutes(1)
        };

        var logger = _logger; // Could create name-specific logger
        return new CircuitBreaker(settings, logger);
    }

    public CircuitBreakerMetrics GetMetrics(string name)
    {
        var circuitBreaker = _circuitBreakers.GetValueOrDefault(name);
        if (circuitBreaker == null)
        {
            return new CircuitBreakerMetrics { Name = name, State = CircuitBreakerState.Closed };
        }

        return new CircuitBreakerMetrics
        {
            Name = name,
            State = circuitBreaker.State
            // Add more metrics as needed
        };
    }

    public IEnumerable<CircuitBreakerStatus> GetAllStatuses()
    {
        return _circuitBreakers.Select(kvp => new CircuitBreakerStatus
        {
            Name = kvp.Key,
            State = kvp.Value.State
        });
    }
}
```

## Retry Policies

### Retry Policy Implementation

```csharp
public interface IRetryPolicy
{
    Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken cancellationToken = default);
    Task ExecuteAsync(Func<Task> operation, CancellationToken cancellationToken = default);
}

public class RetryPolicy : IRetryPolicy
{
    private readonly RetryPolicySettings _settings;
    private readonly ILogger<RetryPolicy> _logger;

    public RetryPolicy(RetryPolicySettings settings, ILogger<RetryPolicy> logger)
    {
        _settings = settings;
        _logger = logger;
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken cancellationToken = default)
    {
        var attempt = 0;
        var delay = _settings.InitialDelay;

        while (true)
        {
            attempt++;

            try
            {
                return await operation();
            }
            catch (Exception ex) when (ShouldRetry(ex, attempt))
            {
                _logger.LogWarning(ex, "Retry attempt {Attempt}/{MaxAttempts} failed, retrying in {Delay}ms",
                    attempt, _settings.MaxAttempts, delay.TotalMilliseconds);

                if (attempt >= _settings.MaxAttempts)
                {
                    _logger.LogError(ex, "All {MaxAttempts} retry attempts exhausted", _settings.MaxAttempts);
                    throw;
                }

                await Task.Delay(delay, cancellationToken);
                delay = CalculateNextDelay(delay, attempt);
            }
        }
    }

    public async Task ExecuteAsync(Func<Task> operation, CancellationToken cancellationToken = default)
    {
        await ExecuteAsync(async () =>
        {
            await operation();
            return true;
        }, cancellationToken);
    }

    private bool ShouldRetry(Exception exception, int attempt)
    {
        if (attempt >= _settings.MaxAttempts)
            return false;

        // Check if exception type is retryable
        if (_settings.RetryableExceptions.Any() &&
            !_settings.RetryableExceptions.Contains(exception.GetType()))
        {
            return false;
        }

        // Check if exception type is non-retryable
        if (_settings.NonRetryableExceptions.Contains(exception.GetType()))
        {
            return false;
        }

        // Default retryable exceptions
        return exception is TimeoutException ||
               exception is HttpRequestException ||
               exception is SocketException ||
               (exception is SqlException sqlEx && IsTransientSqlError(sqlEx));
    }

    private TimeSpan CalculateNextDelay(TimeSpan currentDelay, int attempt)
    {
        return _settings.BackoffStrategy switch
        {
            BackoffStrategy.Fixed => _settings.InitialDelay,
            BackoffStrategy.Linear => TimeSpan.FromMilliseconds(currentDelay.TotalMilliseconds + _settings.InitialDelay.TotalMilliseconds),
            BackoffStrategy.Exponential => TimeSpan.FromMilliseconds(currentDelay.TotalMilliseconds * _settings.BackoffMultiplier),
            BackoffStrategy.ExponentialWithJitter => AddJitter(TimeSpan.FromMilliseconds(currentDelay.TotalMilliseconds * _settings.BackoffMultiplier)),
            _ => currentDelay
        };
    }

    private TimeSpan AddJitter(TimeSpan delay)
    {
        var jitter = Random.Shared.NextDouble() * _settings.JitterMaxPercentage / 100.0;
        var jitterAmount = delay.TotalMilliseconds * jitter;
        return TimeSpan.FromMilliseconds(delay.TotalMilliseconds + jitterAmount);
    }

    private bool IsTransientSqlError(SqlException sqlException)
    {
        var transientErrorCodes = new[] { 2, 53, 64, 233, 10053, 10054, 10060, 40197, 40501, 40613 };
        return transientErrorCodes.Contains(sqlException.Number);
    }
}

public class RetryPolicySettings
{
    public int MaxAttempts { get; set; } = 3;
    public TimeSpan InitialDelay { get; set; } = TimeSpan.FromSeconds(1);
    public BackoffStrategy BackoffStrategy { get; set; } = BackoffStrategy.Exponential;
    public double BackoffMultiplier { get; set; } = 2.0;
    public double JitterMaxPercentage { get; set; } = 10.0;
    public List<Type> RetryableExceptions { get; set; } = new();
    public List<Type> NonRetryableExceptions { get; set; } = new();
}

public enum BackoffStrategy
{
    Fixed,
    Linear,
    Exponential,
    ExponentialWithJitter
}
```

## Rate Limiting

### Token Bucket Rate Limiter

```csharp
public interface IRateLimiter
{
    Task<bool> IsAllowedAsync(string key, int maxRequests, TimeSpan window, CancellationToken cancellationToken = default);
    Task<RateLimitResult> CheckAsync(string key, int maxRequests, TimeSpan window, CancellationToken cancellationToken = default);
    Task ResetAsync(string key);
}

public class TokenBucketRateLimiter : IRateLimiter
{
    private readonly ConcurrentDictionary<string, TokenBucket> _buckets;
    private readonly ILogger<TokenBucketRateLimiter> _logger;

    public TokenBucketRateLimiter(ILogger<TokenBucketRateLimiter> logger)
    {
        _buckets = new ConcurrentDictionary<string, TokenBucket>();
        _logger = logger;
    }

    public async Task<bool> IsAllowedAsync(string key, int maxRequests, TimeSpan window, CancellationToken cancellationToken = default)
    {
        var result = await CheckAsync(key, maxRequests, window, cancellationToken);
        return result.IsAllowed;
    }

    public async Task<RateLimitResult> CheckAsync(string key, int maxRequests, TimeSpan window, CancellationToken cancellationToken = default)
    {
        var bucket = _buckets.GetOrAdd(key, _ => new TokenBucket(maxRequests, window));

        lock (bucket)
        {
            bucket.Refill();

            if (bucket.TryConsume())
            {
                return new RateLimitResult
                {
                    IsAllowed = true,
                    RemainingRequests = bucket.AvailableTokens,
                    ResetTime = bucket.NextRefillTime
                };
            }
            else
            {
                _logger.LogWarning("Rate limit exceeded for key {Key}", key);

                return new RateLimitResult
                {
                    IsAllowed = false,
                    RemainingRequests = 0,
                    ResetTime = bucket.NextRefillTime,
                    RetryAfter = bucket.NextRefillTime.Subtract(DateTime.UtcNow)
                };
            }
        }
    }

    public async Task ResetAsync(string key)
    {
        _buckets.TryRemove(key, out _);
    }

    private class TokenBucket
    {
        private readonly int _capacity;
        private readonly TimeSpan _refillInterval;
        private int _availableTokens;
        private DateTime _lastRefillTime;

        public int AvailableTokens => _availableTokens;
        public DateTime NextRefillTime => _lastRefillTime.Add(_refillInterval);

        public TokenBucket(int capacity, TimeSpan refillInterval)
        {
            _capacity = capacity;
            _refillInterval = refillInterval;
            _availableTokens = capacity;
            _lastRefillTime = DateTime.UtcNow;
        }

        public void Refill()
        {
            var now = DateTime.UtcNow;
            var timeSinceLastRefill = now - _lastRefillTime;

            if (timeSinceLastRefill >= _refillInterval)
            {
                _availableTokens = _capacity;
                _lastRefillTime = now;
            }
        }

        public bool TryConsume()
        {
            if (_availableTokens > 0)
            {
                _availableTokens--;
                return true;
            }
            return false;
        }
    }
}

public class RateLimitResult
{
    public bool IsAllowed { get; set; }
    public int RemainingRequests { get; set; }
    public DateTime ResetTime { get; set; }
    public TimeSpan? RetryAfter { get; set; }
}

public class RateLimitExceededException : Exception
{
    public TimeSpan? RetryAfter { get; }

    public RateLimitExceededException(string message, TimeSpan? retryAfter = null) : base(message)
    {
        RetryAfter = retryAfter;
    }
}
```

## Timeout Management

### Timeout Policy

```csharp
public interface ITimeoutPolicy
{
    Task<T> ExecuteAsync<T>(Func<Task<T>> operation, TimeSpan timeout, CancellationToken cancellationToken = default);
    Task ExecuteAsync(Func<Task> operation, TimeSpan timeout, CancellationToken cancellationToken = default);
}

public class TimeoutPolicy : ITimeoutPolicy
{
    private readonly ILogger<TimeoutPolicy> _logger;

    public TimeoutPolicy(ILogger<TimeoutPolicy> logger)
    {
        _logger = logger;
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, TimeSpan timeout, CancellationToken cancellationToken = default)
    {
        using var timeoutCts = new CancellationTokenSource(timeout);
        using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken, timeoutCts.Token);

        try
        {
            return await operation().ConfigureAwait(false);
        }
        catch (OperationCanceledException) when (timeoutCts.Token.IsCancellationRequested)
        {
            _logger.LogWarning("Operation timed out after {Timeout}ms", timeout.TotalMilliseconds);
            throw new TimeoutException($"Operation timed out after {timeout.TotalMilliseconds}ms");
        }
    }

    public async Task ExecuteAsync(Func<Task> operation, TimeSpan timeout, CancellationToken cancellationToken = default)
    {
        await ExecuteAsync(async () =>
        {
            await operation();
            return true;
        }, timeout, cancellationToken);
    }
}
```

## Bulkhead Isolation

### Semaphore-based Bulkhead

```csharp
public interface IBulkhead
{
    Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken cancellationToken = default);
    Task ExecuteAsync(Func<Task> operation, CancellationToken cancellationToken = default);
    BulkheadMetrics GetMetrics();
}

public class SemaphoreBulkhead : IBulkhead
{
    private readonly SemaphoreSlim _semaphore;
    private readonly BulkheadSettings _settings;
    private readonly ILogger<SemaphoreBulkhead> _logger;
    private readonly BulkheadMetrics _metrics;

    public SemaphoreBulkhead(BulkheadSettings settings, ILogger<SemaphoreBulkhead> logger)
    {
        _settings = settings;
        _logger = logger;
        _semaphore = new SemaphoreSlim(settings.MaxConcurrency, settings.MaxConcurrency);
        _metrics = new BulkheadMetrics { Name = settings.Name };
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken cancellationToken = default)
    {
        if (!await _semaphore.WaitAsync(_settings.MaxWaitTime, cancellationToken))
        {
            _metrics.IncrementRejections();
            _logger.LogWarning("Bulkhead {Name} rejected request - max concurrency reached", _settings.Name);
            throw new BulkheadRejectedException($"Bulkhead {_settings.Name} capacity exceeded");
        }

        _metrics.IncrementExecutions();

        try
        {
            var result = await operation();
            _metrics.IncrementSuccesses();
            return result;
        }
        catch (Exception ex)
        {
            _metrics.IncrementFailures();
            _logger.LogError(ex, "Bulkhead {Name} operation failed", _settings.Name);
            throw;
        }
        finally
        {
            _semaphore.Release();
        }
    }

    public async Task ExecuteAsync(Func<Task> operation, CancellationToken cancellationToken = default)
    {
        await ExecuteAsync(async () =>
        {
            await operation();
            return true;
        }, cancellationToken);
    }

    public BulkheadMetrics GetMetrics()
    {
        _metrics.AvailableSlots = _semaphore.CurrentCount;
        _metrics.OccupiedSlots = _settings.MaxConcurrency - _semaphore.CurrentCount;
        return _metrics;
    }
}

public class BulkheadSettings
{
    public string Name { get; set; } = string.Empty;
    public int MaxConcurrency { get; set; } = 10;
    public TimeSpan MaxWaitTime { get; set; } = TimeSpan.FromSeconds(5);
}

public class BulkheadMetrics
{
    public string Name { get; set; } = string.Empty;
    public int AvailableSlots { get; set; }
    public int OccupiedSlots { get; set; }
    public long TotalExecutions { get; private set; }
    public long TotalSuccesses { get; private set; }
    public long TotalFailures { get; private set; }
    public long TotalRejections { get; private set; }

    public void IncrementExecutions() => Interlocked.Increment(ref TotalExecutions);
    public void IncrementSuccesses() => Interlocked.Increment(ref TotalSuccesses);
    public void IncrementFailures() => Interlocked.Increment(ref TotalFailures);
    public void IncrementRejections() => Interlocked.Increment(ref TotalRejections);
}

public class BulkheadRejectedException : Exception
{
    public BulkheadRejectedException(string message) : base(message) { }
}
```

## Resilience Pipeline Behaviors

### Circuit Breaker Behavior

```csharp
public class CircuitBreakerBehavior : IPipelineBehavior
{
    private readonly ICircuitBreakerService _circuitBreakerService;
    private readonly ILogger<CircuitBreakerBehavior> _logger;

    public CircuitBreakerBehavior(
        ICircuitBreakerService circuitBreakerService,
        ILogger<CircuitBreakerBehavior> logger)
    {
        _circuitBreakerService = circuitBreakerService;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var circuitBreakerAttribute = typeof(TRequest).GetCustomAttribute<CircuitBreakerAttribute>();
        if (circuitBreakerAttribute == null)
        {
            return await next();
        }

        var circuitBreakerName = circuitBreakerAttribute.Name ?? typeof(TRequest).Name;

        return await _circuitBreakerService.ExecuteAsync(circuitBreakerName, next);
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class CircuitBreakerAttribute : Attribute
{
    public string? Name { get; set; }

    public CircuitBreakerAttribute(string? name = null)
    {
        Name = name;
    }
}
```

### Combined Resilience Behavior

```csharp
public class ResilienceBehavior : IPipelineBehavior
{
    private readonly ICircuitBreakerService _circuitBreakerService;
    private readonly IRetryPolicy _retryPolicy;
    private readonly ITimeoutPolicy _timeoutPolicy;
    private readonly IRateLimiter _rateLimiter;
    private readonly ILogger<ResilienceBehavior> _logger;

    public ResilienceBehavior(
        ICircuitBreakerService circuitBreakerService,
        IRetryPolicy retryPolicy,
        ITimeoutPolicy timeoutPolicy,
        IRateLimiter rateLimiter,
        ILogger<ResilienceBehavior> logger)
    {
        _circuitBreakerService = circuitBreakerService;
        _retryPolicy = retryPolicy;
        _timeoutPolicy = timeoutPolicy;
        _rateLimiter = rateLimiter;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var resilienceAttribute = typeof(TRequest).GetCustomAttribute<ResilienceAttribute>();
        if (resilienceAttribute == null)
        {
            return await next();
        }

        var context = new ResilienceContext
        {
            RequestType = typeof(TRequest).Name,
            Attribute = resilienceAttribute
        };

        // Apply resilience patterns in order
        return await ApplyResilienceAsync(context, next, cancellationToken);
    }

    private async Task<TResponse> ApplyResilienceAsync<TResponse>(
        ResilienceContext context,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        // 1. Rate Limiting (outermost)
        if (context.Attribute.EnableRateLimit)
        {
            var rateLimitKey = $"{context.RequestType}:rate_limit";
            var isAllowed = await _rateLimiter.IsAllowedAsync(
                rateLimitKey,
                context.Attribute.RateLimitRequests,
                TimeSpan.FromSeconds(context.Attribute.RateLimitWindowSeconds),
                cancellationToken);

            if (!isAllowed)
            {
                throw new RateLimitExceededException("Rate limit exceeded");
            }
        }

        // 2. Circuit Breaker
        if (context.Attribute.EnableCircuitBreaker)
        {
            var circuitBreakerName = context.Attribute.CircuitBreakerName ?? context.RequestType;
            return await _circuitBreakerService.ExecuteAsync(circuitBreakerName, async () =>
            {
                // 3. Retry Policy
                if (context.Attribute.EnableRetry)
                {
                    return await _retryPolicy.ExecuteAsync(async () =>
                    {
                        // 4. Timeout (innermost)
                        if (context.Attribute.TimeoutSeconds > 0)
                        {
                            return await _timeoutPolicy.ExecuteAsync(
                                next,
                                TimeSpan.FromSeconds(context.Attribute.TimeoutSeconds),
                                cancellationToken);
                        }
                        else
                        {
                            return await next();
                        }
                    }, cancellationToken);
                }
                else
                {
                    // No retry - just timeout and execute
                    if (context.Attribute.TimeoutSeconds > 0)
                    {
                        return await _timeoutPolicy.ExecuteAsync(
                            next,
                            TimeSpan.FromSeconds(context.Attribute.TimeoutSeconds),
                            cancellationToken);
                    }
                    else
                    {
                        return await next();
                    }
                }
            });
        }
        else
        {
            // No circuit breaker - continue with retry and timeout
            if (context.Attribute.EnableRetry)
            {
                return await _retryPolicy.ExecuteAsync(async () =>
                {
                    if (context.Attribute.TimeoutSeconds > 0)
                    {
                        return await _timeoutPolicy.ExecuteAsync(
                            next,
                            TimeSpan.FromSeconds(context.Attribute.TimeoutSeconds),
                            cancellationToken);
                    }
                    else
                    {
                        return await next();
                    }
                }, cancellationToken);
            }
            else
            {
                if (context.Attribute.TimeoutSeconds > 0)
                {
                    return await _timeoutPolicy.ExecuteAsync(
                        next,
                        TimeSpan.FromSeconds(context.Attribute.TimeoutSeconds),
                        cancellationToken);
                }
                else
                {
                    return await next();
                }
            }
        }
    }

    private class ResilienceContext
    {
        public string RequestType { get; set; } = string.Empty;
        public ResilienceAttribute Attribute { get; set; } = null!;
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class ResilienceAttribute : Attribute
{
    // Circuit Breaker
    public bool EnableCircuitBreaker { get; set; } = false;
    public string? CircuitBreakerName { get; set; }

    // Retry
    public bool EnableRetry { get; set; } = false;

    // Timeout
    public int TimeoutSeconds { get; set; } = 0;

    // Rate Limiting
    public bool EnableRateLimit { get; set; } = false;
    public int RateLimitRequests { get; set; } = 100;
    public int RateLimitWindowSeconds { get; set; } = 60;

    public ResilienceAttribute()
    {
    }
}

// Usage examples
[Resilience(
    EnableCircuitBreaker = true,
    CircuitBreakerName = "payment-service",
    EnableRetry = true,
    TimeoutSeconds = 30)]
public class ProcessPaymentCommand : ICommand<PaymentResult>
{
    public decimal Amount { get; set; }
    public string PaymentMethodId { get; set; } = string.Empty;
}

[Resilience(
    EnableRateLimit = true,
    RateLimitRequests = 10,
    RateLimitWindowSeconds = 60,
    TimeoutSeconds = 5)]
public class SearchProductsQuery : IQuery<List<ProductDto>>
{
    public string SearchTerm { get; set; } = string.Empty;
}
```

## Health Monitoring

### Health Check System

```csharp
public interface IHealthCheck
{
    string Name { get; }
    Task<HealthCheckResult> CheckHealthAsync(CancellationToken cancellationToken = default);
}

public class DatabaseHealthCheck : IHealthCheck
{
    private readonly IDbConnection _connection;
    private readonly ILogger<DatabaseHealthCheck> _logger;

    public string Name => "Database";

    public DatabaseHealthCheck(IDbConnection connection, ILogger<DatabaseHealthCheck> logger)
    {
        _connection = connection;
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            var stopwatch = Stopwatch.StartNew();

            // Simple connectivity test
            await _connection.OpenAsync(cancellationToken);

            // Execute a simple query
            using var command = _connection.CreateCommand();
            command.CommandText = "SELECT 1";
            await command.ExecuteScalarAsync(cancellationToken);

            stopwatch.Stop();

            return HealthCheckResult.Healthy($"Database connection successful in {stopwatch.ElapsedMilliseconds}ms");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Database health check failed");
            return HealthCheckResult.Unhealthy("Database connection failed", ex);
        }
        finally
        {
            if (_connection.State == ConnectionState.Open)
            {
                await _connection.CloseAsync();
            }
        }
    }
}

public class HealthCheckResult
{
    public HealthStatus Status { get; private set; }
    public string Description { get; private set; }
    public Exception? Exception { get; private set; }
    public Dictionary<string, object> Data { get; private set; }

    private HealthCheckResult(HealthStatus status, string description, Exception? exception = null)
    {
        Status = status;
        Description = description;
        Exception = exception;
        Data = new Dictionary<string, object>();
    }

    public static HealthCheckResult Healthy(string description = "Healthy")
    {
        return new HealthCheckResult(HealthStatus.Healthy, description);
    }

    public static HealthCheckResult Degraded(string description = "Degraded", Exception? exception = null)
    {
        return new HealthCheckResult(HealthStatus.Degraded, description, exception);
    }

    public static HealthCheckResult Unhealthy(string description = "Unhealthy", Exception? exception = null)
    {
        return new HealthCheckResult(HealthStatus.Unhealthy, description, exception);
    }
}

public enum HealthStatus
{
    Healthy,
    Degraded,
    Unhealthy
}
```

## Configuration

### Resilience Configuration

```yaml
conduit:
  resilience:
    circuitBreakers:
      default:
        failureThreshold: 5
        openTimeoutSeconds: 60
        samplingDurationSeconds: 120
        minimumThroughput: 20

      payment-service:
        failureThreshold: 3
        openTimeoutSeconds: 30

    retry:
      maxAttempts: 3
      initialDelaySeconds: 1
      backoffStrategy: "ExponentialWithJitter"
      backoffMultiplier: 2.0
      jitterMaxPercentage: 10.0

    rateLimit:
      defaultRequests: 100
      defaultWindowSeconds: 60

    timeout:
      defaultTimeoutSeconds: 30

    bulkhead:
      defaultMaxConcurrency: 10
      defaultMaxWaitTimeSeconds: 5

    healthChecks:
      enabled: true
      intervalSeconds: 30
      timeoutSeconds: 5
      checks:
        - name: "database"
          type: "DatabaseHealthCheck"
        - name: "redis"
          type: "RedisHealthCheck"
```

## Best Practices

### Resilience Design
- **Combine Patterns** - Use multiple resilience patterns together
- **Fail Fast** - Detect failures quickly and avoid cascading issues
- **Graceful Degradation** - Provide reduced functionality when services fail
- **Bulkhead Isolation** - Isolate critical resources

### Circuit Breaker
- **Appropriate Thresholds** - Set failure thresholds based on service characteristics
- **Reasonable Timeouts** - Don't make timeout too short or too long
- **Health Checks** - Use health checks to inform circuit breaker state
- **Monitoring** - Monitor circuit breaker state and transitions

### Retry Policies
- **Exponential Backoff** - Use exponential backoff with jitter
- **Idempotency** - Ensure operations are idempotent
- **Transient Errors** - Only retry transient errors
- **Maximum Attempts** - Set reasonable maximum retry attempts

### Rate Limiting
- **Fair Distribution** - Distribute rate limits fairly across users
- **Different Limits** - Apply different limits for different operations
- **Bypass Mechanisms** - Provide bypass for critical operations
- **Clear Messages** - Provide clear error messages when rate limited

## Next Steps

- **[Security](Security)** - Secure resilience implementations
- **[Metrics & Monitoring](Metrics-and-Monitoring)** - Monitor resilience patterns
- **[Configuration](Configuration)** - Configure resilience settings
- **[Testing Guide](Testing-Guide)** - Test resilience behaviors
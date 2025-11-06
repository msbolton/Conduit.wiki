# Pipeline System

The Conduit Framework uses a sophisticated pipeline system for processing all messages (Commands, Queries, and Events). This pipeline enables cross-cutting concerns like validation, authentication, logging, and metrics to be applied consistently across all message types through a chain of behaviors.

## Core Concepts

### Pipeline Architecture

The pipeline system implements the Chain of Responsibility pattern, where each behavior in the chain can:
- **Process the message** and pass it to the next behavior
- **Short-circuit the pipeline** by not calling the next behavior
- **Modify the request** before passing it forward
- **Modify the response** after receiving it from downstream behaviors
- **Handle exceptions** from downstream behaviors

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Behavior 1 │───▶│  Behavior 2 │───▶│  Behavior 3 │───▶│   Handler   │
│(Validation) │    │(Security)   │    │(Logging)    │    │(Business)   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │                   │
       ▼                   ▼                   ▼                   ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Request   │    │   Request   │    │   Request   │    │   Response  │
│ Validation  │    │   AuthZ     │    │   Metrics   │    │   Result    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Pipeline Phases

The pipeline supports three distinct phases:

1. **PreProcessing** - Execute before the handler
2. **Processing** - The actual message handler
3. **PostProcessing** - Execute after the handler

### Behavior Ordering

Behaviors are ordered based on:
- **Phase** - PreProcessing, Processing, PostProcessing
- **Priority** - Numeric priority within phase (higher = earlier)
- **Order** - Fine-grained ordering (Early, Normal, Late)

## IPipelineBehavior Interface

All pipeline behaviors implement the `IPipelineBehavior` interface:

```csharp
using Conduit.Api;

public interface IPipelineBehavior
{
    Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default);
}

// The delegate for calling the next behavior in the chain
public delegate Task<TResponse> RequestHandlerDelegate<TResponse>();
```

## Creating Pipeline Behaviors

### Basic Behavior Structure

```csharp
using Conduit.Api;
using Microsoft.Extensions.Logging;

public class LoggingBehavior : IPipelineBehavior
{
    private readonly ILogger<LoggingBehavior> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var requestName = typeof(TRequest).Name;
        var responseName = typeof(TResponse).Name;
        var requestId = Guid.NewGuid();

        _logger.LogInformation("Starting request {RequestName} with ID {RequestId}",
            requestName, requestId);

        var stopwatch = Stopwatch.StartNew();

        try
        {
            // Call the next behavior/handler in the pipeline
            var response = await next();

            stopwatch.Stop();

            _logger.LogInformation(
                "Completed request {RequestName} with ID {RequestId} in {ElapsedMs}ms",
                requestName, requestId, stopwatch.ElapsedMilliseconds);

            return response;
        }
        catch (Exception ex)
        {
            stopwatch.Stop();

            _logger.LogError(ex,
                "Request {RequestName} with ID {RequestId} failed after {ElapsedMs}ms",
                requestName, requestId, stopwatch.ElapsedMilliseconds);

            throw;
        }
    }
}
```

### Validation Behavior

```csharp
using FluentValidation;

public class ValidationBehavior : IPipelineBehavior
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<ValidationBehavior> _logger;

    public ValidationBehavior(IServiceProvider serviceProvider, ILogger<ValidationBehavior> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Get validator for the request type
        var validatorType = typeof(IValidator<>).MakeGenericType(typeof(TRequest));
        var validator = _serviceProvider.GetService(validatorType) as IValidator;

        if (validator != null)
        {
            _logger.LogDebug("Validating request {RequestType}", typeof(TRequest).Name);

            // Create validation context
            var context = new ValidationContext<TRequest>(request);

            // Validate the request
            var validationResult = await validator.ValidateAsync(context, cancellationToken);

            if (!validationResult.IsValid)
            {
                var errors = validationResult.Errors
                    .GroupBy(x => x.PropertyName)
                    .ToDictionary(
                        g => g.Key,
                        g => g.Select(x => x.ErrorMessage).ToArray()
                    );

                _logger.LogWarning("Validation failed for {RequestType}: {@Errors}",
                    typeof(TRequest).Name, errors);

                throw new ValidationException("Request validation failed", validationResult.Errors);
            }

            _logger.LogDebug("Validation succeeded for {RequestType}", typeof(TRequest).Name);
        }

        // Continue to next behavior/handler
        return await next();
    }
}
```

### Authentication & Authorization Behavior

```csharp
using System.Security.Claims;

public class AuthorizationBehavior : IPipelineBehavior
{
    private readonly ISecurityContext _securityContext;
    private readonly IAuthorizationService _authorizationService;
    private readonly ILogger<AuthorizationBehavior> _logger;

    public AuthorizationBehavior(
        ISecurityContext securityContext,
        IAuthorizationService authorizationService,
        ILogger<AuthorizationBehavior> logger)
    {
        _securityContext = securityContext;
        _authorizationService = authorizationService;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Check if request requires authorization
        var requiresAuth = GetAuthorizationRequirement<TRequest>();

        if (requiresAuth == null)
        {
            // No authorization required, continue
            return await next();
        }

        var currentUser = _securityContext.CurrentUser;

        if (currentUser == null || !currentUser.Identity.IsAuthenticated)
        {
            _logger.LogWarning("Unauthorized access attempt for {RequestType}", typeof(TRequest).Name);
            throw new UnauthorizedAccessException("Authentication required");
        }

        // Check authorization
        var authResult = await _authorizationService.AuthorizeAsync(
            currentUser, request, requiresAuth.Policy);

        if (!authResult.Succeeded)
        {
            _logger.LogWarning("Access denied for user {UserId} to {RequestType}",
                currentUser.Identity.Name, typeof(TRequest).Name);

            throw new UnauthorizedAccessException($"Access denied to {typeof(TRequest).Name}");
        }

        _logger.LogDebug("Authorization succeeded for user {UserId} to {RequestType}",
            currentUser.Identity.Name, typeof(TRequest).Name);

        return await next();
    }

    private AuthorizeAttribute? GetAuthorizationRequirement<TRequest>()
    {
        return typeof(TRequest).GetCustomAttribute<AuthorizeAttribute>();
    }
}
```

### Caching Behavior

```csharp
using Microsoft.Extensions.Caching.Memory;

public class CachingBehavior : IPipelineBehavior
{
    private readonly IMemoryCache _cache;
    private readonly ILogger<CachingBehavior> _logger;

    public CachingBehavior(IMemoryCache cache, ILogger<CachingBehavior> logger)
    {
        _cache = cache;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Only cache queries, not commands
        if (!IsQuery<TRequest>())
        {
            return await next();
        }

        // Check for cache attribute
        var cacheAttribute = typeof(TRequest).GetCustomAttribute<CacheableAttribute>();
        if (cacheAttribute == null)
        {
            return await next();
        }

        // Generate cache key
        var cacheKey = GenerateCacheKey(request);

        // Try to get from cache
        if (_cache.TryGetValue(cacheKey, out TResponse? cachedResponse))
        {
            _logger.LogDebug("Cache hit for {RequestType} with key {CacheKey}",
                typeof(TRequest).Name, cacheKey);
            return cachedResponse!;
        }

        _logger.LogDebug("Cache miss for {RequestType} with key {CacheKey}",
            typeof(TRequest).Name, cacheKey);

        // Execute the request
        var response = await next();

        // Cache the response
        var cacheOptions = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(cacheAttribute.DurationSeconds),
            Priority = CacheItemPriority.Normal
        };

        _cache.Set(cacheKey, response, cacheOptions);

        _logger.LogDebug("Cached response for {RequestType} with key {CacheKey}",
            typeof(TRequest).Name, cacheKey);

        return response;
    }

    private bool IsQuery<TRequest>()
    {
        return typeof(TRequest).GetInterfaces()
            .Any(i => i.IsGenericType && i.GetGenericTypeDefinition() == typeof(IQuery<>));
    }

    private string GenerateCacheKey<TRequest>(TRequest request)
    {
        var requestType = typeof(TRequest).Name;
        var requestHash = JsonSerializer.Serialize(request).GetHashCode();
        return $"{requestType}:{requestHash}";
    }
}

// Attribute to mark cacheable queries
[AttributeUsage(AttributeTargets.Class)]
public class CacheableAttribute : Attribute
{
    public int DurationSeconds { get; set; } = 300; // 5 minutes default

    public CacheableAttribute(int durationSeconds = 300)
    {
        DurationSeconds = durationSeconds;
    }
}
```

### Metrics Behavior

```csharp
using System.Diagnostics.Metrics;

public class MetricsBehavior : IPipelineBehavior
{
    private readonly Meter _meter;
    private readonly Counter<long> _requestCounter;
    private readonly Histogram<double> _requestDuration;
    private readonly ILogger<MetricsBehavior> _logger;

    public MetricsBehavior(IMeterFactory meterFactory, ILogger<MetricsBehavior> logger)
    {
        _meter = meterFactory.Create("Conduit.Pipeline");
        _requestCounter = _meter.CreateCounter<long>("conduit_requests_total",
            description: "Total number of requests processed");
        _requestDuration = _meter.CreateHistogram<double>("conduit_request_duration_ms",
            description: "Request processing duration in milliseconds");
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var requestType = typeof(TRequest).Name;
        var responseType = typeof(TResponse).Name;
        var stopwatch = Stopwatch.StartNew();

        var tags = new TagList
        {
            ["request_type"] = requestType,
            ["response_type"] = responseType,
            ["message_kind"] = GetMessageKind<TRequest>()
        };

        try
        {
            var response = await next();

            stopwatch.Stop();

            // Record successful request
            tags["status"] = "success";
            _requestCounter.Add(1, tags);
            _requestDuration.Record(stopwatch.Elapsed.TotalMilliseconds, tags);

            return response;
        }
        catch (Exception ex)
        {
            stopwatch.Stop();

            // Record failed request
            tags["status"] = "error";
            tags["error_type"] = ex.GetType().Name;
            _requestCounter.Add(1, tags);
            _requestDuration.Record(stopwatch.Elapsed.TotalMilliseconds, tags);

            throw;
        }
    }

    private string GetMessageKind<TRequest>()
    {
        var requestType = typeof(TRequest);

        if (requestType.GetInterfaces().Any(i => i.IsGenericType &&
            i.GetGenericTypeDefinition() == typeof(ICommand<>)))
            return "command";

        if (requestType.GetInterfaces().Any(i => i.IsGenericType &&
            i.GetGenericTypeDefinition() == typeof(IQuery<>)))
            return "query";

        if (requestType.GetInterfaces().Any(i => i == typeof(IEvent)))
            return "event";

        return "unknown";
    }
}
```

### Transaction Behavior

```csharp
using System.Transactions;

public class TransactionBehavior : IPipelineBehavior
{
    private readonly ILogger<TransactionBehavior> _logger;

    public TransactionBehavior(ILogger<TransactionBehavior> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Only apply transactions to commands that require them
        var transactionAttribute = typeof(TRequest).GetCustomAttribute<TransactionalAttribute>();
        if (transactionAttribute == null)
        {
            return await next();
        }

        _logger.LogDebug("Starting transaction for {RequestType}", typeof(TRequest).Name);

        var transactionOptions = new TransactionOptions
        {
            IsolationLevel = transactionAttribute.IsolationLevel,
            Timeout = TimeSpan.FromSeconds(transactionAttribute.TimeoutSeconds)
        };

        using var transactionScope = new TransactionScope(
            TransactionScopeOption.Required,
            transactionOptions,
            TransactionScopeAsyncFlowOption.Enabled);

        try
        {
            var response = await next();

            // Complete the transaction
            transactionScope.Complete();

            _logger.LogDebug("Transaction completed for {RequestType}", typeof(TRequest).Name);

            return response;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Transaction failed for {RequestType}", typeof(TRequest).Name);
            // Transaction will be automatically rolled back
            throw;
        }
    }
}

// Attribute to mark commands as transactional
[AttributeUsage(AttributeTargets.Class)]
public class TransactionalAttribute : Attribute
{
    public IsolationLevel IsolationLevel { get; set; } = IsolationLevel.ReadCommitted;
    public int TimeoutSeconds { get; set; } = 30;

    public TransactionalAttribute(
        IsolationLevel isolationLevel = IsolationLevel.ReadCommitted,
        int timeoutSeconds = 30)
    {
        IsolationLevel = isolationLevel;
        TimeoutSeconds = timeoutSeconds;
    }
}
```

## Behavior Registration

### Registering Individual Behaviors

```csharp
// In Program.cs or component registration
public void RegisterBehaviors(IServiceCollection services)
{
    services.AddSingleton<IPipelineBehavior, LoggingBehavior>();
    services.AddSingleton<IPipelineBehavior, ValidationBehavior>();
    services.AddSingleton<IPipelineBehavior, AuthorizationBehavior>();
    services.AddSingleton<IPipelineBehavior, CachingBehavior>();
    services.AddSingleton<IPipelineBehavior, MetricsBehavior>();
    services.AddSingleton<IPipelineBehavior, TransactionBehavior>();
}
```

### Component-Based Registration

```csharp
public class SecurityComponent : IPluggableComponent
{
    public IEnumerable<IBehaviorContribution> ContributeBehaviors()
    {
        yield return new BehaviorContribution<AuthenticationBehavior>
        {
            Phase = PipelinePhase.PreProcessing,
            Priority = 1000, // High priority - run early
            Order = ExecutionOrder.Early
        };

        yield return new BehaviorContribution<AuthorizationBehavior>
        {
            Phase = PipelinePhase.PreProcessing,
            Priority = 900, // After authentication
            Order = ExecutionOrder.Early
        };

        yield return new BehaviorContribution<AuditBehavior>
        {
            Phase = PipelinePhase.PostProcessing,
            Priority = 100, // Low priority - run late
            Order = ExecutionOrder.Late
        };
    }
}
```

### Conditional Behavior Registration

```csharp
public class ConditionalBehavior : IPipelineBehavior
{
    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Only apply to specific request types
        if (ShouldApplyBehavior<TRequest>())
        {
            // Apply special processing
            return await ProcessWithSpecialLogic(request, next, cancellationToken);
        }

        // Skip this behavior
        return await next();
    }

    private bool ShouldApplyBehavior<TRequest>()
    {
        // Check for specific attributes, interfaces, or naming conventions
        return typeof(TRequest).HasCustomAttribute<SpecialProcessingAttribute>() ||
               typeof(TRequest).Name.EndsWith("SpecialCommand");
    }

    private async Task<TResponse> ProcessWithSpecialLogic<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        // Special processing logic
        var response = await next();
        // Post-processing
        return response;
    }
}
```

## Advanced Pipeline Patterns

### Retry Behavior

```csharp
public class RetryBehavior : IPipelineBehavior
{
    private readonly ILogger<RetryBehavior> _logger;

    public RetryBehavior(ILogger<RetryBehavior> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var retryAttribute = typeof(TRequest).GetCustomAttribute<RetryPolicyAttribute>();
        if (retryAttribute == null)
        {
            return await next();
        }

        var maxAttempts = retryAttribute.MaxAttempts;
        var delay = TimeSpan.FromMilliseconds(retryAttribute.DelayMilliseconds);

        for (int attempt = 1; attempt <= maxAttempts; attempt++)
        {
            try
            {
                return await next();
            }
            catch (Exception ex) when (ShouldRetry(ex, attempt, maxAttempts))
            {
                _logger.LogWarning(ex,
                    "Attempt {Attempt}/{MaxAttempts} failed for {RequestType}, retrying in {Delay}ms",
                    attempt, maxAttempts, typeof(TRequest).Name, delay.TotalMilliseconds);

                if (attempt < maxAttempts)
                {
                    await Task.Delay(delay, cancellationToken);
                    delay = TimeSpan.FromMilliseconds(delay.TotalMilliseconds * retryAttribute.BackoffMultiplier);
                }
            }
        }

        // This shouldn't be reached, but just in case
        return await next();
    }

    private bool ShouldRetry(Exception exception, int attempt, int maxAttempts)
    {
        // Don't retry on last attempt
        if (attempt >= maxAttempts)
            return false;

        // Only retry transient exceptions
        return exception is TimeoutException ||
               exception is HttpRequestException ||
               exception is SocketException ||
               (exception is SqlException sqlEx && IsTransientSqlError(sqlEx));
    }

    private bool IsTransientSqlError(SqlException sqlException)
    {
        // Common transient SQL error codes
        var transientErrorCodes = new[] { 2, 53, 64, 233, 10053, 10054, 10060, 40197, 40501, 40613 };
        return transientErrorCodes.Contains(sqlException.Number);
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class RetryPolicyAttribute : Attribute
{
    public int MaxAttempts { get; set; } = 3;
    public int DelayMilliseconds { get; set; } = 1000;
    public double BackoffMultiplier { get; set; } = 2.0;

    public RetryPolicyAttribute(int maxAttempts = 3, int delayMilliseconds = 1000, double backoffMultiplier = 2.0)
    {
        MaxAttempts = maxAttempts;
        DelayMilliseconds = delayMilliseconds;
        BackoffMultiplier = backoffMultiplier;
    }
}
```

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
        var circuitBreaker = _circuitBreakerService.GetCircuitBreaker(circuitBreakerName);

        return await circuitBreaker.ExecuteAsync(async () =>
        {
            _logger.LogDebug("Executing {RequestType} through circuit breaker {CircuitBreakerName}",
                typeof(TRequest).Name, circuitBreakerName);

            return await next();
        });
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class CircuitBreakerAttribute : Attribute
{
    public string? Name { get; set; }
    public int FailureThreshold { get; set; } = 5;
    public TimeSpan OpenTimeout { get; set; } = TimeSpan.FromMinutes(1);

    public CircuitBreakerAttribute(string? name = null, int failureThreshold = 5, int openTimeoutSeconds = 60)
    {
        Name = name;
        FailureThreshold = failureThreshold;
        OpenTimeout = TimeSpan.FromSeconds(openTimeoutSeconds);
    }
}
```

### Rate Limiting Behavior

```csharp
public class RateLimitingBehavior : IPipelineBehavior
{
    private readonly IRateLimitService _rateLimitService;
    private readonly ISecurityContext _securityContext;
    private readonly ILogger<RateLimitingBehavior> _logger;

    public RateLimitingBehavior(
        IRateLimitService rateLimitService,
        ISecurityContext securityContext,
        ILogger<RateLimitingBehavior> logger)
    {
        _rateLimitService = rateLimitService;
        _securityContext = securityContext;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var rateLimitAttribute = typeof(TRequest).GetCustomAttribute<RateLimitAttribute>();
        if (rateLimitAttribute == null)
        {
            return await next();
        }

        var identifier = GetRateLimitIdentifier(rateLimitAttribute);
        var key = $"{typeof(TRequest).Name}:{identifier}";

        var isAllowed = await _rateLimitService.IsAllowedAsync(
            key,
            rateLimitAttribute.MaxRequests,
            TimeSpan.FromSeconds(rateLimitAttribute.WindowSeconds),
            cancellationToken);

        if (!isAllowed)
        {
            _logger.LogWarning("Rate limit exceeded for {RequestType} by {Identifier}",
                typeof(TRequest).Name, identifier);

            throw new RateLimitExceededException(
                $"Rate limit exceeded for {typeof(TRequest).Name}. " +
                $"Maximum {rateLimitAttribute.MaxRequests} requests per {rateLimitAttribute.WindowSeconds} seconds.");
        }

        return await next();
    }

    private string GetRateLimitIdentifier(RateLimitAttribute attribute)
    {
        return attribute.Scope switch
        {
            RateLimitScope.User => _securityContext.CurrentUser?.Identity?.Name ?? "anonymous",
            RateLimitScope.IpAddress => _securityContext.IpAddress ?? "unknown",
            RateLimitScope.Global => "global",
            _ => "unknown"
        };
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class RateLimitAttribute : Attribute
{
    public int MaxRequests { get; set; }
    public int WindowSeconds { get; set; }
    public RateLimitScope Scope { get; set; } = RateLimitScope.User;

    public RateLimitAttribute(int maxRequests, int windowSeconds, RateLimitScope scope = RateLimitScope.User)
    {
        MaxRequests = maxRequests;
        WindowSeconds = windowSeconds;
        Scope = scope;
    }
}

public enum RateLimitScope
{
    User,
    IpAddress,
    Global
}
```

## Pipeline Configuration

### Configuration via YAML

```yaml
conduit:
  pipeline:
    behaviors:
      - type: "LoggingBehavior"
        phase: "PreProcessing"
        priority: 50
        enabled: true
        settings:
          logLevel: "Information"
          includeRequestData: false
          includeResponseData: false

      - type: "ValidationBehavior"
        phase: "PreProcessing"
        priority: 100
        enabled: true

      - type: "AuthorizationBehavior"
        phase: "PreProcessing"
        priority: 90
        enabled: true

      - type: "CachingBehavior"
        phase: "PreProcessing"
        priority: 80
        enabled: true
        settings:
          defaultCacheDuration: 300
          maxCacheSize: 1000

      - type: "MetricsBehavior"
        phase: "PostProcessing"
        priority: 10
        enabled: true
```

### Programmatic Configuration

```csharp
public void ConfigurePipeline(IServiceCollection services, IConfiguration configuration)
{
    services.AddConduitPipeline(options =>
    {
        // Global pipeline settings
        options.EnableDiagnostics = true;
        options.MaxPipelineDepth = 50;
        options.DefaultTimeout = TimeSpan.FromSeconds(30);

        // Register behaviors in order
        options.AddBehavior<LoggingBehavior>(PipelinePhase.PreProcessing, priority: 50);
        options.AddBehavior<ValidationBehavior>(PipelinePhase.PreProcessing, priority: 100);
        options.AddBehavior<AuthorizationBehavior>(PipelinePhase.PreProcessing, priority: 90);
        options.AddBehavior<CachingBehavior>(PipelinePhase.PreProcessing, priority: 80);
        options.AddBehavior<MetricsBehavior>(PipelinePhase.PostProcessing, priority: 10);

        // Conditional registration
        if (configuration.GetValue<bool>("Features:EnableRetry"))
        {
            options.AddBehavior<RetryBehavior>(PipelinePhase.PreProcessing, priority: 70);
        }

        if (configuration.GetValue<bool>("Features:EnableCircuitBreaker"))
        {
            options.AddBehavior<CircuitBreakerBehavior>(PipelinePhase.PreProcessing, priority: 60);
        }
    });
}
```

## Testing Pipeline Behaviors

### Unit Testing Behaviors

```csharp
[Test]
public async Task LoggingBehavior_LogsRequestAndResponse()
{
    // Arrange
    var logger = new Mock<ILogger<LoggingBehavior>>();
    var behavior = new LoggingBehavior(logger.Object);

    var request = new TestCommand { Name = "Test" };
    var expectedResponse = new TestResponse { Success = true };

    var nextCalled = false;
    var next = new RequestHandlerDelegate<TestResponse>(() =>
    {
        nextCalled = true;
        return Task.FromResult(expectedResponse);
    });

    // Act
    var result = await behavior.HandleAsync(request, next);

    // Assert
    Assert.That(result, Is.EqualTo(expectedResponse));
    Assert.That(nextCalled, Is.True);

    logger.Verify(
        x => x.Log(
            LogLevel.Information,
            It.IsAny<EventId>(),
            It.Is<It.IsAnyType>((v, t) => v.ToString()!.Contains("Starting request")),
            It.IsAny<Exception>(),
            It.IsAny<Func<It.IsAnyType, Exception?, string>>()),
        Times.Once);

    logger.Verify(
        x => x.Log(
            LogLevel.Information,
            It.IsAny<EventId>(),
            It.Is<It.IsAnyType>((v, t) => v.ToString()!.Contains("Completed request")),
            It.IsAny<Exception>(),
            It.IsAny<Func<It.IsAnyType, Exception?, string>>()),
        Times.Once);
}

[Test]
public async Task ValidationBehavior_ThrowsExceptionOnInvalidRequest()
{
    // Arrange
    var serviceProvider = new Mock<IServiceProvider>();
    var validator = new Mock<IValidator<TestCommand>>();
    var logger = new Mock<ILogger<ValidationBehavior>>();

    serviceProvider.Setup(sp => sp.GetService(typeof(IValidator<TestCommand>)))
        .Returns(validator.Object);

    var validationFailures = new List<ValidationFailure>
    {
        new ValidationFailure("Name", "Name is required")
    };

    validator.Setup(v => v.ValidateAsync(It.IsAny<ValidationContext<TestCommand>>(), It.IsAny<CancellationToken>()))
        .ReturnsAsync(new ValidationResult(validationFailures));

    var behavior = new ValidationBehavior(serviceProvider.Object, logger.Object);
    var request = new TestCommand { Name = "" }; // Invalid

    var next = new RequestHandlerDelegate<TestResponse>(() =>
        Task.FromResult(new TestResponse()));

    // Act & Assert
    var exception = await Assert.ThrowsAsync<ValidationException>(
        () => behavior.HandleAsync(request, next));

    Assert.That(exception.Errors.Count(), Is.EqualTo(1));
    Assert.That(exception.Errors.First().ErrorMessage, Is.EqualTo("Name is required"));
}
```

### Integration Testing Pipeline

```csharp
[Test]
public async Task Pipeline_ExecutesBehaviorsInCorrectOrder()
{
    // Arrange
    var services = new ServiceCollection();
    var executionOrder = new List<string>();

    // Register test behaviors that track execution order
    services.AddSingleton<IPipelineBehavior>(new OrderTrackingBehavior("First", executionOrder));
    services.AddSingleton<IPipelineBehavior>(new OrderTrackingBehavior("Second", executionOrder));
    services.AddSingleton<IPipelineBehavior>(new OrderTrackingBehavior("Third", executionOrder));

    services.AddConduitPipeline();

    var serviceProvider = services.BuildServiceProvider();
    var messageBus = serviceProvider.GetRequiredService<IMessageBus>();

    // Register test handler
    var handler = new TestCommandHandler();
    services.AddSingleton<ICommandHandler<TestCommand, TestResponse>>(handler);

    // Act
    var command = new TestCommand { Name = "Test" };
    var result = await messageBus.SendAsync(command);

    // Assert
    Assert.That(executionOrder, Is.EqualTo(new[] { "First", "Second", "Third", "Handler", "Third", "Second", "First" }));
}

public class OrderTrackingBehavior : IPipelineBehavior
{
    private readonly string _name;
    private readonly List<string> _executionOrder;

    public OrderTrackingBehavior(string name, List<string> executionOrder)
    {
        _name = name;
        _executionOrder = executionOrder;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        _executionOrder.Add(_name);
        var response = await next();
        _executionOrder.Add(_name);
        return response;
    }
}
```

## Performance Considerations

### Optimization Strategies
- **Behavior Ordering** - Order behaviors by execution cost (cheap behaviors first)
- **Conditional Execution** - Skip behaviors that don't apply to current request
- **Async Patterns** - Use async/await properly to avoid blocking
- **Resource Pooling** - Pool expensive resources like database connections

### Monitoring Pipeline Performance
- **Execution Time** - Monitor total pipeline execution time
- **Behavior Performance** - Track individual behavior execution times
- **Memory Usage** - Monitor memory allocation patterns
- **Exception Rates** - Track behavior failure rates

## Best Practices

### Behavior Design
- **Single Responsibility** - Each behavior should have one clear purpose
- **Stateless** - Behaviors should not maintain state between requests
- **Exception Handling** - Handle exceptions appropriately for the behavior's purpose
- **Resource Management** - Properly dispose of resources

### Performance
- **Minimize Allocations** - Avoid unnecessary object creation
- **Use Cancellation Tokens** - Respect cancellation throughout the pipeline
- **Async Best Practices** - Use ConfigureAwait(false) where appropriate
- **Efficient Serialization** - Use efficient serialization for caching/logging

### Testing
- **Unit Test Behaviors** - Test each behavior in isolation
- **Integration Test Pipeline** - Test complete pipeline execution
- **Performance Test** - Verify pipeline performance under load
- **Error Scenario Testing** - Test exception handling paths

## Next Steps

- **[Component System](Component-System)** - Learn how components contribute behaviors
- **[Security](Security)** - Understand authentication and authorization behaviors
- **[Resilience](Resilience)** - Explore retry, circuit breaker, and timeout patterns
- **[Metrics & Monitoring](Metrics-and-Monitoring)** - Set up observability for pipelines
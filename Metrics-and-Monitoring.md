# Metrics & Monitoring

The Conduit Framework provides comprehensive observability features including metrics collection, distributed tracing, structured logging, and health monitoring. These capabilities enable you to monitor application performance, troubleshoot issues, and maintain system reliability.

## Observability Architecture

### Observability Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
├─────────────────────────────────────────────────────────────┤
│                  Metrics Collection                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Prometheus  │ │ OpenTelemetry│ │   Custom   │           │
│  │  Metrics    │ │   Metrics   │ │  Counters   │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                Distributed Tracing                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │    Jaeger   │ │   Zipkin    │ │   Activity  │           │
│  │   Tracing   │ │   Tracing   │ │   Source    │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                Structured Logging                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │   Serilog   │ │     ELK     │ │    Seq      │           │
│  │   Logger    │ │    Stack    │ │   Logger    │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                  Health Monitoring                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │   Health    │ │   Readiness │ │  Liveness   │           │
│  │   Checks    │ │   Probes    │ │   Probes    │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

## Metrics Collection

### Core Metrics Service

```csharp
public interface IMetricsService
{
    void IncrementCounter(string name, double value = 1, params KeyValuePair<string, object?>[] tags);
    void RecordValue(string name, double value, params KeyValuePair<string, object?>[] tags);
    void RecordHistogram(string name, double value, params KeyValuePair<string, object?>[] tags);
    IDisposable StartTimer(string name, params KeyValuePair<string, object?>[] tags);
    void SetGauge(string name, double value, params KeyValuePair<string, object?>[] tags);
}

public class MetricsService : IMetricsService
{
    private readonly IMeterFactory _meterFactory;
    private readonly Meter _meter;
    private readonly ConcurrentDictionary<string, Counter<double>> _counters;
    private readonly ConcurrentDictionary<string, Histogram<double>> _histograms;
    private readonly ConcurrentDictionary<string, ObservableGauge<double>> _gauges;
    private readonly ILogger<MetricsService> _logger;

    public MetricsService(IMeterFactory meterFactory, ILogger<MetricsService> logger)
    {
        _meterFactory = meterFactory;
        _meter = meterFactory.Create("Conduit.Framework");
        _counters = new ConcurrentDictionary<string, Counter<double>>();
        _histograms = new ConcurrentDictionary<string, Histogram<double>>();
        _gauges = new ConcurrentDictionary<string, ObservableGauge<double>>();
        _logger = logger;
    }

    public void IncrementCounter(string name, double value = 1, params KeyValuePair<string, object?>[] tags)
    {
        try
        {
            var counter = _counters.GetOrAdd(name, _ => _meter.CreateCounter<double>(name));
            counter.Add(value, tags);

            _logger.LogTrace("Counter {MetricName} incremented by {Value}", name, value);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error incrementing counter {MetricName}", name);
        }
    }

    public void RecordValue(string name, double value, params KeyValuePair<string, object?>[] tags)
    {
        RecordHistogram(name, value, tags);
    }

    public void RecordHistogram(string name, double value, params KeyValuePair<string, object?>[] tags)
    {
        try
        {
            var histogram = _histograms.GetOrAdd(name, _ => _meter.CreateHistogram<double>(name));
            histogram.Record(value, tags);

            _logger.LogTrace("Histogram {MetricName} recorded value {Value}", name, value);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error recording histogram {MetricName}", name);
        }
    }

    public IDisposable StartTimer(string name, params KeyValuePair<string, object?>[] tags)
    {
        return new MetricTimer(name, this, tags);
    }

    public void SetGauge(string name, double value, params KeyValuePair<string, object?>[] tags)
    {
        try
        {
            // For gauges, we need to store the current value and create observable gauge
            var gauge = _gauges.GetOrAdd(name, _ =>
                _meter.CreateObservableGauge<double>(name, () => GetGaugeValue(name)));

            SetGaugeValue(name, value);

            _logger.LogTrace("Gauge {MetricName} set to {Value}", name, value);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error setting gauge {MetricName}", name);
        }
    }

    private readonly ConcurrentDictionary<string, double> _gaugeValues = new();

    private double GetGaugeValue(string name)
    {
        return _gaugeValues.GetValueOrDefault(name, 0);
    }

    private void SetGaugeValue(string name, double value)
    {
        _gaugeValues.AddOrUpdate(name, value, (_, _) => value);
    }

    private class MetricTimer : IDisposable
    {
        private readonly string _name;
        private readonly MetricsService _metricsService;
        private readonly KeyValuePair<string, object?>[] _tags;
        private readonly Stopwatch _stopwatch;
        private bool _disposed;

        public MetricTimer(string name, MetricsService metricsService, KeyValuePair<string, object?>[] tags)
        {
            _name = name;
            _metricsService = metricsService;
            _tags = tags;
            _stopwatch = Stopwatch.StartNew();
        }

        public void Dispose()
        {
            if (!_disposed)
            {
                _stopwatch.Stop();
                _metricsService.RecordHistogram($"{_name}_duration_ms", _stopwatch.Elapsed.TotalMilliseconds, _tags);
                _disposed = true;
            }
        }
    }
}
```

### Built-in Metrics

```csharp
public static class ConduitMetrics
{
    // Message processing metrics
    public const string MessagesProcessed = "conduit_messages_processed_total";
    public const string MessageProcessingDuration = "conduit_message_processing_duration_ms";
    public const string MessageProcessingErrors = "conduit_message_processing_errors_total";

    // Pipeline metrics
    public const string PipelineStagesExecuted = "conduit_pipeline_stages_executed_total";
    public const string PipelineDuration = "conduit_pipeline_duration_ms";
    public const string PipelineErrors = "conduit_pipeline_errors_total";

    // Component metrics
    public const string ComponentsLoaded = "conduit_components_loaded_total";
    public const string ComponentLoadDuration = "conduit_component_load_duration_ms";
    public const string ComponentErrors = "conduit_component_errors_total";

    // Transport metrics
    public const string TransportConnections = "conduit_transport_connections_total";
    public const string TransportMessages = "conduit_transport_messages_total";
    public const string TransportErrors = "conduit_transport_errors_total";

    // Security metrics
    public const string AuthenticationAttempts = "conduit_authentication_attempts_total";
    public const string AuthorizationChecks = "conduit_authorization_checks_total";
    public const string SecurityViolations = "conduit_security_violations_total";

    // Performance metrics
    public const string MemoryUsage = "conduit_memory_usage_bytes";
    public const string CpuUsage = "conduit_cpu_usage_percent";
    public const string ThreadCount = "conduit_thread_count";

    // Business metrics
    public const string ActiveUsers = "conduit_active_users";
    public const string DatabaseConnections = "conduit_database_connections";
    public const string CacheHitRate = "conduit_cache_hit_rate";
}

public class ConduitMetricsCollector : IHostedService
{
    private readonly IMetricsService _metricsService;
    private readonly ILogger<ConduitMetricsCollector> _logger;
    private readonly Timer _systemMetricsTimer;
    private readonly PerformanceCounter _cpuCounter;
    private readonly Process _currentProcess;

    public ConduitMetricsCollector(IMetricsService metricsService, ILogger<ConduitMetricsCollector> logger)
    {
        _metricsService = metricsService;
        _logger = logger;
        _currentProcess = Process.GetCurrentProcess();

        // Initialize performance counters
        if (OperatingSystem.IsWindows())
        {
            _cpuCounter = new PerformanceCounter("Processor", "% Processor Time", "_Total");
        }

        // Setup timer to collect system metrics every 30 seconds
        _systemMetricsTimer = new Timer(CollectSystemMetrics, null, TimeSpan.Zero, TimeSpan.FromSeconds(30));
    }

    public Task StartAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Conduit metrics collector started");
        return Task.CompletedTask;
    }

    public Task StopAsync(CancellationToken cancellationToken)
    {
        _systemMetricsTimer?.Dispose();
        _cpuCounter?.Dispose();
        _logger.LogInformation("Conduit metrics collector stopped");
        return Task.CompletedTask;
    }

    private void CollectSystemMetrics(object? state)
    {
        try
        {
            // Memory usage
            var memoryUsage = _currentProcess.WorkingSet64;
            _metricsService.SetGauge(ConduitMetrics.MemoryUsage, memoryUsage);

            // Thread count
            var threadCount = _currentProcess.Threads.Count;
            _metricsService.SetGauge(ConduitMetrics.ThreadCount, threadCount);

            // CPU usage (Windows only)
            if (OperatingSystem.IsWindows() && _cpuCounter != null)
            {
                var cpuUsage = _cpuCounter.NextValue();
                _metricsService.SetGauge(ConduitMetrics.CpuUsage, cpuUsage);
            }

            // GC metrics
            var gen0Collections = GC.CollectionCount(0);
            var gen1Collections = GC.CollectionCount(1);
            var gen2Collections = GC.CollectionCount(2);

            _metricsService.SetGauge("conduit_gc_collections_gen0", gen0Collections);
            _metricsService.SetGauge("conduit_gc_collections_gen1", gen1Collections);
            _metricsService.SetGauge("conduit_gc_collections_gen2", gen2Collections);

            var totalMemory = GC.GetTotalMemory(false);
            _metricsService.SetGauge("conduit_gc_memory_bytes", totalMemory);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error collecting system metrics");
        }
    }

    public void Dispose()
    {
        _systemMetricsTimer?.Dispose();
        _cpuCounter?.Dispose();
        _currentProcess?.Dispose();
    }
}
```

### Metrics Pipeline Behavior

```csharp
public class MetricsBehavior : IPipelineBehavior
{
    private readonly IMetricsService _metricsService;
    private readonly ILogger<MetricsBehavior> _logger;

    public MetricsBehavior(IMetricsService metricsService, ILogger<MetricsBehavior> logger)
    {
        _metricsService = metricsService;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var requestType = typeof(TRequest).Name;
        var responseType = typeof(TResponse).Name;
        var messageKind = GetMessageKind<TRequest>();

        var tags = new KeyValuePair<string, object?>[]
        {
            new("request_type", requestType),
            new("response_type", responseType),
            new("message_kind", messageKind)
        };

        // Increment message processing counter
        _metricsService.IncrementCounter(ConduitMetrics.MessagesProcessed, 1, tags);

        using var timer = _metricsService.StartTimer(ConduitMetrics.MessageProcessingDuration, tags);

        try
        {
            var response = await next();

            // Record successful processing
            var successTags = tags.Concat(new[] { new KeyValuePair<string, object?>("status", "success") }).ToArray();
            _metricsService.IncrementCounter(ConduitMetrics.MessagesProcessed, 1, successTags);

            return response;
        }
        catch (Exception ex)
        {
            // Record error
            var errorTags = tags.Concat(new[]
            {
                new KeyValuePair<string, object?>("status", "error"),
                new KeyValuePair<string, object?>("error_type", ex.GetType().Name)
            }).ToArray();

            _metricsService.IncrementCounter(ConduitMetrics.MessageProcessingErrors, 1, errorTags);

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

## Distributed Tracing

### Activity Source Configuration

```csharp
public static class ConduitActivitySource
{
    public static readonly ActivitySource Instance = new("Conduit.Framework");

    public const string MessageProcessing = "message.processing";
    public const string ComponentLoading = "component.loading";
    public const string TransportOperation = "transport.operation";
    public const string DatabaseOperation = "database.operation";
    public const string CacheOperation = "cache.operation";
}

public class TracingBehavior : IPipelineBehavior
{
    private readonly ILogger<TracingBehavior> _logger;

    public TracingBehavior(ILogger<TracingBehavior> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        using var activity = ConduitActivitySource.Instance.StartActivity(ConduitActivitySource.MessageProcessing);

        if (activity != null)
        {
            // Set activity tags
            activity.SetTag("request.type", typeof(TRequest).Name);
            activity.SetTag("response.type", typeof(TResponse).Name);
            activity.SetTag("message.kind", GetMessageKind<TRequest>());

            // Add request data if small enough
            if (request != null)
            {
                var requestJson = JsonSerializer.Serialize(request);
                if (requestJson.Length < 1000) // Don't log large payloads
                {
                    activity.SetTag("request.data", requestJson);
                }
            }

            // Add correlation ID if available
            if (Activity.Current?.Id != null)
            {
                activity.SetTag("correlation.id", Activity.Current.Id);
            }
        }

        try
        {
            var response = await next();

            activity?.SetTag("status", "success");
            activity?.SetStatus(ActivityStatusCode.Ok);

            return response;
        }
        catch (Exception ex)
        {
            activity?.SetTag("status", "error");
            activity?.SetTag("error.type", ex.GetType().Name);
            activity?.SetTag("error.message", ex.Message);
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);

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

### Custom Tracing

```csharp
public static class TracingExtensions
{
    public static Activity? StartDatabaseActivity(this ActivitySource source, string operation, string table)
    {
        var activity = source.StartActivity(ConduitActivitySource.DatabaseOperation);
        activity?.SetTag("db.operation", operation);
        activity?.SetTag("db.table", table);
        activity?.SetTag("db.system", "postgresql");
        return activity;
    }

    public static Activity? StartCacheActivity(this ActivitySource source, string operation, string key)
    {
        var activity = source.StartActivity(ConduitActivitySource.CacheOperation);
        activity?.SetTag("cache.operation", operation);
        activity?.SetTag("cache.key", key);
        return activity;
    }

    public static Activity? StartTransportActivity(this ActivitySource source, string transport, string operation)
    {
        var activity = source.StartActivity(ConduitActivitySource.TransportOperation);
        activity?.SetTag("transport.type", transport);
        activity?.SetTag("transport.operation", operation);
        return activity;
    }

    public static void RecordException(this Activity? activity, Exception exception)
    {
        if (activity != null)
        {
            activity.SetTag("exception.type", exception.GetType().FullName);
            activity.SetTag("exception.message", exception.Message);
            activity.SetTag("exception.stacktrace", exception.StackTrace);
            activity.SetStatus(ActivityStatusCode.Error, exception.Message);
        }
    }
}

// Usage in repository
public class TracedUserRepository : IUserRepository
{
    private readonly IUserRepository _inner;
    private readonly ILogger<TracedUserRepository> _logger;

    public TracedUserRepository(IUserRepository inner, ILogger<TracedUserRepository> logger)
    {
        _inner = inner;
        _logger = logger;
    }

    public async Task<User?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        using var activity = ConduitActivitySource.Instance.StartDatabaseActivity("SELECT", "Users");
        activity?.SetTag("user.id", id.ToString());

        try
        {
            var result = await _inner.GetByIdAsync(id, cancellationToken);
            activity?.SetTag("result.found", result != null);
            return result;
        }
        catch (Exception ex)
        {
            activity?.RecordException(ex);
            throw;
        }
    }

    // Implement other methods similarly...
}
```

## Structured Logging

### Logging Configuration

```csharp
public static class LoggingConfiguration
{
    public static IServiceCollection AddConduitLogging(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        Log.Logger = new LoggerConfiguration()
            .ReadFrom.Configuration(configuration)
            .Enrich.WithProperty("Application", "Conduit")
            .Enrich.WithProperty("Environment", Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT"))
            .Enrich.WithMachineName()
            .Enrich.WithThreadId()
            .Enrich.WithCorrelationId()
            .WriteTo.Console(
                outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {SourceContext}: {Message:lj} {Properties:j}{NewLine}{Exception}")
            .WriteTo.File(
                path: "logs/conduit-.log",
                rollingInterval: RollingInterval.Day,
                retainedFileCountLimit: 30,
                outputTemplate: "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {SourceContext}: {Message:lj} {Properties:j}{NewLine}{Exception}")
            .WriteTo.Seq(
                serverUrl: configuration.GetConnectionString("Seq") ?? "http://localhost:5341")
            .CreateLogger();

        services.AddLogging(builder => builder.AddSerilog());

        return services;
    }
}

public class CorrelationIdEnricher : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var correlationId = Activity.Current?.Id ?? Guid.NewGuid().ToString();
        logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("CorrelationId", correlationId));
    }
}

public static class LogEnrichmentExtensions
{
    public static LoggerConfiguration WithCorrelationId(this LoggerEnrichmentConfiguration enrichmentConfiguration)
    {
        return enrichmentConfiguration.With<CorrelationIdEnricher>();
    }
}
```

### Structured Logging Behavior

```csharp
public class StructuredLoggingBehavior : IPipelineBehavior
{
    private readonly ILogger<StructuredLoggingBehavior> _logger;

    public StructuredLoggingBehavior(ILogger<StructuredLoggingBehavior> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var requestType = typeof(TRequest).Name;
        var correlationId = Activity.Current?.Id ?? Guid.NewGuid().ToString();

        using var scope = _logger.BeginScope(new Dictionary<string, object>
        {
            ["CorrelationId"] = correlationId,
            ["RequestType"] = requestType,
            ["MessageKind"] = GetMessageKind<TRequest>()
        });

        var stopwatch = Stopwatch.StartNew();

        _logger.LogInformation("Processing {RequestType} started", requestType);

        try
        {
            var response = await next();

            stopwatch.Stop();

            _logger.LogInformation(
                "Processing {RequestType} completed successfully in {ElapsedMs}ms",
                requestType,
                stopwatch.ElapsedMilliseconds);

            return response;
        }
        catch (Exception ex)
        {
            stopwatch.Stop();

            _logger.LogError(ex,
                "Processing {RequestType} failed after {ElapsedMs}ms: {ErrorMessage}",
                requestType,
                stopwatch.ElapsedMilliseconds,
                ex.Message);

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

## Health Monitoring

### Health Check System

```csharp
public interface IHealthCheckService
{
    Task<HealthReport> CheckHealthAsync(CancellationToken cancellationToken = default);
    Task<HealthReport> CheckHealthAsync(string tag, CancellationToken cancellationToken = default);
    void RegisterCheck(string name, IHealthCheck healthCheck, string[] tags = null);
}

public class HealthCheckService : IHealthCheckService
{
    private readonly ConcurrentDictionary<string, HealthCheckRegistration> _checks;
    private readonly ILogger<HealthCheckService> _logger;

    public HealthCheckService(ILogger<HealthCheckService> logger)
    {
        _checks = new ConcurrentDictionary<string, HealthCheckRegistration>();
        _logger = logger;
    }

    public async Task<HealthReport> CheckHealthAsync(CancellationToken cancellationToken = default)
    {
        return await CheckHealthAsync(null, cancellationToken);
    }

    public async Task<HealthReport> CheckHealthAsync(string tag, CancellationToken cancellationToken = default)
    {
        var checksToRun = _checks.Values
            .Where(reg => string.IsNullOrEmpty(tag) || reg.Tags.Contains(tag))
            .ToList();

        var results = new Dictionary<string, HealthCheckResult>();
        var overallStatus = HealthStatus.Healthy;

        var tasks = checksToRun.Select(async registration =>
        {
            try
            {
                var result = await registration.HealthCheck.CheckHealthAsync(cancellationToken);

                lock (results)
                {
                    results[registration.Name] = result;

                    if (result.Status == HealthStatus.Unhealthy)
                        overallStatus = HealthStatus.Unhealthy;
                    else if (result.Status == HealthStatus.Degraded && overallStatus != HealthStatus.Unhealthy)
                        overallStatus = HealthStatus.Degraded;
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Health check {HealthCheckName} failed", registration.Name);

                lock (results)
                {
                    results[registration.Name] = HealthCheckResult.Unhealthy($"Health check failed: {ex.Message}", ex);
                    overallStatus = HealthStatus.Unhealthy;
                }
            }
        });

        await Task.WhenAll(tasks);

        return new HealthReport(overallStatus, results);
    }

    public void RegisterCheck(string name, IHealthCheck healthCheck, string[] tags = null)
    {
        _checks[name] = new HealthCheckRegistration(name, healthCheck, tags ?? Array.Empty<string>());
    }

    private class HealthCheckRegistration
    {
        public string Name { get; }
        public IHealthCheck HealthCheck { get; }
        public string[] Tags { get; }

        public HealthCheckRegistration(string name, IHealthCheck healthCheck, string[] tags)
        {
            Name = name;
            HealthCheck = healthCheck;
            Tags = tags;
        }
    }
}

public class HealthReport
{
    public HealthStatus Status { get; }
    public IReadOnlyDictionary<string, HealthCheckResult> Entries { get; }
    public TimeSpan TotalDuration { get; }

    public HealthReport(HealthStatus status, IReadOnlyDictionary<string, HealthCheckResult> entries)
    {
        Status = status;
        Entries = entries;
        TotalDuration = TimeSpan.FromMilliseconds(entries.Values.Sum(e => e.Duration?.TotalMilliseconds ?? 0));
    }
}
```

### Built-in Health Checks

```csharp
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
        var stopwatch = Stopwatch.StartNew();

        try
        {
            await using var connection = _connection;
            await connection.OpenAsync(cancellationToken);

            using var command = connection.CreateCommand();
            command.CommandText = "SELECT 1";
            command.CommandTimeout = 5;

            await command.ExecuteScalarAsync(cancellationToken);

            stopwatch.Stop();

            return HealthCheckResult.Healthy(
                $"Database connection successful in {stopwatch.ElapsedMilliseconds}ms",
                new Dictionary<string, object>
                {
                    ["ResponseTime"] = stopwatch.ElapsedMilliseconds,
                    ["Database"] = connection.Database
                });
        }
        catch (Exception ex)
        {
            stopwatch.Stop();

            return HealthCheckResult.Unhealthy(
                $"Database connection failed: {ex.Message}",
                ex,
                new Dictionary<string, object>
                {
                    ["ResponseTime"] = stopwatch.ElapsedMilliseconds,
                    ["ErrorType"] = ex.GetType().Name
                });
        }
    }
}

public class MemoryHealthCheck : IHealthCheck
{
    private readonly long _thresholdBytes;
    private readonly ILogger<MemoryHealthCheck> _logger;

    public string Name => "Memory";

    public MemoryHealthCheck(long thresholdBytes, ILogger<MemoryHealthCheck> logger)
    {
        _thresholdBytes = thresholdBytes;
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(CancellationToken cancellationToken = default)
    {
        var process = Process.GetCurrentProcess();
        var workingSet = process.WorkingSet64;
        var privateMemory = process.PrivateMemorySize64;

        var data = new Dictionary<string, object>
        {
            ["WorkingSet"] = workingSet,
            ["PrivateMemory"] = privateMemory,
            ["Threshold"] = _thresholdBytes
        };

        if (workingSet > _thresholdBytes)
        {
            return HealthCheckResult.Degraded(
                $"Memory usage ({workingSet:N0} bytes) exceeds threshold ({_thresholdBytes:N0} bytes)",
                data);
        }

        return HealthCheckResult.Healthy(
            $"Memory usage is normal ({workingSet:N0} bytes)",
            data);
    }
}

public class ComponentHealthCheck : IHealthCheck
{
    private readonly IComponentRegistry _componentRegistry;
    private readonly ILogger<ComponentHealthCheck> _logger;

    public string Name => "Components";

    public ComponentHealthCheck(IComponentRegistry componentRegistry, ILogger<ComponentHealthCheck> logger)
    {
        _componentRegistry = componentRegistry;
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            var components = _componentRegistry.GetAllComponents();
            var totalComponents = components.Count();
            var loadedComponents = components.Count(c => c.State == ComponentState.Loaded);
            var failedComponents = components.Count(c => c.State == ComponentState.Failed);

            var data = new Dictionary<string, object>
            {
                ["TotalComponents"] = totalComponents,
                ["LoadedComponents"] = loadedComponents,
                ["FailedComponents"] = failedComponents
            };

            if (failedComponents > 0)
            {
                return HealthCheckResult.Degraded(
                    $"{failedComponents} of {totalComponents} components failed to load",
                    data);
            }

            return HealthCheckResult.Healthy(
                $"All {totalComponents} components loaded successfully",
                data);
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy(
                $"Component health check failed: {ex.Message}",
                ex);
        }
    }
}
```

## Dashboards and Visualization

### Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'conduit'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
    scrape_interval: 15s
```

### Grafana Dashboard Configuration

```json
{
  "dashboard": {
    "title": "Conduit Framework Metrics",
    "panels": [
      {
        "title": "Message Processing Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(conduit_messages_processed_total[5m])",
            "legendFormat": "{{message_kind}} - {{status}}"
          }
        ]
      },
      {
        "title": "Message Processing Duration",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(conduit_message_processing_duration_ms_bucket[5m])) by (message_kind)",
            "legendFormat": "95th percentile - {{message_kind}}"
          },
          {
            "expr": "histogram_quantile(0.50, rate(conduit_message_processing_duration_ms_bucket[5m])) by (message_kind)",
            "legendFormat": "50th percentile - {{message_kind}}"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(conduit_message_processing_errors_total[5m])",
            "legendFormat": "{{error_type}}"
          }
        ]
      },
      {
        "title": "System Resources",
        "type": "graph",
        "targets": [
          {
            "expr": "conduit_memory_usage_bytes",
            "legendFormat": "Memory Usage"
          },
          {
            "expr": "conduit_cpu_usage_percent",
            "legendFormat": "CPU Usage %"
          }
        ]
      }
    ]
  }
}
```

## Configuration

### Observability Configuration

```yaml
conduit:
  observability:
    metrics:
      enabled: true
      endpoint: "/metrics"
      includeSystemMetrics: true
      collectInterval: 30

    tracing:
      enabled: true
      serviceName: "conduit-app"
      serviceVersion: "1.0.0"
      jaeger:
        endpoint: "http://localhost:14268/api/traces"
      otlp:
        endpoint: "http://localhost:4317"

    logging:
      level: "Information"
      structured: true
      console:
        enabled: true
        includeScopes: true
      file:
        enabled: true
        path: "logs/conduit-.log"
        rollingInterval: "Day"
        retainedFileCountLimit: 30
      seq:
        enabled: true
        serverUrl: "http://localhost:5341"
        apiKey: "${SEQ_API_KEY}"

    healthChecks:
      enabled: true
      endpoint: "/health"
      detailed: true
      tags:
        - "database"
        - "external"
        - "cache"
      checks:
        database:
          enabled: true
          timeout: 5
        memory:
          enabled: true
          thresholdMB: 1024
        components:
          enabled: true
```

## Best Practices

### Metrics Design
- **Consistent Naming** - Use consistent metric naming conventions
- **Appropriate Labels** - Add meaningful labels but avoid high cardinality
- **Business Metrics** - Include business-relevant metrics alongside technical ones
- **Rate vs Count** - Use rate metrics for monitoring trends

### Logging Best Practices
- **Structured Logging** - Use structured logging with consistent fields
- **Log Levels** - Use appropriate log levels (Debug, Info, Warning, Error)
- **Correlation IDs** - Include correlation IDs for request tracing
- **Sensitive Data** - Never log sensitive information

### Tracing Guidelines
- **Span Naming** - Use descriptive span names with consistent conventions
- **Span Tags** - Add relevant tags for filtering and analysis
- **Error Recording** - Always record exceptions and errors in spans
- **Sampling** - Use appropriate sampling rates for production

### Health Checks
- **Meaningful Checks** - Create health checks that reflect actual system health
- **Fast Execution** - Keep health checks fast (< 5 seconds)
- **Dependency Checks** - Check critical dependencies
- **Graceful Degradation** - Use degraded status for non-critical issues

## Alerting

### Alert Rules

```yaml
groups:
  - name: conduit.rules
    rules:
      - alert: HighErrorRate
        expr: rate(conduit_message_processing_errors_total[5m]) > 0.1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} errors per second"

      - alert: HighMemoryUsage
        expr: conduit_memory_usage_bytes > 1073741824
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanizeBytes }}"

      - alert: ComponentFailure
        expr: conduit_component_errors_total > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Component failure detected"
          description: "{{ $value }} components have failed"
```

## Next Steps

- **[Security](Security)** - Monitor security metrics and events
- **[Resilience](Resilience)** - Monitor resilience pattern effectiveness
- **[Performance Tuning](Performance-Tuning)** - Use metrics for performance optimization
- **[Deployment](Deployment)** - Set up monitoring in production environments
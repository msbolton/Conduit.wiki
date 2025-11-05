# Configuration System

Conduit provides a comprehensive YAML-based configuration system that allows you to configure all aspects of your application through declarative configuration files.

## Quick Start

The simplest way to get started is with a minimal configuration:

```yaml
# conduit.yaml
ApplicationName: "My Conduit Application"
Version: "1.0.0"
Environment: "Development"

Logging:
  LogLevel: "Information"
  EnableConsoleLogging: true

Gateway:
  Enabled: true
  Host: "localhost"
  Port: 8080

Transports:
  Http:
    Enabled: true
    BaseUrl: "http://localhost:8080"
```

## Loading Configuration

### Basic Usage

```csharp
using Conduit.Configuration;

var loader = new YamlConfigurationLoader();
var config = await loader.LoadFromFileAsync("conduit.yaml");
```

### Environment-Specific Configuration

```csharp
// Loads base config + environment overrides
var config = await loader.LoadWithEnvironmentAsync(
    "conduit-base.yaml",
    "Production",
    "conduit-base.production.yaml"  // Optional explicit override
);
```

### Multiple File Merging

```csharp
// Files are merged in order, later files override earlier ones
var config = await loader.LoadFromMultipleFilesAsync(
    "conduit-base.yaml",
    "conduit-secrets.yaml",
    "conduit-overrides.yaml"
);
```

### Default Configuration Generation

```csharp
// Creates a complete template with all default values
var defaultConfig = await loader.CreateDefaultConfigurationAsync(
    "conduit-default.yaml",
    "My Application"
);
```

## Configuration Sections

### Application Information

```yaml
ApplicationName: "My Conduit App"
Version: "1.0.0"
Environment: "Development"  # Development, Staging, Production
```

### Gateway Configuration

Network gateway with load balancing, rate limiting, and circuit breaker:

```yaml
Gateway:
  Enabled: true
  Host: "0.0.0.0"
  Port: 8080
  MaxConcurrentConnections: 1000

  # Load Balancing
  LoadBalancingStrategy: "RoundRobin"  # RoundRobin, LeastConnections, Random, WeightedRoundRobin, IpHash

  # Rate Limiting
  EnableRateLimiting: true
  RequestsPerSecond: 1000
  BurstCapacity: 2000

  # Circuit Breaker
  EnableCircuitBreaker: true
  CircuitBreakerFailureThreshold: 5
  CircuitBreakerRecoveryInterval: 30000
```

### Transport Configurations

Multiple transport protocols supported:

```yaml
Transports:
  Http:
    Enabled: true
    BaseUrl: "http://localhost:8080"
    Timeout: 30000
    MaxRetries: 3

  Tcp:
    Enabled: true
    Host: "localhost"
    Port: 9090
    EnableSsl: false

  ActiveMq:
    Enabled: false
    BrokerUrl: "tcp://localhost:61616"
    Username: "admin"
    Password: "admin"

  Grpc:
    Enabled: false
    Address: "http://localhost:50051"
    TlsEnabled: false
```

### Security Configuration

```yaml
Security:
  Authentication:
    Enabled: true
    DefaultScheme: "Bearer"
    Schemes:
      Bearer:
        Type: "JWT"
        Issuer: "https://auth.example.com"
        Audience: "conduit-api"

  Authorization:
    Enabled: true
    DefaultPolicy: "RequireAuthentication"

  Encryption:
    EnableAtRest: true
    EnableInTransit: true
    Algorithm: "AES256"
```

### Messaging Configuration

```yaml
Messaging:
  DefaultMessageTimeout: 30000
  MaxMessageSize: 1048576
  EnableDeadLetterQueue: true

  Retry:
    MaxAttempts: 3
    Strategy: "Exponential"  # Linear, Exponential, Fixed
    BackoffMultiplier: 2.0
```

### Persistence Configuration

```yaml
Persistence:
  DefaultProvider: "SqlServer"

  Providers:
    SqlServer:
      Enabled: true
      ConnectionString: "Server=localhost;Database=ConduitDb;Trusted_Connection=true;"
      EnableRetryLogic: true

    PostgreSql:
      Enabled: false
      ConnectionString: "Host=localhost;Database=conduitdb;Username=postgres;"

    MongoDB:
      Enabled: false
      ConnectionString: "mongodb://localhost:27017"
      DatabaseName: "conduitdb"

    Redis:
      Enabled: false
      ConnectionString: "localhost:6379"
      Database: 0
```

### Logging Configuration

```yaml
Logging:
  LogLevel: "Information"
  EnableConsoleLogging: true
  EnableFileLogging: true
  EnableStructuredLogging: true

  Sinks:
    - Type: "Console"
      Enabled: true
      MinimumLevel: "Information"

    - Type: "File"
      Enabled: true
      MinimumLevel: "Warning"
      Settings:
        Path: "logs/conduit-{Date}.log"
        RollingInterval: "Day"
        RetainedFileCountLimit: 30

    - Type: "Elasticsearch"
      Enabled: false
      MinimumLevel: "Error"
      Settings:
        Uri: "http://localhost:9200"
        IndexFormat: "conduit-logs-{0:yyyy.MM.dd}"
```

## Environment Variables

You can use environment variable substitution in your YAML configuration:

```yaml
CustomSettings:
  DatabaseConnection: "${DATABASE_CONNECTION_STRING}"
  ApiKey: "${EXTERNAL_API_KEY}"

Security:
  Authentication:
    Schemes:
      Bearer:
        SecretKey: "${JWT_SECRET_KEY}"
```

## Validation

The configuration system includes comprehensive validation:

- **Required fields** are checked
- **Value ranges** are validated
- **Enum values** are verified
- **Cross-field dependencies** are validated

Invalid configurations throw `ConfigurationLoadException` with detailed error messages.

## Sample Configurations

The framework includes several sample configurations:

- **`samples/conduit-minimal.yaml`** - Basic starter configuration
- **`samples/conduit-full.yaml`** - Complete reference with all options
- **`samples/conduit-base.yaml`** - Production-ready base configuration
- **`conduit.yaml`** - Complete default template

## Best Practices

1. **Start Simple** - Begin with minimal configuration and add sections as needed
2. **Environment Separation** - Use base configuration with environment-specific overrides
3. **Security** - Never commit secrets; use environment variables
4. **Validation** - Always test configuration changes in development
5. **Documentation** - Comment your YAML files to explain custom settings

## Configuration Schema Reference

For a complete reference of all available configuration options, see the [Configuration Schema](Configuration-Schema) page or examine the `samples/conduit-full.yaml` file which includes every available option with documentation.

## Troubleshooting

### Common Issues

1. **File Not Found** - Ensure configuration file paths are correct and files exist
2. **Validation Errors** - Check the exception message for specific validation failures
3. **Type Mismatches** - Ensure YAML values match expected C# types
4. **Missing Dependencies** - Verify all referenced assemblies are available

### Error Messages

The configuration loader provides detailed error messages including:
- File location information
- Specific validation failures
- Suggested corrections
- Line numbers (where applicable)

## Integration with ASP.NET Core

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        var loader = new YamlConfigurationLoader();
        var conduitConfig = await loader.LoadFromFileAsync("conduit.yaml");

        // Configure Conduit with the loaded configuration
        services.AddConduit(builder =>
        {
            builder.UseConfiguration(conduitConfig);
        });
    }
}
```
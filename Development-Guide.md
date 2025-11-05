# Development Guide

This guide helps you set up a development environment for contributing to Conduit or building applications with the framework.

## Development Environment Setup

### Prerequisites

- **.NET 8 SDK** - Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download)
- **Git** - Version control system
- **IDE** - Visual Studio 2022, VS Code, or JetBrains Rider

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/msbolton/Conduit.git
cd Conduit

# Restore dependencies and build
dotnet restore
dotnet build

# Run tests to verify setup
dotnet test
```

### Project Structure

```
Conduit/
├── src/                          # Source code
│   ├── Conduit.Api/              # Core API definitions
│   ├── Conduit.Core/             # Core framework functionality
│   ├── Conduit.Messaging/        # Message bus and routing
│   ├── Conduit.Components/       # Component system
│   ├── Conduit.Pipeline/         # Request/response pipelines
│   ├── Conduit.Gateway/          # Network gateway
│   ├── Conduit.Security/         # Authentication & authorization
│   ├── Conduit.Resilience/       # Circuit breakers, retry policies
│   ├── Conduit.Serialization/    # Message serialization
│   ├── Conduit.Persistence/      # Data access abstractions
│   ├── Conduit.Metrics/          # Monitoring and metrics
│   ├── Conduit.Configuration/    # YAML configuration system
│   └── Conduit.Transports.*/     # Transport implementations
├── tests/                        # Unit and integration tests
├── samples/                      # Sample configurations
├── .wiki/                        # Documentation (this wiki)
└── scripts/                      # Build and deployment scripts
```

## Development Workflow

### 1. Feature Development

```bash
# Create feature branch
git checkout -b feature/my-new-feature

# Make changes and test
dotnet build
dotnet test

# Commit changes
git add .
git commit -m "feat: Add new feature description"

# Push and create PR
git push origin feature/my-new-feature
```

### 2. Testing Strategy

**Unit Tests**
```bash
# Run all unit tests
dotnet test

# Run specific test project
dotnet test tests/Conduit.Core.Tests

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"
```

**Integration Tests**
```bash
# Run integration tests
dotnet test tests/Conduit.Integration.Tests

# Run specific test category
dotnet test --filter Category=Integration
```

### 3. Code Style and Quality

The project uses:
- **EditorConfig** - Consistent code formatting
- **Nullable Reference Types** - Enabled project-wide
- **Treat Warnings as Errors** - Enforced code quality
- **XML Documentation** - Required for public APIs

### 4. Debugging

**Enable Detailed Logging**
```csharp
services.AddLogging(builder =>
{
    builder.AddConsole();
    builder.SetMinimumLevel(LogLevel.Debug);
});
```

**Component Debugging**
```csharp
public class MyComponent : AbstractPluggableComponent
{
    protected override async Task OnStartAsync()
    {
        Logger?.LogDebug("Component {ComponentId} starting", Manifest.Id);
        await base.OnStartAsync();
    }
}
```

## Building Custom Components

### 1. Component Structure

```csharp
using Conduit.Api;
using Conduit.Components;
using Microsoft.Extensions.Logging;

namespace MyNamespace;

public class MyComponent : AbstractPluggableComponent
{
    public MyComponent(ILogger<MyComponent> logger) : base(logger)
    {
        Manifest = new ComponentManifest
        {
            Id = "my-component",
            Name = "My Custom Component",
            Version = "1.0.0",
            Description = "Does something useful",
            Dependencies = new List<ComponentDependency>()
        };
    }

    public override IEnumerable<MessageHandlerRegistration> RegisterHandlers()
    {
        yield return MessageHandlerRegistration.ForCommand<MyCommand, MyResult>(HandleCommand);
        yield return MessageHandlerRegistration.ForQuery<MyQuery, MyData>(HandleQuery);
        yield return MessageHandlerRegistration.ForEvent<MyEvent>(HandleEvent);
    }

    // Handler implementations...
}
```

### 2. Message Contracts

**Commands** (state changes):
```csharp
public class CreateUserCommand : ICommand<UserCreatedResult>
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;

    // IMessage implementation...
}
```

**Queries** (data retrieval):
```csharp
public class GetUserQuery : IQuery<UserDetails>
{
    public string UserId { get; set; } = string.Empty;

    // IMessage implementation...
}
```

**Events** (notifications):
```csharp
public class UserCreatedEvent : IEvent
{
    public string UserId { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;

    // IMessage implementation...
}
```

### 3. Pipeline Behaviors

Add cross-cutting concerns to the processing pipeline:

```csharp
public class ValidationBehavior : IPipelineBehavior
{
    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Validate request
        if (request is IValidatable validatable)
        {
            var validationResult = await validatable.ValidateAsync();
            if (!validationResult.IsValid)
            {
                throw new ValidationException(validationResult.Errors);
            }
        }

        return await next();
    }
}
```

### 4. Custom Transports

Implement new communication protocols:

```csharp
public class MyCustomTransport : ITransport
{
    public string Name => "MyCustom";
    public bool IsConnected { get; private set; }

    public async Task<bool> ConnectAsync(TransportConfiguration configuration)
    {
        // Connect to transport
        IsConnected = true;
        return true;
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        // Send message and return response
    }

    public async Task DisconnectAsync()
    {
        IsConnected = false;
    }
}
```

## Configuration Development

### 1. YAML Configuration

Create configuration files for development:

```yaml
# conduit-dev.yaml
ApplicationName: "Conduit Development"
Environment: "Development"

Logging:
  LogLevel: "Debug"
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

### 2. Environment-Specific Settings

```yaml
# conduit-dev.local.yaml (not tracked in git)
CustomSettings:
  DatabaseConnection: "Server=localhost;Database=ConduitDev;Trusted_Connection=true;"
  ExternalApiKey: "your-development-api-key"
```

## Performance Optimization

### 1. Benchmarking

Use BenchmarkDotNet for performance testing:

```csharp
[MemoryDiagnoser]
[SimpleJob(RuntimeMoniker.Net80)]
public class MessageProcessingBenchmark
{
    [Benchmark]
    public async Task ProcessMessage()
    {
        // Benchmark message processing
    }
}
```

### 2. Profiling

- Use **dotMemory** or **PerfView** for memory profiling
- Use **dotTrace** or **Visual Studio Profiler** for CPU profiling
- Monitor **garbage collection** and **allocation patterns**

### 3. Optimization Guidelines

- Use **async/await** for all I/O operations
- Implement **connection pooling** for transports
- Use **object pooling** for frequently allocated objects
- Cache **configuration** and **handler registrations**

## Troubleshooting

### Common Issues

**Build Errors**
```bash
# Clean and rebuild
dotnet clean
dotnet build

# Check for package conflicts
dotnet list package --outdated
```

**Test Failures**
```bash
# Run tests with detailed output
dotnet test --verbosity normal

# Debug specific test
dotnet test --filter "FullyQualifiedName~MyTest"
```

**Runtime Issues**
```bash
# Enable detailed logging
export ASPNETCORE_ENVIRONMENT=Development

# Check component registration
dotnet run --verbosity diagnostic
```

### Debugging Tips

1. **Use structured logging** with meaningful context
2. **Add correlation IDs** to track request flows
3. **Implement health checks** for components
4. **Use breakpoints** in async methods carefully
5. **Monitor resource usage** during development

## Contributing Guidelines

### 1. Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Update documentation
5. Submit pull request with clear description

### 2. Code Review Checklist

- [ ] Code follows project conventions
- [ ] Tests are included and passing
- [ ] Documentation is updated
- [ ] No breaking changes (or clearly marked)
- [ ] Performance impact considered

### 3. Issue Reporting

When reporting issues:
- Include minimal reproduction case
- Provide environment details (.NET version, OS)
- Include relevant log output
- Describe expected vs actual behavior

## Release Process

### 1. Version Management

- **Major**: Breaking changes
- **Minor**: New features, backward compatible
- **Patch**: Bug fixes, backward compatible

### 2. Release Checklist

- [ ] Update version numbers
- [ ] Update CHANGELOG.md
- [ ] Run full test suite
- [ ] Update documentation
- [ ] Create release notes
- [ ] Tag release in git

## Next Steps

- **[Component Development](Component-Development)** - Deep dive into component creation
- **[Testing Guide](Testing-Guide)** - Comprehensive testing strategies
- **[Deployment](Deployment)** - Production deployment guidance
- **[Contributing Guide](Contributing-Guide)** - How to contribute to the project
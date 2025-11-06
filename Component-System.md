# Component System

The Conduit Framework is built around a sophisticated component system that enables modular, pluggable architecture with hot-reloading capabilities. This guide covers the complete component lifecycle, development patterns, and advanced features.

## Core Concepts

### What is a Component?

A component in Conduit is a self-contained unit of functionality that can:
- **Register message handlers** for commands, queries, and events
- **Contribute behaviors** to the message processing pipeline
- **Provide services** to other components
- **Expose features** for discovery and configuration
- **Be hot-swapped** at runtime without application restart

### Component Lifecycle

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Discovery  │───▶│   Loading   │───▶│  Attached   │───▶│  Detached   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       ▲                                       │                 │
       │                                       ▼                 │
       └─────────────────────────────── ┌─────────────┐ ◀────────┘
                                        │   Running   │
                                        └─────────────┘
```

## Component Interface

### IPluggableComponent Interface

All components must implement the `IPluggableComponent` interface:

```csharp
using Conduit.Api;

public interface IPluggableComponent
{
    // Basic metadata
    string Id { get; }
    string Name { get; }
    string Version { get; }
    string Description { get; }

    // Lifecycle methods
    Task OnAttachAsync(ComponentContext context, CancellationToken cancellationToken);
    Task OnDetachAsync(ComponentContext context, CancellationToken cancellationToken);

    // Registration methods
    IEnumerable<IBehaviorContribution> ContributeBehaviors();
    IEnumerable<MessageHandlerRegistration> RegisterHandlers();
    IEnumerable<ServiceRegistration> RegisterServices();
    IEnumerable<FeatureRegistration> RegisterFeatures();
}
```

### Component Attribute

Decorate your component class with the `[Component]` attribute:

```csharp
[Component("order-service", "Order Management Service", "2.1.0")]
public class OrderServiceComponent : IPluggableComponent
{
    // Implementation
}
```

**Attribute Parameters:**
- `Id` - Unique identifier for the component
- `Name` - Human-readable display name
- `Version` - Semantic version string
- `Description` (optional) - Component description
- `Dependencies` (optional) - Array of required component IDs
- `IsolationLevel` (optional) - Security isolation requirements

## Creating Components

### Basic Component Structure

```csharp
using Conduit.Api;
using Microsoft.Extensions.Logging;

[Component("user-service", "User Management Service", "1.0.0")]
public class UserServiceComponent : IPluggableComponent
{
    // Component metadata
    public string Id => "user-service";
    public string Name => "User Management Service";
    public string Version => "1.0.0";
    public string Description => "Handles user registration, authentication, and profile management";

    // Lifecycle event handlers
    public async Task OnAttachAsync(ComponentContext context, CancellationToken cancellationToken)
    {
        context.Logger.LogInformation("User Service component attached");

        // Initialize databases, connections, etc.
        await InitializeDatabaseAsync(context);
    }

    public async Task OnDetachAsync(ComponentContext context, CancellationToken cancellationToken)
    {
        context.Logger.LogInformation("User Service component detaching");

        // Cleanup resources
        await CleanupResourcesAsync();
    }

    // Register message handlers
    public IEnumerable<MessageHandlerRegistration> RegisterHandlers()
    {
        // Commands
        yield return MessageHandlerRegistration.ForCommand<CreateUserCommand, CreateUserHandler>();
        yield return MessageHandlerRegistration.ForCommand<UpdateUserCommand, UpdateUserHandler>();
        yield return MessageHandlerRegistration.ForCommand<DeleteUserCommand, DeleteUserHandler>();

        // Queries
        yield return MessageHandlerRegistration.ForQuery<GetUserQuery, GetUserHandler>();
        yield return MessageHandlerRegistration.ForQuery<ListUsersQuery, ListUsersHandler>();

        // Events
        yield return MessageHandlerRegistration.ForEvent<UserCreatedEvent, UserCreatedHandler>();
        yield return MessageHandlerRegistration.ForEvent<UserDeletedEvent, UserDeletedHandler>();
    }

    // Contribute pipeline behaviors
    public IEnumerable<IBehaviorContribution> ContributeBehaviors()
    {
        yield return new BehaviorContribution<UserValidationBehavior>
        {
            Phase = PipelinePhase.PreProcessing,
            Priority = 100,
            Order = ExecutionOrder.Early
        };

        yield return new BehaviorContribution<UserAuditBehavior>
        {
            Phase = PipelinePhase.PostProcessing,
            Priority = 50,
            Order = ExecutionOrder.Late
        };
    }

    // Register services for dependency injection
    public IEnumerable<ServiceRegistration> RegisterServices()
    {
        yield return ServiceRegistration.Scoped<IUserRepository, SqlUserRepository>();
        yield return ServiceRegistration.Singleton<IUserValidationService, UserValidationService>();
        yield return ServiceRegistration.Transient<IEmailService, SmtpEmailService>();
    }

    // Expose component features
    public IEnumerable<FeatureRegistration> RegisterFeatures()
    {
        yield return new FeatureRegistration
        {
            Name = "user-management",
            Description = "Complete user lifecycle management",
            Version = "1.0.0",
            Endpoints = new[]
            {
                "/api/users",
                "/api/users/{id}",
                "/api/users/search"
            },
            Capabilities = new[]
            {
                "user.create",
                "user.read",
                "user.update",
                "user.delete"
            }
        };
    }

    private async Task InitializeDatabaseAsync(ComponentContext context)
    {
        // Database initialization logic
    }

    private async Task CleanupResourcesAsync()
    {
        // Resource cleanup logic
    }
}
```

### Message Handlers

#### Command Handlers

```csharp
public class CreateUserCommand : ICommand<UserCreatedResult>
{
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
}

public class CreateUserHandler : ICommandHandler<CreateUserCommand, UserCreatedResult>
{
    private readonly IUserRepository _userRepository;
    private readonly IEmailService _emailService;
    private readonly ILogger<CreateUserHandler> _logger;

    public CreateUserHandler(
        IUserRepository userRepository,
        IEmailService emailService,
        ILogger<CreateUserHandler> logger)
    {
        _userRepository = userRepository;
        _emailService = emailService;
        _logger = logger;
    }

    public async Task<UserCreatedResult> HandleAsync(
        CreateUserCommand command,
        CancellationToken cancellationToken)
    {
        try
        {
            // Validate command
            if (string.IsNullOrEmpty(command.Username))
                throw new ArgumentException("Username is required");

            // Create user entity
            var user = new User
            {
                Id = Guid.NewGuid(),
                Username = command.Username,
                Email = command.Email,
                FirstName = command.FirstName,
                LastName = command.LastName,
                CreatedAt = DateTime.UtcNow
            };

            // Save to repository
            await _userRepository.CreateAsync(user, cancellationToken);

            // Send welcome email
            await _emailService.SendWelcomeEmailAsync(user.Email, user.FirstName);

            _logger.LogInformation("User {Username} created with ID {UserId}",
                command.Username, user.Id);

            return new UserCreatedResult
            {
                UserId = user.Id,
                Username = user.Username
            };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create user {Username}", command.Username);
            throw;
        }
    }
}
```

#### Query Handlers

```csharp
public class GetUserQuery : IQuery<UserDto>
{
    public Guid UserId { get; set; }
}

public class GetUserHandler : IQueryHandler<GetUserQuery, UserDto>
{
    private readonly IUserRepository _userRepository;
    private readonly ILogger<GetUserHandler> _logger;

    public GetUserHandler(IUserRepository userRepository, ILogger<GetUserHandler> logger)
    {
        _userRepository = userRepository;
        _logger = logger;
    }

    public async Task<UserDto> HandleAsync(GetUserQuery query, CancellationToken cancellationToken)
    {
        var user = await _userRepository.GetByIdAsync(query.UserId, cancellationToken);

        if (user == null)
        {
            throw new UserNotFoundException(query.UserId);
        }

        return new UserDto
        {
            Id = user.Id,
            Username = user.Username,
            Email = user.Email,
            FirstName = user.FirstName,
            LastName = user.LastName,
            CreatedAt = user.CreatedAt
        };
    }
}
```

#### Event Handlers

```csharp
public class UserCreatedEvent : IEvent
{
    public Guid UserId { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}

public class UserCreatedHandler : IEventHandler<UserCreatedEvent>
{
    private readonly INotificationService _notificationService;
    private readonly IAnalyticsService _analyticsService;

    public UserCreatedHandler(
        INotificationService notificationService,
        IAnalyticsService analyticsService)
    {
        _notificationService = notificationService;
        _analyticsService = analyticsService;
    }

    public async Task HandleAsync(UserCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        // Send notification to administrators
        await _notificationService.NotifyAdministratorsAsync(
            $"New user registered: {eventMessage.Username}");

        // Track analytics event
        await _analyticsService.TrackEventAsync("user.created", new
        {
            UserId = eventMessage.UserId,
            Username = eventMessage.Username,
            Timestamp = eventMessage.CreatedAt
        });
    }
}
```

## Pipeline Behaviors

Components can contribute behaviors to the message processing pipeline:

### Validation Behavior

```csharp
public class UserValidationBehavior : IPipelineBehavior
{
    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        // Pre-processing: Validate request
        if (request is CreateUserCommand createCommand)
        {
            ValidateCreateUserCommand(createCommand);
        }
        else if (request is UpdateUserCommand updateCommand)
        {
            ValidateUpdateUserCommand(updateCommand);
        }

        // Continue pipeline
        var response = await next();

        // Post-processing: Validate response if needed
        return response;
    }

    private void ValidateCreateUserCommand(CreateUserCommand command)
    {
        if (string.IsNullOrWhiteSpace(command.Username))
            throw new ValidationException("Username is required");

        if (command.Username.Length < 3)
            throw new ValidationException("Username must be at least 3 characters");

        if (!IsValidEmail(command.Email))
            throw new ValidationException("Invalid email format");
    }

    private void ValidateUpdateUserCommand(UpdateUserCommand command)
    {
        if (command.UserId == Guid.Empty)
            throw new ValidationException("User ID is required");
    }

    private bool IsValidEmail(string email)
    {
        return !string.IsNullOrWhiteSpace(email) &&
               email.Contains("@") &&
               email.Contains(".");
    }
}
```

### Audit Behavior

```csharp
public class UserAuditBehavior : IPipelineBehavior
{
    private readonly IAuditService _auditService;
    private readonly ISecurityContext _securityContext;

    public UserAuditBehavior(IAuditService auditService, ISecurityContext securityContext)
    {
        _auditService = auditService;
        _securityContext = securityContext;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        // Get current user context
        var currentUser = _securityContext.CurrentUser;

        // Create audit entry
        var auditEntry = new AuditEntry
        {
            UserId = currentUser?.UserId,
            Action = GetActionFromRequest(request),
            Resource = GetResourceFromRequest(request),
            Timestamp = DateTime.UtcNow,
            IpAddress = _securityContext.IpAddress
        };

        try
        {
            // Execute the request
            var response = await next();

            // Mark audit as successful
            auditEntry.Status = AuditStatus.Success;
            auditEntry.Details = GetSuccessDetails(request, response);

            return response;
        }
        catch (Exception ex)
        {
            // Mark audit as failed
            auditEntry.Status = AuditStatus.Failed;
            auditEntry.ErrorMessage = ex.Message;

            throw; // Re-throw the exception
        }
        finally
        {
            // Always save audit entry
            await _auditService.SaveAsync(auditEntry, cancellationToken);
        }
    }

    private string GetActionFromRequest<TRequest>(TRequest request)
    {
        return request switch
        {
            CreateUserCommand => "user.create",
            UpdateUserCommand => "user.update",
            DeleteUserCommand => "user.delete",
            GetUserQuery => "user.read",
            _ => request.GetType().Name
        };
    }

    private string GetResourceFromRequest<TRequest>(TRequest request)
    {
        return request switch
        {
            CreateUserCommand cmd => $"user:new:{cmd.Username}",
            UpdateUserCommand cmd => $"user:{cmd.UserId}",
            DeleteUserCommand cmd => $"user:{cmd.UserId}",
            GetUserQuery query => $"user:{query.UserId}",
            _ => "unknown"
        };
    }

    private string GetSuccessDetails<TRequest, TResponse>(TRequest request, TResponse response)
    {
        return response switch
        {
            UserCreatedResult result => $"Created user with ID: {result.UserId}",
            UserDto user => $"Retrieved user: {user.Username}",
            _ => "Operation completed successfully"
        };
    }
}
```

## Component Discovery

### Assembly-based Discovery

```csharp
// Program.cs
var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddConduit(builder.Configuration)
    .DiscoverComponents(assembly: typeof(Program).Assembly)
    .DiscoverComponents(assembly: typeof(UserServiceComponent).Assembly);

var app = builder.Build();
await app.RunAsync();
```

### Directory-based Discovery

```csharp
// Configuration
{
  "Conduit": {
    "Components": {
      "DiscoveryPaths": [
        "./components",
        "./plugins",
        "./addons"
      ],
      "EnableHotReload": true,
      "ScanInterval": 5000
    }
  }
}
```

### Manual Registration

```csharp
builder.Services.AddConduit(builder.Configuration)
    .RegisterComponent<UserServiceComponent>()
    .RegisterComponent<OrderServiceComponent>()
    .RegisterComponent<NotificationServiceComponent>();
```

## Component Dependencies

### Declaring Dependencies

```csharp
[Component("order-service", "Order Service", "1.0.0",
    Dependencies = new[] { "user-service", "payment-service" })]
public class OrderServiceComponent : IPluggableComponent
{
    public async Task OnAttachAsync(ComponentContext context, CancellationToken cancellationToken)
    {
        // Component can safely assume user-service and payment-service are available
        var userService = context.GetRequiredService<IUserService>();
        var paymentService = context.GetRequiredService<IPaymentService>();
    }
}
```

### Dependency Resolution

The framework ensures components are loaded in the correct order based on their dependencies:

```
payment-service  ←─┐
                   │
user-service    ←──┼── order-service
                   │
inventory-service ←─┘
```

## Hot Reloading

### Enabling Hot Reload

```json
{
  "Conduit": {
    "Components": {
      "EnableHotReload": true,
      "ScanInterval": 5000,
      "ReloadStrategy": "Graceful"
    }
  }
}
```

### Hot Reload Process

1. **Detection** - File system watcher detects assembly changes
2. **Validation** - New assembly is validated for compatibility
3. **Graceful Shutdown** - Existing component completes current operations
4. **Unload** - Component is detached and unloaded
5. **Load** - New version is loaded and attached
6. **Registration** - New handlers and behaviors are registered

### Hot Reload Considerations

- **State Management** - Components should externalize state
- **Transaction Boundaries** - Complete transactions before reload
- **Connection Pooling** - Properly dispose resources
- **Event Handlers** - Handle partial event processing

## Component Isolation

### Isolation Levels

```csharp
[Component("secure-component", "Secure Component", "1.0.0",
    IsolationLevel = ComponentIsolationLevel.Process)]
public class SecureComponent : IPluggableComponent
{
    // This component runs in a separate process
}
```

**Available Isolation Levels:**
- `None` - Same AppDomain, shared memory
- `AppDomain` - Separate AppDomain, isolated memory
- `Process` - Separate process, complete isolation

### Security Context Isolation

```csharp
[Component("admin-component", "Admin Component", "1.0.0",
    RequiredPermissions = new[] { "admin.read", "admin.write" })]
public class AdminComponent : IPluggableComponent
{
    // Only users with admin permissions can use this component
}
```

## Testing Components

### Unit Testing

```csharp
[Test]
public async Task CreateUserCommand_ValidInput_CreatesUser()
{
    // Arrange
    var mockRepository = new Mock<IUserRepository>();
    var mockEmailService = new Mock<IEmailService>();
    var mockLogger = new Mock<ILogger<CreateUserHandler>>();

    var handler = new CreateUserHandler(
        mockRepository.Object,
        mockEmailService.Object,
        mockLogger.Object);

    var command = new CreateUserCommand
    {
        Username = "testuser",
        Email = "test@example.com",
        FirstName = "Test",
        LastName = "User"
    };

    // Act
    var result = await handler.HandleAsync(command, CancellationToken.None);

    // Assert
    Assert.That(result.UserId, Is.Not.EqualTo(Guid.Empty));
    Assert.That(result.Username, Is.EqualTo("testuser"));

    mockRepository.Verify(r => r.CreateAsync(It.IsAny<User>(), It.IsAny<CancellationToken>()),
        Times.Once);
    mockEmailService.Verify(e => e.SendWelcomeEmailAsync("test@example.com", "Test"),
        Times.Once);
}
```

### Integration Testing

```csharp
[Test]
public async Task UserServiceComponent_FullWorkflow_WorksEndToEnd()
{
    // Arrange
    var serviceCollection = new ServiceCollection();
    var configuration = new ConfigurationBuilder().Build();

    serviceCollection.AddConduit(configuration)
        .RegisterComponent<UserServiceComponent>();

    var serviceProvider = serviceCollection.BuildServiceProvider();
    var messageBus = serviceProvider.GetRequiredService<IMessageBus>();

    // Act
    var createResult = await messageBus.SendAsync(new CreateUserCommand
    {
        Username = "integration-test",
        Email = "integration@test.com",
        FirstName = "Integration",
        LastName = "Test"
    });

    var user = await messageBus.QueryAsync(new GetUserQuery
    {
        UserId = createResult.UserId
    });

    // Assert
    Assert.That(user.Username, Is.EqualTo("integration-test"));
    Assert.That(user.Email, Is.EqualTo("integration@test.com"));
}
```

## Best Practices

### Component Design
- **Single Responsibility** - Each component should have a focused purpose
- **Loose Coupling** - Minimize dependencies between components
- **Interface Segregation** - Define clear, minimal interfaces
- **Stateless Design** - Externalize state to enable hot reloading

### Performance
- **Lazy Loading** - Load components on demand
- **Resource Pooling** - Pool expensive resources like connections
- **Caching** - Cache frequently accessed data
- **Async Operations** - Use async/await for I/O operations

### Security
- **Input Validation** - Always validate inputs in handlers
- **Authorization** - Check permissions before processing
- **Audit Logging** - Log all security-relevant operations
- **Error Handling** - Don't expose sensitive information in errors

### Monitoring
- **Health Checks** - Implement component health monitoring
- **Metrics** - Expose component-specific metrics
- **Logging** - Use structured logging with correlation IDs
- **Tracing** - Enable distributed tracing for debugging

## Next Steps

- **[Messaging Patterns](Messaging-Patterns)** - Learn about CQRS, Commands, Queries, and Events
- **[Pipeline System](Pipeline-System)** - Understand request/response processing
- **[Configuration](Configuration)** - Component configuration and settings
- **[Testing Guide](Testing-Guide)** - Comprehensive testing strategies
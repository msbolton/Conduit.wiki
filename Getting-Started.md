# Getting Started with Conduit

This guide will help you build your first Conduit application from scratch.

## Prerequisites

- **.NET 8 SDK** - Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download)
- **Visual Studio 2022** or **VS Code** (recommended)
- **Git** - For cloning the repository

## Your First Conduit Application

Let's build a simple order processing system to showcase the framework's capabilities.

### Step 1: Create a New Project

```bash
# Create a new console application
dotnet new console -n MyConduitApp
cd MyConduitApp

# Clone Conduit repository for local references
git clone https://github.com/msbolton/Conduit.git

# Add local project references
dotnet add reference ../Conduit/src/Conduit.Api/Conduit.Api.csproj
dotnet add reference ../Conduit/src/Conduit.Core/Conduit.Core.csproj
dotnet add reference ../Conduit/src/Conduit.Messaging/Conduit.Messaging.csproj
dotnet add reference ../Conduit/src/Conduit.Components/Conduit.Components.csproj
dotnet add reference ../Conduit/src/Conduit.Application/Conduit.Application.csproj
```

### Step 2: Define Your Messages

Create `Messages.cs`:

```csharp
using Conduit.Api;

namespace MyConduitApp;

// Command to create an order
public class CreateOrderCommand : ICommand<OrderCreatedResult>
{
    public string MessageId { get; set; } = Guid.NewGuid().ToString();
    public string MessageType => nameof(CreateOrderCommand);
    public string? CorrelationId { get; set; }
    public DateTimeOffset Timestamp { get; set; } = DateTimeOffset.UtcNow;
    public IReadOnlyDictionary<string, object> Headers { get; set; } = new Dictionary<string, object>();

    // Command properties
    public string CustomerName { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public List<OrderItem> Items { get; set; } = new();

    // Implementation of required interface methods...
}

// Supporting types
public class OrderCreatedResult
{
    public string OrderId { get; set; } = string.Empty;
    public bool Success { get; set; }
    public string Message { get; set; } = string.Empty;
}

public class OrderItem
{
    public string Name { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}
```

### Step 3: Create Your Component

Create `OrderComponent.cs`:

```csharp
using Conduit.Api;
using Conduit.Components;
using Microsoft.Extensions.Logging;

namespace MyConduitApp;

public class OrderComponent : AbstractPluggableComponent
{
    private readonly Dictionary<string, OrderDetails> _orders = new();

    public OrderComponent(ILogger<OrderComponent> logger) : base(logger)
    {
        // Component configuration
        Manifest = new ComponentManifest
        {
            Id = "order-processor",
            Name = "Order Processing Component",
            Version = "1.0.0",
            Description = "Handles order creation and queries"
        };
    }

    public override IEnumerable<MessageHandlerRegistration> RegisterHandlers()
    {
        yield return MessageHandlerRegistration.ForCommand<CreateOrderCommand, OrderCreatedResult>(HandleCreateOrder);
    }

    private async Task<OrderCreatedResult> HandleCreateOrder(CreateOrderCommand command)
    {
        Logger?.LogInformation("Creating order for customer: {CustomerName}", command.CustomerName);

        var orderId = Guid.NewGuid().ToString();
        // Process order logic here...

        return new OrderCreatedResult
        {
            OrderId = orderId,
            Success = true,
            Message = "Order created successfully"
        };
    }

    // Implement required abstract methods...
}
```

### Step 4: Configure Your Application

Update `Program.cs`:

```csharp
using Conduit.Application;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using MyConduitApp;

Console.WriteLine("🚀 Starting Conduit Order Processing Application...");

var host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddConduit(builder =>
        {
            builder.AddComponent<OrderComponent>();
        });
    })
    .Build();

// Get the message bus and process orders
var messageBus = host.Services.GetRequiredService<IMessageBus>();

// Create and process sample order
var createOrder = new CreateOrderCommand
{
    CustomerName = "John Doe",
    Amount = 99.99m,
    Items = new List<OrderItem>
    {
        new() { Name = "Widget A", Quantity = 2, Price = 29.99m }
    }
};

var result = await messageBus.SendAsync(createOrder);
Console.WriteLine($"📦 Order created: {result.OrderId}");

Console.WriteLine("🎉 Application completed successfully!");
```

### Step 5: Run Your Application

```bash
dotnet run
```

## What You've Built

Congratulations! You've created a complete Conduit application with:

- ✅ **Component Architecture** - Order processing as a pluggable component
- ✅ **CQRS Pattern** - Commands for mutations, queries for reads
- ✅ **Message Bus** - Central routing for all message types
- ✅ **Lifecycle Management** - Proper component initialization

## Next Steps

1. **[Add Configuration](Configuration)** - Set up YAML configuration
2. **[Add Security](Security)** - Implement authentication
3. **[Add Persistence](Persistence)** - Store data in a database
4. **[Add Transports](Transport-System)** - Enable distributed messaging
5. **[Add Testing](Testing-Guide)** - Write unit and integration tests

## Troubleshooting

### Common Issues

**Build Errors:**
- Ensure .NET 8 SDK is installed
- Check project references are correct
- Run `dotnet restore` to restore packages

**Runtime Errors:**
- Verify component inheritance from `AbstractPluggableComponent`
- Check that handlers are registered properly
- Enable detailed logging to see what's happening

### Getting Help

- 📚 Check other wiki pages for detailed guides
- 💬 Use [GitHub Discussions](https://github.com/msbolton/Conduit/discussions) for questions
- 🐛 Report issues on [GitHub Issues](https://github.com/msbolton/Conduit/issues)
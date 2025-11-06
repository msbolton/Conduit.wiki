# Installation Guide

This guide covers installing and setting up the Conduit Framework for .NET 8 in your development environment.

## Prerequisites

### Required Software

- **.NET 8 SDK** (LTS version) - Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/8.0)
- **Git** - For cloning the repository and version control
- **IDE/Editor** - One of the following:
  - Visual Studio 2022 (17.4 or later)
  - Visual Studio Code with C# extension
  - JetBrains Rider 2023.1 or later

### Optional Software

- **Docker Desktop** - For running infrastructure services (message brokers, databases)
- **Postman/REST Client** - For testing HTTP endpoints

## System Requirements

### Minimum Requirements
- **OS**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **RAM**: 4 GB minimum, 8 GB recommended
- **Disk Space**: 2 GB for .NET SDK + 500 MB for Conduit
- **Network**: Internet connection for NuGet packages

### Recommended Development Environment
- **RAM**: 16 GB or more
- **CPU**: Multi-core processor (4+ cores)
- **SSD**: For faster build times
- **Multiple Monitors**: For better development experience

## Installation Methods

### Method 1: NuGet Packages (Recommended for Users)

Install Conduit packages via NuGet Package Manager:

```bash
# Core framework
dotnet add package Conduit.Core
dotnet add package Conduit.Api

# Additional modules as needed
dotnet add package Conduit.Messaging
dotnet add package Conduit.Security
dotnet add package Conduit.Resilience
dotnet add package Conduit.Persistence

# Transport packages
dotnet add package Conduit.Transports.Http
dotnet add package Conduit.Transports.Tcp
dotnet add package Conduit.Transports.ActiveMq
```

### Method 2: Source Installation (For Contributors)

Clone and build from source:

```bash
# 1. Clone the repository
git clone https://github.com/msbolton/Conduit.git
cd Conduit

# 2. Check prerequisites
dotnet --version  # Should show 8.0.x

# 3. Restore dependencies
dotnet restore

# 4. Build the solution
dotnet build

# 5. Run tests to verify installation
dotnet test

# 6. Create NuGet packages (optional)
dotnet pack --configuration Release
```

### Method 3: Docker Development Environment

Use Docker for a complete development environment:

```bash
# 1. Clone repository
git clone https://github.com/msbolton/Conduit.git
cd Conduit

# 2. Start development environment
docker-compose up -d

# 3. Build inside container
docker exec conduit-dev dotnet build

# 4. Run tests
docker exec conduit-dev dotnet test
```

## Project Setup

### Creating a New Conduit Application

1. **Create a new console application:**

```bash
mkdir MyConduitApp
cd MyConduitApp
dotnet new console
```

2. **Add Conduit packages:**

```bash
dotnet add package Conduit.Core
dotnet add package Conduit.Application
```

3. **Update Program.cs:**

```csharp
using Conduit.Application;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// Add Conduit services
builder.Services.AddConduit(builder.Configuration);

var app = builder.Build();

// Run the application
await app.RunAsync();
```

4. **Add configuration (appsettings.json):**

```json
{
  "Conduit": {
    "Components": {
      "DiscoveryPaths": ["./components"],
      "EnableHotReload": true
    },
    "Messaging": {
      "DefaultTimeout": 30000,
      "MaxRetries": 3
    }
  }
}
```

### Adding Your First Component

1. **Create a component class:**

```csharp
using Conduit.Api;

[Component("hello-world", "Hello World Component", "1.0.0")]
public class HelloWorldComponent : IPluggableComponent
{
    public string Id => "hello-world";
    public string Name => "Hello World Component";
    public string Version => "1.0.0";
    public string Description => "A simple hello world component";

    public async Task OnAttachAsync(ComponentContext context, CancellationToken cancellationToken)
    {
        context.Logger.LogInformation("Hello World component attached!");
    }

    public IEnumerable<IBehaviorContribution> ContributeBehaviors()
    {
        yield break; // No behaviors for this simple example
    }

    public IEnumerable<MessageHandlerRegistration> RegisterHandlers()
    {
        // Register your command, query, and event handlers here
        yield break;
    }
}
```

2. **Register the component:**

```csharp
// In Program.cs
builder.Services.AddConduit(builder.Configuration)
    .RegisterComponent<HelloWorldComponent>();
```

## Configuration

### Basic Configuration

Create or update `appsettings.json`:

```json
{
  "Conduit": {
    "Components": {
      "DiscoveryPaths": ["./components", "./plugins"],
      "EnableHotReload": true,
      "IsolationLevel": "Process"
    },
    "Messaging": {
      "DefaultTimeout": 30000,
      "MaxRetries": 3,
      "EnableCorrelation": true
    },
    "Security": {
      "EnableAuthentication": true,
      "EnableEncryption": false
    },
    "Logging": {
      "LogLevel": {
        "Conduit": "Information"
      }
    }
  }
}
```

### Environment-Specific Configuration

Create environment-specific settings:

**appsettings.Development.json:**
```json
{
  "Conduit": {
    "Logging": {
      "LogLevel": {
        "Conduit": "Debug"
      }
    }
  }
}
```

**appsettings.Production.json:**
```json
{
  "Conduit": {
    "Security": {
      "EnableEncryption": true
    },
    "Logging": {
      "LogLevel": {
        "Conduit": "Warning"
      }
    }
  }
}
```

### Transport Configuration

Configure transports as needed:

```json
{
  "Conduit": {
    "Transports": {
      "Http": {
        "Port": 8080,
        "EnableHttps": false
      },
      "Tcp": {
        "Port": 8181,
        "BufferSize": 4096
      },
      "ActiveMq": {
        "ConnectionString": "activemq:tcp://localhost:61616",
        "Username": "admin",
        "Password": "admin"
      }
    }
  }
}
```

## Infrastructure Setup

### Message Brokers

**ActiveMQ Artemis (Recommended):**
```bash
# Using Docker
docker run -d \
  --name artemis \
  -p 61616:61616 \
  -p 8161:8161 \
  apache/activemq-artemis:latest
```

**RabbitMQ (Alternative):**
```bash
# Using Docker
docker run -d \
  --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3-management
```

### Databases

**PostgreSQL:**
```bash
docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=password \
  -p 5432:5432 \
  postgres:15
```

**MongoDB:**
```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  mongo:6
```

**Redis:**
```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  redis:7
```

### Complete Development Stack

Use Docker Compose for all services:

```yaml
# docker-compose.yml
version: '3.8'
services:
  artemis:
    image: apache/activemq-artemis:latest
    ports:
      - "61616:61616"
      - "8161:8161"

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"
```

## Verification

### Build and Test

```bash
# Build your project
dotnet build

# Run unit tests
dotnet test

# Run specific test category
dotnet test --filter Category=Integration
```

### Run Sample Application

```bash
# Navigate to samples directory
cd samples/minimal

# Run the sample
dotnet run

# Should see output like:
# [INFO] Conduit application starting...
# [INFO] Components loaded: 2
# [INFO] Hello World component attached!
# [INFO] Application ready
```

### Health Check

Access health endpoints:
- **HTTP**: `http://localhost:8080/health`
- **Metrics**: `http://localhost:8080/metrics`

## Common Issues

### Issue: .NET SDK Not Found
**Solution:**
```bash
# Install .NET 8 SDK
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 8.0
export PATH=$HOME/.dotnet:$PATH
```

### Issue: NuGet Package Not Found
**Solution:**
```bash
# Clear NuGet cache
dotnet nuget locals all --clear

# Restore packages
dotnet restore --force
```

### Issue: Component Not Loading
**Solution:**
1. Check component assembly is in discovery path
2. Verify component implements `IPluggableComponent`
3. Ensure component has `[Component]` attribute
4. Check logs for loading errors

### Issue: Transport Connection Failed
**Solution:**
1. Verify infrastructure services are running
2. Check connection strings in configuration
3. Ensure proper network connectivity
4. Review firewall settings

## Next Steps

- **[Getting Started](Getting-Started)** - Build your first Conduit application
- **[Configuration](Configuration)** - Advanced configuration options
- **[Component Development](Component-Development)** - Create custom components
- **[Architecture Overview](Architecture-Overview)** - Understand the framework design

## Support

- **GitHub Issues**: [Report problems](https://github.com/msbolton/Conduit/issues)
- **Documentation**: [Complete documentation](https://github.com/msbolton/Conduit/wiki)
- **Discussions**: [Community discussions](https://github.com/msbolton/Conduit/discussions)
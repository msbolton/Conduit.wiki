# Architecture Overview

Conduit is designed around a modular, component-based architecture that promotes separation of concerns, testability, and scalability. This page provides a high-level overview of the framework's architecture and design principles.

## Core Design Principles

### 1. Component-Based Architecture
- **Pluggable Components** - Functionality is encapsulated in self-contained components
- **Loose Coupling** - Components communicate through well-defined interfaces
- **Hot-Swappable** - Components can be added, removed, or updated at runtime
- **Dependency Injection** - Clean dependency management throughout

### 2. Message-Driven Communication
- **CQRS Pattern** - Commands for state changes, queries for data retrieval
- **Event Sourcing** - Events capture what happened in the system
- **Message Bus** - Central routing and processing of all messages
- **Asynchronous Processing** - Non-blocking message handling

### 3. Pipeline-Based Processing
- **Request Pipeline** - Configurable chain of behaviors for incoming requests
- **Response Pipeline** - Processing chain for outgoing responses
- **Cross-Cutting Concerns** - Authentication, logging, validation as pipeline behaviors
- **Composable Behaviors** - Mix and match behaviors as needed

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Application Layer                     │
├─────────────────────────────────────────────────────────────┤
│                         Gateway                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │Load Balancer│ │Rate Limiter │ │Circuit Break│           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                      Message Bus                            │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │   Router    │ │  Correlator │ │Flow Control │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                     Pipeline System                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │Request Chain│ │  Behaviors  │ │Response Chain│          │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                    Component System                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │ Component A │ │ Component B │ │ Component C │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                    Transport Layer                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │    HTTP     │ │     TCP     │ │    gRPC     │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                Infrastructure Services                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │Security/Auth│ │ Persistence │ │   Metrics   │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

## Core Modules

### 1. Gateway Module
**Purpose**: Entry point for all requests, provides load balancing, rate limiting, and circuit breaking.

**Key Components**:
- `Gateway` - Main gateway coordinator
- `RoutingTable` - Manages routing rules and destinations
- `TransportLoadBalancer` - Distributes load across transport instances
- `RateLimiter` - Token bucket-based rate limiting
- `CircuitBreaker` - Fault tolerance and failure isolation

### 2. Messaging Module
**Purpose**: Central message processing and routing system.

**Key Components**:
- `MessageBus` - Central message routing and processing
- `HandlerRegistry` - Registration and lookup of message handlers
- `MessageCorrelator` - Tracks message relationships and conversations
- `DeadLetterQueue` - Handles failed message processing
- `FlowController` - Manages message flow and backpressure

### 3. Pipeline Module
**Purpose**: Configurable processing chains for requests and responses.

**Key Components**:
- `PipelineBuilder` - Fluent API for building processing pipelines
- `PipelineStage` - Individual stages in the processing chain
- `BehaviorChain` - Linked list of behaviors
- `MapPipeline`, `FilterPipeline`, `BranchPipeline` - Specialized pipeline types

### 4. Component Module
**Purpose**: Plugin architecture for modular functionality.

**Key Components**:
- `AbstractPluggableComponent` - Base class for all components
- `ComponentRegistry` - Registration and lifecycle management
- `ComponentContainer` - Dependency injection container for components
- `ComponentFactory` - Factory for creating component instances

### 5. Transport Module
**Purpose**: Pluggable transport protocols for communication.

**Supported Transports**:
- **HTTP/HTTPS** - RESTful web services
- **TCP** - Raw TCP socket communication
- **UDP** - Connectionless datagram communication
- **gRPC** - High-performance RPC framework
- **ActiveMQ** - Enterprise message broker
- **ZeroMQ** - High-performance asynchronous messaging
- **WebSocket** - Real-time bidirectional communication

### 6. Security Module
**Purpose**: Authentication, authorization, and encryption services.

**Key Components**:
- `SecurityContext` - Current security context and principal
- `IAuthenticationProvider` - Pluggable authentication strategies
- `IEncryptionService` - Data encryption and decryption
- `AccessControl` - Role-based and policy-based authorization

## Message Flow

### 1. Request Processing Flow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Client    │───▶│   Gateway   │───▶│ Message Bus │
└─────────────┘    └─────────────┘    └─────────────┘
                          │                   │
                          ▼                   ▼
                   ┌─────────────┐    ┌─────────────┐
                   │Rate Limiting│    │   Router    │
                   └─────────────┘    └─────────────┘
                                             │
                                             ▼
                                    ┌─────────────┐
                                    │  Pipeline   │
                                    └─────────────┘
                                             │
                                             ▼
                                    ┌─────────────┐
                                    │ Component   │
                                    └─────────────┘
```

### 2. Component Message Handling

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Command   │───▶│   Handler   │───▶│   Result    │
└─────────────┘    └─────────────┘    └─────────────┘

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Query    │───▶│   Handler   │───▶│    Data     │
└─────────────┘    └─────────────┘    └─────────────┘

┌─────────────┐    ┌─────────────┐
│    Event    │───▶│   Handler   │
└─────────────┘    └─────────────┘
```

## Extensibility Points

### 1. Custom Components
Extend `AbstractPluggableComponent` to create new functionality:

```csharp
public class MyComponent : AbstractPluggableComponent
{
    public override IEnumerable<MessageHandlerRegistration> RegisterHandlers()
    {
        yield return MessageHandlerRegistration.ForCommand<MyCommand, MyResult>(HandleMyCommand);
    }
}
```

### 2. Pipeline Behaviors
Add cross-cutting concerns to the processing pipeline:

```csharp
public class LoggingBehavior : IPipelineBehavior
{
    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next)
    {
        // Log request
        var response = await next();
        // Log response
        return response;
    }
}
```

### 3. Custom Transports
Implement `ITransport` to add new communication protocols:

```csharp
public class MyCustomTransport : ITransport
{
    public async Task<TResponse> SendAsync<TResponse>(object message)
    {
        // Custom transport implementation
    }
}
```

### 4. Custom Authentication
Implement `IAuthenticationProvider` for custom auth strategies:

```csharp
public class MyAuthProvider : IAuthenticationProvider
{
    public async Task<AuthenticationResult> AuthenticateAsync(AuthenticationContext context)
    {
        // Custom authentication logic
    }
}
```

## Design Patterns Used

### 1. **Command Pattern**
- Messages are commands that encapsulate requests
- Handlers execute the commands
- Enables undo/redo, queuing, and logging

### 2. **Observer Pattern**
- Events notify multiple handlers
- Loose coupling between publishers and subscribers
- Enables reactive programming

### 3. **Chain of Responsibility**
- Pipeline behaviors form a processing chain
- Each behavior can handle or pass to the next
- Cross-cutting concerns as separate behaviors

### 4. **Factory Pattern**
- Component factory creates component instances
- Transport registry creates transport instances
- Consistent object creation patterns

### 5. **Decorator Pattern**
- Pipeline behaviors decorate handlers
- Transport decorators add functionality
- Non-intrusive enhancement of behavior

## Performance Considerations

### 1. **Asynchronous Processing**
- All I/O operations are async/await
- Non-blocking message processing
- Efficient resource utilization

### 2. **Connection Pooling**
- Transport connections are pooled
- Configurable pool sizes
- Automatic connection lifecycle management

### 3. **Message Batching**
- Batch processing for high-throughput scenarios
- Configurable batch sizes and timeouts
- Reduced overhead for bulk operations

### 4. **Caching**
- Component and handler caching
- Configuration caching
- Message correlation caching

## Monitoring and Observability

### 1. **Metrics Collection**
- Built-in performance counters
- Custom metrics support
- Prometheus integration

### 2. **Distributed Tracing**
- Message correlation IDs
- Request/response tracking
- Integration with tracing systems

### 3. **Health Checks**
- Component health monitoring
- Transport connectivity checks
- Configurable health endpoints

## Next Steps

- **[Component Development](Component-Development)** - Build custom components
- **[Pipeline System](Pipeline-System)** - Understand request/response processing
- **[Transport System](Transport-System)** - Communication protocols
- **[Security](Security)** - Authentication and authorization
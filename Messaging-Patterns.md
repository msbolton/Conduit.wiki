# Messaging Patterns

Conduit Framework implements the Command Query Responsibility Segregation (CQRS) pattern as its core messaging architecture. This guide covers the three fundamental message types: Commands, Queries, and Events, along with their usage patterns and best practices.

## Core Messaging Architecture

### CQRS Overview

Command Query Responsibility Segregation (CQRS) separates read and write operations into distinct models:

```
┌─────────────────┐    ┌─────────────────┐
│   Command Side  │    │   Query Side    │
│  (Write Model)  │    │  (Read Model)   │
├─────────────────┤    ├─────────────────┤
│   Commands      │    │    Queries      │
│   (Actions)     │    │   (Questions)   │
├─────────────────┤    ├─────────────────┤
│ Command Handlers│    │ Query Handlers  │
├─────────────────┤    ├─────────────────┤
│  Write Database │    │ Read Database   │
└─────────────────┘    └─────────────────┘
         │                       ▲
         ▼                       │
    ┌─────────────────────────────┐
    │        Events               │
    │   (What Happened)           │
    │                            │
    │ ┌─────────┐ ┌─────────┐    │
    │ │Handler 1│ │Handler 2│    │
    │ └─────────┘ └─────────┘    │
    └─────────────────────────────┘
```

### Message Flow

1. **Commands** → Single handler → Perform action → Publish events
2. **Queries** → Single handler → Return data
3. **Events** → Multiple handlers → React to changes

## Commands

Commands represent **intentions** to change the system state. They are imperative and directed at a single handler.

### Command Characteristics

- **Intent-based** - Express what the user wants to do
- **One handler** - Exactly one command handler per command type
- **State changing** - Modify system state
- **Can fail** - May be rejected due to business rules
- **Return results** - Can return success/failure information

### Command Interface

```csharp
using Conduit.Api;

// Command with result
public interface ICommand<TResult>
{
    // Marker interface - no members required
}

// Command without result
public interface ICommand : ICommand<Unit>
{
    // Marker interface for commands that don't return data
}
```

### Command Examples

#### Simple Command

```csharp
public class CreateOrderCommand : ICommand<OrderCreatedResult>
{
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
    public ShippingAddress ShippingAddress { get; set; } = new();
    public PaymentMethod PaymentMethod { get; set; } = new();
}

public class OrderCreatedResult
{
    public Guid OrderId { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

#### Command Without Result

```csharp
public class SendNotificationCommand : ICommand
{
    public string UserId { get; set; } = string.Empty;
    public string Message { get; set; } = string.Empty;
    public NotificationType Type { get; set; }
}
```

#### Complex Command with Validation

```csharp
public class TransferMoneyCommand : ICommand<TransferResult>
{
    [Required]
    public string FromAccountId { get; set; } = string.Empty;

    [Required]
    public string ToAccountId { get; set; } = string.Empty;

    [Range(0.01, double.MaxValue)]
    public decimal Amount { get; set; }

    public string Reference { get; set; } = string.Empty;

    // Business validation
    public void Validate()
    {
        if (FromAccountId == ToAccountId)
            throw new BusinessRuleException("Cannot transfer to the same account");

        if (Amount <= 0)
            throw new BusinessRuleException("Transfer amount must be positive");
    }
}
```

### Command Handlers

Command handlers contain the business logic to process commands:

```csharp
using Conduit.Api;

public class CreateOrderHandler : ICommandHandler<CreateOrderCommand, OrderCreatedResult>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IInventoryService _inventoryService;
    private readonly IPaymentService _paymentService;
    private readonly IMessageBus _messageBus;
    private readonly ILogger<CreateOrderHandler> _logger;

    public CreateOrderHandler(
        IOrderRepository orderRepository,
        IInventoryService inventoryService,
        IPaymentService paymentService,
        IMessageBus messageBus,
        ILogger<CreateOrderHandler> logger)
    {
        _orderRepository = orderRepository;
        _inventoryService = inventoryService;
        _paymentService = paymentService;
        _messageBus = messageBus;
        _logger = logger;
    }

    public async Task<OrderCreatedResult> HandleAsync(
        CreateOrderCommand command,
        CancellationToken cancellationToken)
    {
        try
        {
            // 1. Validate business rules
            await ValidateOrderAsync(command, cancellationToken);

            // 2. Check inventory availability
            await _inventoryService.ReserveItemsAsync(command.Items, cancellationToken);

            // 3. Process payment
            var paymentResult = await _paymentService.ChargeAsync(
                command.PaymentMethod,
                CalculateTotalAmount(command.Items),
                cancellationToken);

            // 4. Create order entity
            var order = new Order
            {
                Id = Guid.NewGuid(),
                CustomerId = command.CustomerId,
                Items = command.Items.ToList(),
                ShippingAddress = command.ShippingAddress,
                PaymentId = paymentResult.PaymentId,
                Status = OrderStatus.Confirmed,
                CreatedAt = DateTime.UtcNow
            };

            // 5. Save to repository
            await _orderRepository.CreateAsync(order, cancellationToken);

            // 6. Publish domain events
            await _messageBus.PublishAsync(new OrderCreatedEvent
            {
                OrderId = order.Id,
                CustomerId = order.CustomerId,
                TotalAmount = order.TotalAmount,
                CreatedAt = order.CreatedAt
            }, cancellationToken);

            await _messageBus.PublishAsync(new InventoryReservedEvent
            {
                OrderId = order.Id,
                Items = order.Items
            }, cancellationToken);

            _logger.LogInformation("Order {OrderId} created for customer {CustomerId}",
                order.Id, order.CustomerId);

            return new OrderCreatedResult
            {
                OrderId = order.Id,
                OrderNumber = order.OrderNumber,
                TotalAmount = order.TotalAmount,
                CreatedAt = order.CreatedAt
            };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create order for customer {CustomerId}",
                command.CustomerId);

            // Compensating actions
            await CompensateFailedOrderAsync(command, cancellationToken);

            throw;
        }
    }

    private async Task ValidateOrderAsync(CreateOrderCommand command, CancellationToken cancellationToken)
    {
        if (!command.Items.Any())
            throw new BusinessRuleException("Order must contain at least one item");

        // Additional business validation...
    }

    private decimal CalculateTotalAmount(List<OrderItem> items)
    {
        return items.Sum(item => item.Price * item.Quantity);
    }

    private async Task CompensateFailedOrderAsync(CreateOrderCommand command, CancellationToken cancellationToken)
    {
        // Release reserved inventory, cancel payments, etc.
    }
}
```

### Sending Commands

```csharp
// Inject IMessageBus into your service/controller
public class OrderController : ControllerBase
{
    private readonly IMessageBus _messageBus;

    public OrderController(IMessageBus messageBus)
    {
        _messageBus = messageBus;
    }

    [HttpPost("orders")]
    public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
    {
        try
        {
            var command = new CreateOrderCommand
            {
                CustomerId = request.CustomerId,
                Items = request.Items,
                ShippingAddress = request.ShippingAddress,
                PaymentMethod = request.PaymentMethod
            };

            var result = await _messageBus.SendAsync(command);

            return Ok(new
            {
                OrderId = result.OrderId,
                OrderNumber = result.OrderNumber,
                Message = "Order created successfully"
            });
        }
        catch (BusinessRuleException ex)
        {
            return BadRequest(ex.Message);
        }
        catch (Exception ex)
        {
            return StatusCode(500, "An error occurred while creating the order");
        }
    }
}
```

## Queries

Queries represent **questions** about the current system state. They are read-only and return data without side effects.

### Query Characteristics

- **Read-only** - Never modify system state
- **Idempotent** - Multiple executions yield same result
- **One handler** - Exactly one query handler per query type
- **Cacheable** - Results can be cached safely
- **Fast** - Optimized for read performance

### Query Interface

```csharp
using Conduit.Api;

public interface IQuery<TResult>
{
    // Marker interface - no members required
}
```

### Query Examples

#### Simple Query

```csharp
public class GetOrderQuery : IQuery<OrderDto>
{
    public Guid OrderId { get; set; }
}

public class OrderDto
{
    public Guid Id { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItemDto> Items { get; set; } = new();
    public OrderStatus Status { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

#### Complex Query with Filters

```csharp
public class SearchOrdersQuery : IQuery<PagedResult<OrderSummaryDto>>
{
    public string? CustomerId { get; set; }
    public OrderStatus? Status { get; set; }
    public DateTime? FromDate { get; set; }
    public DateTime? ToDate { get; set; }
    public decimal? MinAmount { get; set; }
    public decimal? MaxAmount { get; set; }
    public string? SearchTerm { get; set; }

    // Pagination
    public int PageNumber { get; set; } = 1;
    public int PageSize { get; set; } = 20;

    // Sorting
    public string SortBy { get; set; } = "CreatedAt";
    public SortDirection SortDirection { get; set; } = SortDirection.Descending;
}

public class PagedResult<T>
{
    public List<T> Items { get; set; } = new();
    public int TotalCount { get; set; }
    public int PageNumber { get; set; }
    public int PageSize { get; set; }
    public int TotalPages => (int)Math.Ceiling((double)TotalCount / PageSize);
    public bool HasNextPage => PageNumber < TotalPages;
    public bool HasPreviousPage => PageNumber > 1;
}
```

### Query Handlers

Query handlers retrieve and format data for consumption:

```csharp
public class GetOrderHandler : IQueryHandler<GetOrderQuery, OrderDto>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    private readonly ILogger<GetOrderHandler> _logger;

    public GetOrderHandler(
        IOrderRepository orderRepository,
        IMapper mapper,
        ILogger<GetOrderHandler> logger)
    {
        _orderRepository = orderRepository;
        _mapper = mapper;
        _logger = logger;
    }

    public async Task<OrderDto> HandleAsync(GetOrderQuery query, CancellationToken cancellationToken)
    {
        _logger.LogDebug("Retrieving order {OrderId}", query.OrderId);

        var order = await _orderRepository.GetByIdAsync(query.OrderId, cancellationToken);

        if (order == null)
        {
            throw new OrderNotFoundException(query.OrderId);
        }

        return _mapper.Map<OrderDto>(order);
    }
}

public class SearchOrdersHandler : IQueryHandler<SearchOrdersQuery, PagedResult<OrderSummaryDto>>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    private readonly IMemoryCache _cache;
    private readonly ILogger<SearchOrdersHandler> _logger;

    public SearchOrdersHandler(
        IOrderRepository orderRepository,
        IMapper mapper,
        IMemoryCache cache,
        ILogger<SearchOrdersHandler> logger)
    {
        _orderRepository = orderRepository;
        _mapper = mapper;
        _cache = cache;
        _logger = logger;
    }

    public async Task<PagedResult<OrderSummaryDto>> HandleAsync(
        SearchOrdersQuery query,
        CancellationToken cancellationToken)
    {
        // Create cache key based on query parameters
        var cacheKey = CreateCacheKey(query);

        // Try to get from cache first
        if (_cache.TryGetValue(cacheKey, out PagedResult<OrderSummaryDto>? cachedResult))
        {
            _logger.LogDebug("Returning cached search results for key {CacheKey}", cacheKey);
            return cachedResult!;
        }

        _logger.LogDebug("Searching orders with filters: {@Query}", query);

        // Build query specification
        var specification = CreateSpecification(query);

        // Execute query
        var orders = await _orderRepository.SearchAsync(
            specification,
            query.PageNumber,
            query.PageSize,
            query.SortBy,
            query.SortDirection,
            cancellationToken);

        var totalCount = await _orderRepository.CountAsync(specification, cancellationToken);

        // Map to DTOs
        var orderDtos = _mapper.Map<List<OrderSummaryDto>>(orders);

        var result = new PagedResult<OrderSummaryDto>
        {
            Items = orderDtos,
            TotalCount = totalCount,
            PageNumber = query.PageNumber,
            PageSize = query.PageSize
        };

        // Cache the result
        _cache.Set(cacheKey, result, TimeSpan.FromMinutes(5));

        return result;
    }

    private string CreateCacheKey(SearchOrdersQuery query)
    {
        return $"orders:search:{query.GetHashCode()}";
    }

    private ISpecification<Order> CreateSpecification(SearchOrdersQuery query)
    {
        var spec = new OrderSpecification();

        if (!string.IsNullOrEmpty(query.CustomerId))
            spec.And(o => o.CustomerId == query.CustomerId);

        if (query.Status.HasValue)
            spec.And(o => o.Status == query.Status.Value);

        if (query.FromDate.HasValue)
            spec.And(o => o.CreatedAt >= query.FromDate.Value);

        if (query.ToDate.HasValue)
            spec.And(o => o.CreatedAt <= query.ToDate.Value);

        if (query.MinAmount.HasValue)
            spec.And(o => o.TotalAmount >= query.MinAmount.Value);

        if (query.MaxAmount.HasValue)
            spec.And(o => o.TotalAmount <= query.MaxAmount.Value);

        if (!string.IsNullOrEmpty(query.SearchTerm))
            spec.And(o => o.OrderNumber.Contains(query.SearchTerm) ||
                         o.CustomerName.Contains(query.SearchTerm));

        return spec;
    }
}
```

### Executing Queries

```csharp
public class OrderController : ControllerBase
{
    private readonly IMessageBus _messageBus;

    [HttpGet("orders/{id}")]
    public async Task<IActionResult> GetOrder(Guid id)
    {
        try
        {
            var query = new GetOrderQuery { OrderId = id };
            var result = await _messageBus.QueryAsync(query);

            return Ok(result);
        }
        catch (OrderNotFoundException)
        {
            return NotFound();
        }
    }

    [HttpGet("orders")]
    public async Task<IActionResult> SearchOrders([FromQuery] SearchOrdersQuery query)
    {
        var result = await _messageBus.QueryAsync(query);

        return Ok(new
        {
            Data = result.Items,
            Pagination = new
            {
                result.TotalCount,
                result.PageNumber,
                result.PageSize,
                result.TotalPages,
                result.HasNextPage,
                result.HasPreviousPage
            }
        });
    }
}
```

## Events

Events represent **facts** about what has happened in the system. They are immutable and can have multiple handlers.

### Event Characteristics

- **Past tense** - Describe what already happened
- **Immutable** - Cannot be changed after creation
- **Multiple handlers** - Many components can react to events
- **Fire and forget** - Publishers don't wait for handlers
- **Eventually consistent** - Handlers may process asynchronously

### Event Interface

```csharp
using Conduit.Api;

public interface IEvent
{
    // Marker interface - no members required
}
```

### Event Examples

#### Domain Event

```csharp
public class OrderCreatedEvent : IEvent
{
    public Guid OrderId { get; set; }
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
}
```

#### Integration Event

```csharp
public class CustomerRegisteredEvent : IEvent
{
    public Guid CustomerId { get; set; }
    public string Email { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime RegisteredAt { get; set; }
    public string RegistrationSource { get; set; } = string.Empty;
}
```

#### System Event

```csharp
public class ComponentAttachedEvent : IEvent
{
    public string ComponentId { get; set; } = string.Empty;
    public string ComponentName { get; set; } = string.Empty;
    public string Version { get; set; } = string.Empty;
    public DateTime AttachedAt { get; set; }
    public TimeSpan AttachmentDuration { get; set; }
}
```

### Event Handlers

Event handlers react to events and perform side effects:

```csharp
// Email notification handler
public class OrderCreatedEmailHandler : IEventHandler<OrderCreatedEvent>
{
    private readonly IEmailService _emailService;
    private readonly ICustomerRepository _customerRepository;
    private readonly ILogger<OrderCreatedEmailHandler> _logger;

    public OrderCreatedEmailHandler(
        IEmailService emailService,
        ICustomerRepository customerRepository,
        ILogger<OrderCreatedEmailHandler> logger)
    {
        _emailService = emailService;
        _customerRepository = customerRepository;
        _logger = logger;
    }

    public async Task HandleAsync(OrderCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Sending order confirmation email for order {OrderId}",
                eventMessage.OrderId);

            // Get customer details
            var customer = await _customerRepository.GetByIdAsync(
                eventMessage.CustomerId, cancellationToken);

            if (customer == null)
            {
                _logger.LogWarning("Customer {CustomerId} not found for order {OrderId}",
                    eventMessage.CustomerId, eventMessage.OrderId);
                return;
            }

            // Send confirmation email
            await _emailService.SendOrderConfirmationAsync(new OrderConfirmationEmail
            {
                To = customer.Email,
                CustomerName = customer.FullName,
                OrderId = eventMessage.OrderId,
                OrderNumber = eventMessage.OrderNumber,
                Items = eventMessage.Items,
                TotalAmount = eventMessage.TotalAmount,
                OrderDate = eventMessage.CreatedAt
            }, cancellationToken);

            _logger.LogInformation("Order confirmation email sent for order {OrderId}",
                eventMessage.OrderId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to send order confirmation email for order {OrderId}",
                eventMessage.OrderId);

            // Don't throw - email failure shouldn't break order processing
            // Could publish a EmailFailedEvent for retry logic
        }
    }
}

// Inventory update handler
public class OrderCreatedInventoryHandler : IEventHandler<OrderCreatedEvent>
{
    private readonly IInventoryService _inventoryService;
    private readonly ILogger<OrderCreatedInventoryHandler> _logger;

    public OrderCreatedInventoryHandler(
        IInventoryService inventoryService,
        ILogger<OrderCreatedInventoryHandler> logger)
    {
        _inventoryService = inventoryService;
        _logger = logger;
    }

    public async Task HandleAsync(OrderCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Updating inventory for order {OrderId}", eventMessage.OrderId);

            // Update inventory counts
            foreach (var item in eventMessage.Items)
            {
                await _inventoryService.DecrementStockAsync(
                    item.ProductId,
                    item.Quantity,
                    cancellationToken);
            }

            _logger.LogInformation("Inventory updated for order {OrderId}", eventMessage.OrderId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to update inventory for order {OrderId}",
                eventMessage.OrderId);

            // This is critical - might want to compensate or alert
            throw;
        }
    }
}

// Analytics handler
public class OrderCreatedAnalyticsHandler : IEventHandler<OrderCreatedEvent>
{
    private readonly IAnalyticsService _analyticsService;
    private readonly ILogger<OrderCreatedAnalyticsHandler> _logger;

    public OrderCreatedAnalyticsHandler(
        IAnalyticsService analyticsService,
        ILogger<OrderCreatedAnalyticsHandler> logger)
    {
        _analyticsService = analyticsService;
        _logger = logger;
    }

    public async Task HandleAsync(OrderCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        try
        {
            // Track order analytics
            await _analyticsService.TrackEventAsync("order.created", new
            {
                OrderId = eventMessage.OrderId,
                CustomerId = eventMessage.CustomerId,
                TotalAmount = eventMessage.TotalAmount,
                ItemCount = eventMessage.Items.Count,
                Timestamp = eventMessage.CreatedAt
            }, cancellationToken);

            // Update customer metrics
            await _analyticsService.UpdateCustomerMetricsAsync(
                eventMessage.CustomerId,
                eventMessage.TotalAmount,
                cancellationToken);

        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to track analytics for order {OrderId}",
                eventMessage.OrderId);

            // Analytics failure is not critical
        }
    }
}
```

### Publishing Events

```csharp
// In command handlers
public async Task<OrderCreatedResult> HandleAsync(CreateOrderCommand command, CancellationToken cancellationToken)
{
    // ... business logic ...

    // Publish domain event
    await _messageBus.PublishAsync(new OrderCreatedEvent
    {
        OrderId = order.Id,
        CustomerId = order.CustomerId,
        Items = order.Items,
        TotalAmount = order.TotalAmount,
        CreatedAt = order.CreatedAt,
        OrderNumber = order.OrderNumber
    }, cancellationToken);

    // ... continue processing ...
}

// Manual publishing
public class OrderService
{
    private readonly IMessageBus _messageBus;

    public async Task CancelOrderAsync(Guid orderId, string reason)
    {
        // ... cancel order logic ...

        await _messageBus.PublishAsync(new OrderCancelledEvent
        {
            OrderId = orderId,
            Reason = reason,
            CancelledAt = DateTime.UtcNow
        });
    }
}
```

## Message Bus

The Message Bus is the central hub that routes and processes all messages:

### IMessageBus Interface

```csharp
public interface IMessageBus
{
    // Commands
    Task<TResult> SendAsync<TResult>(ICommand<TResult> command, CancellationToken cancellationToken = default);
    Task SendAsync(ICommand command, CancellationToken cancellationToken = default);

    // Queries
    Task<TResult> QueryAsync<TResult>(IQuery<TResult> query, CancellationToken cancellationToken = default);

    // Events
    Task PublishAsync<TEvent>(TEvent eventMessage, CancellationToken cancellationToken = default) where TEvent : IEvent;
}
```

### Using the Message Bus

```csharp
public class OrderService
{
    private readonly IMessageBus _messageBus;

    public OrderService(IMessageBus messageBus)
    {
        _messageBus = messageBus;
    }

    public async Task<OrderDto> CreateOrderAsync(CreateOrderRequest request)
    {
        // 1. Send command
        var result = await _messageBus.SendAsync(new CreateOrderCommand
        {
            CustomerId = request.CustomerId,
            Items = request.Items,
            ShippingAddress = request.ShippingAddress,
            PaymentMethod = request.PaymentMethod
        });

        // 2. Query the created order
        var order = await _messageBus.QueryAsync(new GetOrderQuery
        {
            OrderId = result.OrderId
        });

        return order;
    }

    public async Task<PagedResult<OrderSummaryDto>> SearchOrdersAsync(SearchCriteria criteria)
    {
        // Execute query
        return await _messageBus.QueryAsync(new SearchOrdersQuery
        {
            CustomerId = criteria.CustomerId,
            Status = criteria.Status,
            FromDate = criteria.FromDate,
            ToDate = criteria.ToDate,
            PageNumber = criteria.PageNumber,
            PageSize = criteria.PageSize
        });
    }
}
```

## Message Correlation

### Correlation IDs

Conduit automatically manages correlation IDs to track related messages:

```csharp
public class OrderCreatedEvent : IEvent
{
    public Guid OrderId { get; set; }
    // ... other properties ...

    // Correlation metadata (automatically managed)
    public string CorrelationId { get; set; } = string.Empty;
    public string CausationId { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; }
}
```

### Message Metadata

Access correlation information in handlers:

```csharp
public class OrderCreatedHandler : IEventHandler<OrderCreatedEvent>
{
    public async Task HandleAsync(OrderCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        // Access message metadata
        var context = MessageContext.Current;

        _logger.LogInformation(
            "Processing event {EventType} with correlation {CorrelationId} and causation {CausationId}",
            eventMessage.GetType().Name,
            context.CorrelationId,
            context.CausationId);

        // ... handle the event ...
    }
}
```

## Error Handling

### Command Error Handling

```csharp
try
{
    var result = await _messageBus.SendAsync(command);
    return Ok(result);
}
catch (ValidationException ex)
{
    return BadRequest(ex.Errors);
}
catch (BusinessRuleException ex)
{
    return BadRequest(ex.Message);
}
catch (UnauthorizedAccessException)
{
    return Unauthorized();
}
catch (Exception ex)
{
    _logger.LogError(ex, "Unexpected error processing command {CommandType}",
        command.GetType().Name);
    return StatusCode(500, "An unexpected error occurred");
}
```

### Event Handler Error Handling

```csharp
public class ResilientEventHandler : IEventHandler<OrderCreatedEvent>
{
    public async Task HandleAsync(OrderCreatedEvent eventMessage, CancellationToken cancellationToken)
    {
        try
        {
            // Process event
            await ProcessEventAsync(eventMessage, cancellationToken);
        }
        catch (TransientException ex)
        {
            // Log and let retry mechanism handle it
            _logger.LogWarning(ex, "Transient error processing event, will retry");
            throw;
        }
        catch (PermanentException ex)
        {
            // Log error and don't retry
            _logger.LogError(ex, "Permanent error processing event, will not retry");

            // Optionally publish a failure event
            await _messageBus.PublishAsync(new EventProcessingFailedEvent
            {
                OriginalEventType = eventMessage.GetType().Name,
                ErrorMessage = ex.Message,
                FailedAt = DateTime.UtcNow
            });
        }
    }
}
```

## Best Practices

### Command Design
- **Make them expressive** - Use clear, business-focused names
- **Include all necessary data** - Commands should be self-contained
- **Validate early** - Check business rules before processing
- **Return meaningful results** - Include useful feedback data

### Query Design
- **Optimize for reading** - Design DTOs for consumption, not storage
- **Use pagination** - Always paginate large result sets
- **Enable caching** - Make queries cacheable when possible
- **Support filtering** - Provide flexible search capabilities

### Event Design
- **Use past tense** - Events describe what happened
- **Include context** - Provide enough data for handlers
- **Keep them immutable** - Never modify events after creation
- **Version carefully** - Plan for event schema evolution

### Handler Design
- **Single responsibility** - One concern per handler
- **Idempotent** - Handle duplicate messages gracefully
- **Fast failure** - Fail fast for invalid inputs
- **Proper logging** - Log important business events

## Performance Considerations

### Optimization Strategies
- **Command batching** - Process multiple related commands together
- **Query caching** - Cache frequently accessed data
- **Event streaming** - Use event streams for high-throughput scenarios
- **Async processing** - Process events asynchronously when possible

### Monitoring and Metrics
- **Message throughput** - Monitor messages per second
- **Handler latency** - Track processing times
- **Error rates** - Monitor failure percentages
- **Queue depths** - Watch for processing backlogs

## Next Steps

- **[Pipeline System](Pipeline-System)** - Understand message processing pipeline
- **[Component System](Component-System)** - Learn about component architecture
- **[Transport System](Transport-System)** - Explore transport protocols
- **[Security](Security)** - Secure your messaging patterns
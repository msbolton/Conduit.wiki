# Transport System

The Conduit Framework provides a pluggable transport system that enables communication over multiple protocols. The framework supports HTTP, TCP, UDP, gRPC, ActiveMQ, ZeroMQ, and WebSocket transports, allowing you to choose the most appropriate protocol for your use case.

## Core Architecture

### Transport Abstraction

All transports implement the `ITransport` interface, providing a consistent API regardless of the underlying protocol:

```csharp
public interface ITransport : IDisposable
{
    string Name { get; }
    TransportType Type { get; }
    TransportState State { get; }
    ConnectionPoolSettings PoolSettings { get; }

    Task StartAsync(CancellationToken cancellationToken = default);
    Task StopAsync(CancellationToken cancellationToken = default);

    Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default);
    Task SendAsync(object message, CancellationToken cancellationToken = default);

    Task<ITransportConnection> GetConnectionAsync(CancellationToken cancellationToken = default);
    Task ReleaseConnectionAsync(ITransportConnection connection);

    event EventHandler<TransportEventArgs> TransportEvent;
}
```

### Transport Types

```csharp
public enum TransportType
{
    Http,
    Tcp,
    Udp,
    Grpc,
    ActiveMq,
    ZeroMq,
    WebSocket,
    InMemory // For testing
}

public enum TransportState
{
    Stopped,
    Starting,
    Running,
    Stopping,
    Faulted
}
```

### Connection Management

The framework provides sophisticated connection pooling and lifecycle management:

```
┌─────────────────┐
│   Transport     │
│    Manager      │
└─────────────────┘
         │
         ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Connection     │───▶│  Connection     │───▶│  Connection     │
│    Pool         │    │    Factory      │    │   Monitor       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐
│   Physical      │
│  Connections    │
└─────────────────┘
```

## HTTP Transport

The HTTP transport provides RESTful communication capabilities with full HTTP/HTTPS support.

### Configuration

```yaml
conduit:
  transports:
    http:
      enabled: true
      host: "localhost"
      port: 8080
      enableHttps: false
      certificate:
        path: "/path/to/cert.pfx"
        password: "password"
      compression:
        enabled: true
        level: "Optimal"
      cors:
        enabled: true
        allowedOrigins:
          - "https://example.com"
          - "https://app.example.com"
        allowedMethods: ["GET", "POST", "PUT", "DELETE"]
        allowedHeaders: ["Content-Type", "Authorization"]
      requestTimeout: 30000
      maxRequestSize: 10485760 # 10MB
```

### HTTP Transport Implementation

```csharp
public class HttpTransport : ITransport
{
    private readonly HttpTransportSettings _settings;
    private readonly ILogger<HttpTransport> _logger;
    private readonly HttpClient _httpClient;
    private readonly IServiceProvider _serviceProvider;

    public string Name => "HTTP";
    public TransportType Type => TransportType.Http;
    public TransportState State { get; private set; }

    public HttpTransport(
        HttpTransportSettings settings,
        ILogger<HttpTransport> logger,
        IHttpClientFactory httpClientFactory,
        IServiceProvider serviceProvider)
    {
        _settings = settings;
        _logger = logger;
        _httpClient = httpClientFactory.CreateClient("ConduitHttp");
        _serviceProvider = serviceProvider;
        State = TransportState.Stopped;
    }

    public async Task StartAsync(CancellationToken cancellationToken = default)
    {
        State = TransportState.Starting;

        try
        {
            _logger.LogInformation("Starting HTTP transport on {Host}:{Port}",
                _settings.Host, _settings.Port);

            // Configure HTTP client
            ConfigureHttpClient();

            // Start HTTP server if acting as server
            if (_settings.IsServer)
            {
                await StartHttpServerAsync(cancellationToken);
            }

            State = TransportState.Running;
            _logger.LogInformation("HTTP transport started successfully");
        }
        catch (Exception ex)
        {
            State = TransportState.Faulted;
            _logger.LogError(ex, "Failed to start HTTP transport");
            throw;
        }
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        if (State != TransportState.Running)
            throw new InvalidOperationException("Transport is not running");

        try
        {
            var request = CreateHttpRequest(message);
            var response = await _httpClient.SendAsync(request, cancellationToken);

            response.EnsureSuccessStatusCode();

            var content = await response.Content.ReadAsStringAsync(cancellationToken);
            return JsonSerializer.Deserialize<TResponse>(content)!;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to send HTTP message");
            throw;
        }
    }

    private void ConfigureHttpClient()
    {
        _httpClient.BaseAddress = new Uri($"{(_settings.EnableHttps ? "https" : "http")}://{_settings.Host}:{_settings.Port}");
        _httpClient.Timeout = TimeSpan.FromMilliseconds(_settings.RequestTimeout);

        // Add default headers
        _httpClient.DefaultRequestHeaders.Add("User-Agent", "Conduit-Framework/1.0");
        _httpClient.DefaultRequestHeaders.Add("Accept", "application/json");
    }

    private HttpRequestMessage CreateHttpRequest(object message)
    {
        var messageType = message.GetType();
        var httpMethod = GetHttpMethod(messageType);
        var endpoint = GetEndpoint(messageType);

        var request = new HttpRequestMessage(httpMethod, endpoint);

        if (httpMethod == HttpMethod.Post || httpMethod == HttpMethod.Put)
        {
            var json = JsonSerializer.Serialize(message);
            request.Content = new StringContent(json, Encoding.UTF8, "application/json");
        }

        return request;
    }

    private HttpMethod GetHttpMethod(Type messageType)
    {
        // Check for HTTP method attributes
        var httpMethodAttribute = messageType.GetCustomAttribute<HttpMethodAttribute>();
        if (httpMethodAttribute != null)
        {
            return new HttpMethod(httpMethodAttribute.Method);
        }

        // Default based on message type
        if (typeof(ICommand).IsAssignableFrom(messageType))
            return HttpMethod.Post;

        if (typeof(IQuery).IsAssignableFrom(messageType))
            return HttpMethod.Get;

        return HttpMethod.Post;
    }

    private string GetEndpoint(Type messageType)
    {
        var routeAttribute = messageType.GetCustomAttribute<RouteAttribute>();
        if (routeAttribute != null)
        {
            return routeAttribute.Template;
        }

        // Generate default endpoint from message type name
        var name = messageType.Name;
        if (name.EndsWith("Command") || name.EndsWith("Query"))
        {
            name = name.Substring(0, name.LastIndexOf(name.EndsWith("Command") ? "Command" : "Query"));
        }

        return $"/api/{name.ToLowerInvariant()}";
    }
}

// Attributes for HTTP configuration
[AttributeUsage(AttributeTargets.Class)]
public class HttpMethodAttribute : Attribute
{
    public string Method { get; }

    public HttpMethodAttribute(string method)
    {
        Method = method;
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class RouteAttribute : Attribute
{
    public string Template { get; }

    public RouteAttribute(string template)
    {
        Template = template;
    }
}
```

### HTTP Usage Examples

```csharp
// Marking commands and queries for HTTP routing
[HttpMethod("POST")]
[Route("/api/orders")]
public class CreateOrderCommand : ICommand<OrderCreatedResult>
{
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
}

[HttpMethod("GET")]
[Route("/api/orders/{id}")]
public class GetOrderQuery : IQuery<OrderDto>
{
    public Guid Id { get; set; }
}

// Using HTTP transport
public class OrderController : ControllerBase
{
    private readonly ITransport _httpTransport;

    public OrderController(ITransportFactory transportFactory)
    {
        _httpTransport = transportFactory.GetTransport("HTTP");
    }

    [HttpPost("orders")]
    public async Task<IActionResult> CreateOrder(CreateOrderCommand command)
    {
        var result = await _httpTransport.SendAsync<OrderCreatedResult>(command);
        return Ok(result);
    }

    [HttpGet("orders/{id}")]
    public async Task<IActionResult> GetOrder(Guid id)
    {
        var query = new GetOrderQuery { Id = id };
        var result = await _httpTransport.SendAsync<OrderDto>(query);
        return Ok(result);
    }
}
```

## TCP Transport

The TCP transport provides reliable, connection-oriented communication with custom framing protocols.

### Configuration

```yaml
conduit:
  transports:
    tcp:
      enabled: true
      host: "0.0.0.0"
      port: 8181
      isServer: true
      frameProtocol: "LengthPrefixed" # or "Delimited"
      delimiter: "\r\n"
      maxFrameSize: 1048576 # 1MB
      keepAlive:
        enabled: true
        interval: 30000
        timeout: 5000
      connectionPool:
        minConnections: 5
        maxConnections: 100
        connectionTimeout: 30000
      ssl:
        enabled: false
        certificatePath: "/path/to/cert.pfx"
        certificatePassword: "password"
```

### TCP Transport Implementation

```csharp
public class TcpTransport : ITransport
{
    private readonly TcpTransportSettings _settings;
    private readonly IConnectionPool<TcpConnection> _connectionPool;
    private readonly IFrameProtocol _frameProtocol;
    private readonly ILogger<TcpTransport> _logger;
    private TcpListener? _tcpListener;

    public string Name => "TCP";
    public TransportType Type => TransportType.Tcp;
    public TransportState State { get; private set; }

    public TcpTransport(
        TcpTransportSettings settings,
        IConnectionPool<TcpConnection> connectionPool,
        IFrameProtocolFactory frameProtocolFactory,
        ILogger<TcpTransport> logger)
    {
        _settings = settings;
        _connectionPool = connectionPool;
        _frameProtocol = frameProtocolFactory.Create(_settings.FrameProtocol);
        _logger = logger;
        State = TransportState.Stopped;
    }

    public async Task StartAsync(CancellationToken cancellationToken = default)
    {
        State = TransportState.Starting;

        try
        {
            if (_settings.IsServer)
            {
                await StartTcpServerAsync(cancellationToken);
            }
            else
            {
                await InitializeConnectionPoolAsync(cancellationToken);
            }

            State = TransportState.Running;
            _logger.LogInformation("TCP transport started on {Host}:{Port}", _settings.Host, _settings.Port);
        }
        catch (Exception ex)
        {
            State = TransportState.Faulted;
            _logger.LogError(ex, "Failed to start TCP transport");
            throw;
        }
    }

    private async Task StartTcpServerAsync(CancellationToken cancellationToken)
    {
        var endpoint = new IPEndPoint(IPAddress.Parse(_settings.Host), _settings.Port);
        _tcpListener = new TcpListener(endpoint);
        _tcpListener.Start();

        _logger.LogInformation("TCP server listening on {Endpoint}", endpoint);

        // Start accepting connections
        _ = Task.Run(async () => await AcceptConnectionsAsync(cancellationToken), cancellationToken);
    }

    private async Task AcceptConnectionsAsync(CancellationToken cancellationToken)
    {
        while (!cancellationToken.IsCancellationRequested && _tcpListener != null)
        {
            try
            {
                var tcpClient = await _tcpListener.AcceptTcpClientAsync();
                _logger.LogDebug("Accepted TCP connection from {RemoteEndpoint}",
                    tcpClient.Client.RemoteEndPoint);

                // Handle connection in background
                _ = Task.Run(async () => await HandleConnectionAsync(tcpClient, cancellationToken), cancellationToken);
            }
            catch (ObjectDisposedException)
            {
                // Server stopped
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error accepting TCP connection");
            }
        }
    }

    private async Task HandleConnectionAsync(TcpClient tcpClient, CancellationToken cancellationToken)
    {
        var connection = new TcpConnection(tcpClient, _frameProtocol, _logger);

        try
        {
            await connection.StartAsync(cancellationToken);

            while (connection.IsConnected && !cancellationToken.IsCancellationRequested)
            {
                var frame = await connection.ReceiveFrameAsync(cancellationToken);
                if (frame != null)
                {
                    // Process the message
                    await ProcessIncomingMessageAsync(frame, connection, cancellationToken);
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error handling TCP connection");
        }
        finally
        {
            await connection.CloseAsync();
        }
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        var connection = await _connectionPool.AcquireAsync(cancellationToken);

        try
        {
            var messageBytes = SerializeMessage(message);
            var frame = _frameProtocol.CreateFrame(messageBytes);

            await connection.SendFrameAsync(frame, cancellationToken);

            // Wait for response
            var responseFrame = await connection.ReceiveFrameAsync(cancellationToken);
            var responseBytes = _frameProtocol.ExtractPayload(responseFrame);

            return DeserializeMessage<TResponse>(responseBytes);
        }
        finally
        {
            await _connectionPool.ReleaseAsync(connection);
        }
    }

    private byte[] SerializeMessage(object message)
    {
        var json = JsonSerializer.Serialize(message);
        return Encoding.UTF8.GetBytes(json);
    }

    private TResponse DeserializeMessage<TResponse>(byte[] bytes)
    {
        var json = Encoding.UTF8.GetString(bytes);
        return JsonSerializer.Deserialize<TResponse>(json)!;
    }
}

// Frame protocols for message framing
public interface IFrameProtocol
{
    byte[] CreateFrame(byte[] payload);
    byte[] ExtractPayload(byte[] frame);
    bool TryParseFrame(ReadOnlySpan<byte> buffer, out byte[] frame, out int bytesConsumed);
}

public class LengthPrefixedFrameProtocol : IFrameProtocol
{
    public byte[] CreateFrame(byte[] payload)
    {
        var frame = new byte[4 + payload.Length];
        BitConverter.GetBytes(payload.Length).CopyTo(frame, 0);
        payload.CopyTo(frame, 4);
        return frame;
    }

    public byte[] ExtractPayload(byte[] frame)
    {
        var payload = new byte[frame.Length - 4];
        Array.Copy(frame, 4, payload, 0, payload.Length);
        return payload;
    }

    public bool TryParseFrame(ReadOnlySpan<byte> buffer, out byte[] frame, out int bytesConsumed)
    {
        frame = Array.Empty<byte>();
        bytesConsumed = 0;

        if (buffer.Length < 4)
            return false;

        var length = BitConverter.ToInt32(buffer.Slice(0, 4));
        if (buffer.Length < 4 + length)
            return false;

        frame = buffer.Slice(0, 4 + length).ToArray();
        bytesConsumed = 4 + length;
        return true;
    }
}
```

## ActiveMQ Transport

The ActiveMQ transport provides enterprise messaging capabilities with AMQP 1.0 support.

### Configuration

```yaml
conduit:
  transports:
    activemq:
      enabled: true
      connectionString: "activemq:tcp://localhost:61616"
      username: "admin"
      password: "admin"
      virtualHost: "/"
      queues:
        commands: "conduit.commands"
        queries: "conduit.queries"
        events: "conduit.events"
        deadLetter: "conduit.dlq"
      exchanges:
        direct: "conduit.direct"
        topic: "conduit.topic"
        fanout: "conduit.fanout"
      connectionPool:
        minConnections: 2
        maxConnections: 20
        heartbeatInterval: 30000
      messageSettings:
        persistent: true
        ttl: 300000 # 5 minutes
        priority: 5
        compression: true
```

### ActiveMQ Transport Implementation

```csharp
public class ActiveMqTransport : ITransport
{
    private readonly ActiveMqTransportSettings _settings;
    private readonly IConnectionFactory _connectionFactory;
    private readonly ILogger<ActiveMqTransport> _logger;
    private readonly ConcurrentDictionary<string, IMessageProducer> _producers;
    private readonly ConcurrentDictionary<string, IMessageConsumer> _consumers;

    public string Name => "ActiveMQ";
    public TransportType Type => TransportType.ActiveMq;
    public TransportState State { get; private set; }

    public ActiveMqTransport(
        ActiveMqTransportSettings settings,
        ILogger<ActiveMqTransport> logger)
    {
        _settings = settings;
        _logger = logger;
        _producers = new ConcurrentDictionary<string, IMessageProducer>();
        _consumers = new ConcurrentDictionary<string, IMessageConsumer>();

        _connectionFactory = CreateConnectionFactory();
        State = TransportState.Stopped;
    }

    public async Task StartAsync(CancellationToken cancellationToken = default)
    {
        State = TransportState.Starting;

        try
        {
            _logger.LogInformation("Starting ActiveMQ transport with connection string {ConnectionString}",
                _settings.ConnectionString);

            // Test connection
            using var connection = await _connectionFactory.CreateConnectionAsync();
            await connection.StartAsync();

            // Setup message consumers
            await SetupConsumersAsync(cancellationToken);

            State = TransportState.Running;
            _logger.LogInformation("ActiveMQ transport started successfully");
        }
        catch (Exception ex)
        {
            State = TransportState.Faulted;
            _logger.LogError(ex, "Failed to start ActiveMQ transport");
            throw;
        }
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        var messageType = message.GetType();
        var queueName = GetQueueName(messageType);
        var correlationId = Guid.NewGuid().ToString();

        using var connection = await _connectionFactory.CreateConnectionAsync();
        using var session = await connection.CreateSessionAsync(AcknowledgementMode.AutoAcknowledge);

        // Send request
        var destination = await session.GetQueueAsync(queueName);
        var producer = await session.CreateProducerAsync(destination);

        var request = await session.CreateTextMessageAsync(JsonSerializer.Serialize(message));
        request.NMSCorrelationID = correlationId;
        request.NMSReplyTo = await session.GetQueueAsync($"conduit.response.{correlationId}");

        await producer.SendAsync(request);

        // Wait for response
        var responseQueue = await session.GetQueueAsync($"conduit.response.{correlationId}");
        var consumer = await session.CreateConsumerAsync(responseQueue);

        var response = await consumer.ReceiveAsync(TimeSpan.FromMilliseconds(_settings.ResponseTimeout));
        if (response == null)
        {
            throw new TimeoutException($"No response received within {_settings.ResponseTimeout}ms");
        }

        var responseText = ((ITextMessage)response).Text;
        return JsonSerializer.Deserialize<TResponse>(responseText)!;
    }

    private async Task SetupConsumersAsync(CancellationToken cancellationToken)
    {
        var connection = await _connectionFactory.CreateConnectionAsync();
        await connection.StartAsync();

        // Setup command consumer
        await SetupConsumerAsync(connection, _settings.Queues.Commands, ProcessCommandAsync, cancellationToken);

        // Setup query consumer
        await SetupConsumerAsync(connection, _settings.Queues.Queries, ProcessQueryAsync, cancellationToken);

        // Setup event consumer
        await SetupConsumerAsync(connection, _settings.Queues.Events, ProcessEventAsync, cancellationToken);
    }

    private async Task SetupConsumerAsync(
        IConnection connection,
        string queueName,
        Func<IMessage, CancellationToken, Task> messageHandler,
        CancellationToken cancellationToken)
    {
        var session = await connection.CreateSessionAsync(AcknowledgementMode.AutoAcknowledge);
        var destination = await session.GetQueueAsync(queueName);
        var consumer = await session.CreateConsumerAsync(destination);

        consumer.Listener += async message =>
        {
            try
            {
                await messageHandler(message, cancellationToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing message from queue {QueueName}", queueName);
                await HandleMessageError(message, ex);
            }
        };

        _consumers[queueName] = consumer;
    }

    private string GetQueueName(Type messageType)
    {
        if (typeof(ICommand).IsAssignableFrom(messageType))
            return _settings.Queues.Commands;

        if (typeof(IQuery).IsAssignableFrom(messageType))
            return _settings.Queues.Queries;

        if (typeof(IEvent).IsAssignableFrom(messageType))
            return _settings.Queues.Events;

        return _settings.Queues.Commands; // Default
    }

    private IConnectionFactory CreateConnectionFactory()
    {
        var factory = new ConnectionFactory(_settings.ConnectionString);

        if (!string.IsNullOrEmpty(_settings.Username))
        {
            factory.UserName = _settings.Username;
            factory.Password = _settings.Password;
        }

        return factory;
    }
}
```

## ZeroMQ Transport

ZeroMQ provides high-performance asynchronous messaging with various patterns.

### Configuration

```yaml
conduit:
  transports:
    zeromq:
      enabled: true
      socketType: "REQ" # REQ, REP, PUB, SUB, PUSH, PULL, DEALER, ROUTER
      endpoints:
        - "tcp://*:5555"
        - "ipc:///tmp/conduit"
      highWaterMark: 1000
      linger: 1000
      reconnectInterval: 100
      maxRetries: 3
      security:
        mechanism: "CURVE" # PLAIN, CURVE, GSSAPI
        serverKey: "server_public_key"
        clientKey: "client_private_key"
```

### ZeroMQ Transport Implementation

```csharp
public class ZeroMqTransport : ITransport
{
    private readonly ZeroMqTransportSettings _settings;
    private readonly ILogger<ZeroMqTransport> _logger;
    private NetMQSocket? _socket;
    private NetMQPoller? _poller;

    public string Name => "ZeroMQ";
    public TransportType Type => TransportType.ZeroMq;
    public TransportState State { get; private set; }

    public ZeroMqTransport(
        ZeroMqTransportSettings settings,
        ILogger<ZeroMqTransport> logger)
    {
        _settings = settings;
        _logger = logger;
        State = TransportState.Stopped;
    }

    public async Task StartAsync(CancellationToken cancellationToken = default)
    {
        State = TransportState.Starting;

        try
        {
            _logger.LogInformation("Starting ZeroMQ transport with socket type {SocketType}",
                _settings.SocketType);

            // Create socket based on type
            _socket = CreateSocket(_settings.SocketType);
            ConfigureSocket(_socket);

            // Bind or connect to endpoints
            foreach (var endpoint in _settings.Endpoints)
            {
                if (_settings.IsBind)
                {
                    _socket.Bind(endpoint);
                    _logger.LogDebug("ZeroMQ socket bound to {Endpoint}", endpoint);
                }
                else
                {
                    _socket.Connect(endpoint);
                    _logger.LogDebug("ZeroMQ socket connected to {Endpoint}", endpoint);
                }
            }

            // Setup poller for async operations
            _poller = new NetMQPoller { _socket };
            _socket.ReceiveReady += OnMessageReceived;
            _poller.RunAsync();

            State = TransportState.Running;
            _logger.LogInformation("ZeroMQ transport started successfully");
        }
        catch (Exception ex)
        {
            State = TransportState.Faulted;
            _logger.LogError(ex, "Failed to start ZeroMQ transport");
            throw;
        }
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        if (_socket == null || State != TransportState.Running)
            throw new InvalidOperationException("Transport is not running");

        var messageBytes = SerializeMessage(message);
        var correlationId = Guid.NewGuid().ToString();

        var taskCompletionSource = new TaskCompletionSource<TResponse>();
        _pendingRequests[correlationId] = taskCompletionSource;

        try
        {
            // Send message with correlation ID
            var multipartMessage = new NetMQMessage();
            multipartMessage.AppendEmptyFrame(); // Identity frame for DEALER/ROUTER
            multipartMessage.Append(correlationId);
            multipartMessage.Append(messageBytes);

            _socket.SendMultipartMessage(multipartMessage);

            // Wait for response
            using var timeoutCts = new CancellationTokenSource(TimeSpan.FromMilliseconds(_settings.ResponseTimeout));
            using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken, timeoutCts.Token);

            linkedCts.Token.Register(() => taskCompletionSource.TrySetCanceled());

            return await taskCompletionSource.Task;
        }
        finally
        {
            _pendingRequests.TryRemove(correlationId, out _);
        }
    }

    private void OnMessageReceived(object? sender, NetMQSocketEventArgs e)
    {
        try
        {
            var message = e.Socket.ReceiveMultipartMessage();

            if (message.FrameCount >= 3)
            {
                var identity = message[0].Buffer; // Identity frame
                var correlationId = message[1].ConvertToString();
                var payload = message[2].Buffer;

                if (_pendingRequests.TryRemove(correlationId, out var taskCompletionSource))
                {
                    try
                    {
                        var response = DeserializeMessage<object>(payload);
                        taskCompletionSource.TrySetResult((dynamic)response);
                    }
                    catch (Exception ex)
                    {
                        taskCompletionSource.TrySetException(ex);
                    }
                }
                else
                {
                    // Handle unsolicited message (events, etc.)
                    ProcessUnsolicitedMessage(payload);
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error processing ZeroMQ message");
        }
    }

    private NetMQSocket CreateSocket(string socketType)
    {
        return socketType.ToUpper() switch
        {
            "REQ" => new RequestSocket(),
            "REP" => new ResponseSocket(),
            "PUB" => new PublisherSocket(),
            "SUB" => new SubscriberSocket(),
            "PUSH" => new PushSocket(),
            "PULL" => new PullSocket(),
            "DEALER" => new DealerSocket(),
            "ROUTER" => new RouterSocket(),
            _ => throw new ArgumentException($"Unsupported socket type: {socketType}")
        };
    }

    private void ConfigureSocket(NetMQSocket socket)
    {
        socket.Options.ReceiveHighWaterMark = _settings.HighWaterMark;
        socket.Options.SendHighWaterMark = _settings.HighWaterMark;
        socket.Options.Linger = TimeSpan.FromMilliseconds(_settings.Linger);
        socket.Options.ReconnectInterval = TimeSpan.FromMilliseconds(_settings.ReconnectInterval);

        // Configure security if specified
        if (_settings.Security?.Mechanism == "CURVE")
        {
            socket.Options.CurveServer = _settings.IsBind;
            socket.Options.CurvePublicKey = _settings.Security.ServerKey;
            socket.Options.CurveSecretKey = _settings.Security.ClientKey;
        }
    }
}
```

## WebSocket Transport

WebSocket transport enables real-time bidirectional communication, perfect for interactive applications.

### Configuration

```yaml
conduit:
  transports:
    websocket:
      enabled: true
      host: "localhost"
      port: 8080
      path: "/ws"
      enableCompression: true
      messageFormat: "JSON" # JSON, MessagePack, Binary
      maxMessageSize: 1048576 # 1MB
      heartbeat:
        enabled: true
        interval: 30000
        timeout: 5000
      authentication:
        required: true
        tokenValidation:
          issuer: "conduit"
          audience: "api"
          secretKey: "your-secret-key"
```

### WebSocket Transport Implementation

```csharp
public class WebSocketTransport : ITransport
{
    private readonly WebSocketTransportSettings _settings;
    private readonly ILogger<WebSocketTransport> _logger;
    private readonly ConcurrentDictionary<string, WebSocketConnection> _connections;
    private WebApplication? _webApp;

    public string Name => "WebSocket";
    public TransportType Type => TransportType.WebSocket;
    public TransportState State { get; private set; }

    public WebSocketTransport(
        WebSocketTransportSettings settings,
        ILogger<WebSocketTransport> logger)
    {
        _settings = settings;
        _logger = logger;
        _connections = new ConcurrentDictionary<string, WebSocketConnection>();
        State = TransportState.Stopped;
    }

    public async Task StartAsync(CancellationToken cancellationToken = default)
    {
        State = TransportState.Starting;

        try
        {
            var builder = WebApplication.CreateBuilder();

            // Configure services
            builder.Services.AddAuthentication();
            builder.Services.AddAuthorization();

            _webApp = builder.Build();

            // Configure middleware
            _webApp.UseAuthentication();
            _webApp.UseAuthorization();
            _webApp.UseWebSockets();

            // Setup WebSocket endpoint
            _webApp.Map(_settings.Path, async context =>
            {
                if (context.WebSockets.IsWebSocketRequest)
                {
                    var webSocket = await context.WebSockets.AcceptWebSocketAsync();
                    await HandleWebSocketConnection(webSocket, context, cancellationToken);
                }
                else
                {
                    context.Response.StatusCode = 400;
                }
            });

            await _webApp.StartAsync(cancellationToken);

            State = TransportState.Running;
            _logger.LogInformation("WebSocket transport started on ws://{Host}:{Port}{Path}",
                _settings.Host, _settings.Port, _settings.Path);
        }
        catch (Exception ex)
        {
            State = TransportState.Faulted;
            _logger.LogError(ex, "Failed to start WebSocket transport");
            throw;
        }
    }

    private async Task HandleWebSocketConnection(
        WebSocket webSocket,
        HttpContext context,
        CancellationToken cancellationToken)
    {
        var connectionId = Guid.NewGuid().ToString();
        var connection = new WebSocketConnection(connectionId, webSocket, _settings, _logger);

        _connections[connectionId] = connection;

        try
        {
            _logger.LogInformation("WebSocket connection {ConnectionId} established", connectionId);

            await connection.StartAsync(cancellationToken);

            // Message processing loop
            while (connection.IsConnected && !cancellationToken.IsCancellationRequested)
            {
                var message = await connection.ReceiveMessageAsync(cancellationToken);
                if (message != null)
                {
                    await ProcessWebSocketMessage(connection, message, cancellationToken);
                }
            }
        }
        catch (WebSocketException ex) when (ex.WebSocketErrorCode == WebSocketError.ConnectionClosedPrematurely)
        {
            _logger.LogInformation("WebSocket connection {ConnectionId} closed by client", connectionId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error in WebSocket connection {ConnectionId}", connectionId);
        }
        finally
        {
            _connections.TryRemove(connectionId, out _);
            await connection.CloseAsync();
            _logger.LogInformation("WebSocket connection {ConnectionId} closed", connectionId);
        }
    }

    public async Task<TResponse> SendAsync<TResponse>(object message, CancellationToken cancellationToken = default)
    {
        // For WebSocket, we typically broadcast to all connections or send to specific connection
        // This example shows broadcasting
        var messageJson = JsonSerializer.Serialize(message);
        var tasks = _connections.Values.Select(conn => conn.SendMessageAsync(messageJson, cancellationToken));

        await Task.WhenAll(tasks);

        // WebSocket is typically fire-and-forget, but we can implement request-response pattern
        return (TResponse)(object)"Sent"; // Placeholder response
    }

    private async Task ProcessWebSocketMessage(
        WebSocketConnection connection,
        string message,
        CancellationToken cancellationToken)
    {
        try
        {
            // Parse message to determine type and route appropriately
            var messageWrapper = JsonSerializer.Deserialize<WebSocketMessage>(message);

            switch (messageWrapper?.Type?.ToLower())
            {
                case "command":
                    await ProcessCommand(connection, messageWrapper, cancellationToken);
                    break;
                case "query":
                    await ProcessQuery(connection, messageWrapper, cancellationToken);
                    break;
                case "event":
                    await ProcessEvent(connection, messageWrapper, cancellationToken);
                    break;
                case "heartbeat":
                    await connection.SendHeartbeatResponse(cancellationToken);
                    break;
                default:
                    _logger.LogWarning("Unknown message type: {MessageType}", messageWrapper?.Type);
                    break;
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error processing WebSocket message");
            await connection.SendErrorMessage(ex.Message, cancellationToken);
        }
    }
}

public class WebSocketMessage
{
    public string? Type { get; set; }
    public string? Id { get; set; }
    public object? Payload { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

public class WebSocketConnection
{
    private readonly string _connectionId;
    private readonly WebSocket _webSocket;
    private readonly WebSocketTransportSettings _settings;
    private readonly ILogger _logger;

    public string ConnectionId => _connectionId;
    public bool IsConnected => _webSocket.State == WebSocketState.Open;

    public WebSocketConnection(
        string connectionId,
        WebSocket webSocket,
        WebSocketTransportSettings settings,
        ILogger logger)
    {
        _connectionId = connectionId;
        _webSocket = webSocket;
        _settings = settings;
        _logger = logger;
    }

    public async Task SendMessageAsync(string message, CancellationToken cancellationToken = default)
    {
        if (!IsConnected) return;

        var bytes = Encoding.UTF8.GetBytes(message);
        await _webSocket.SendAsync(
            new ArraySegment<byte>(bytes),
            WebSocketMessageType.Text,
            true,
            cancellationToken);
    }

    public async Task<string?> ReceiveMessageAsync(CancellationToken cancellationToken = default)
    {
        var buffer = new byte[_settings.MaxMessageSize];
        var result = await _webSocket.ReceiveAsync(new ArraySegment<byte>(buffer), cancellationToken);

        if (result.MessageType == WebSocketMessageType.Text)
        {
            return Encoding.UTF8.GetString(buffer, 0, result.Count);
        }

        return null;
    }
}
```

## Transport Factory and Management

### Transport Factory

```csharp
public interface ITransportFactory
{
    ITransport GetTransport(string name);
    ITransport GetTransport(TransportType type);
    IEnumerable<ITransport> GetAllTransports();
    Task<ITransport> CreateTransportAsync(TransportConfiguration config);
}

public class TransportFactory : ITransportFactory
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ConcurrentDictionary<string, ITransport> _transports;
    private readonly ILogger<TransportFactory> _logger;

    public TransportFactory(IServiceProvider serviceProvider, ILogger<TransportFactory> logger)
    {
        _serviceProvider = serviceProvider;
        _transports = new ConcurrentDictionary<string, ITransport>();
        _logger = logger;
    }

    public ITransport GetTransport(string name)
    {
        return _transports.GetOrAdd(name, CreateTransport);
    }

    public ITransport GetTransport(TransportType type)
    {
        var name = type.ToString();
        return GetTransport(name);
    }

    private ITransport CreateTransport(string name)
    {
        var transportType = name.ToLower() switch
        {
            "http" => typeof(HttpTransport),
            "tcp" => typeof(TcpTransport),
            "udp" => typeof(UdpTransport),
            "grpc" => typeof(GrpcTransport),
            "activemq" => typeof(ActiveMqTransport),
            "zeromq" => typeof(ZeroMqTransport),
            "websocket" => typeof(WebSocketTransport),
            _ => throw new ArgumentException($"Unknown transport type: {name}")
        };

        return (ITransport)_serviceProvider.GetRequiredService(transportType);
    }
}
```

### Transport Manager

```csharp
public class TransportManager : IHostedService
{
    private readonly ITransportFactory _transportFactory;
    private readonly TransportConfiguration _configuration;
    private readonly ILogger<TransportManager> _logger;
    private readonly List<ITransport> _activeTransports;

    public TransportManager(
        ITransportFactory transportFactory,
        TransportConfiguration configuration,
        ILogger<TransportManager> logger)
    {
        _transportFactory = transportFactory;
        _configuration = configuration;
        _logger = logger;
        _activeTransports = new List<ITransport>();
    }

    public async Task StartAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Starting transport manager");

        foreach (var transportConfig in _configuration.EnabledTransports)
        {
            try
            {
                var transport = _transportFactory.GetTransport(transportConfig.Name);
                await transport.StartAsync(cancellationToken);
                _activeTransports.Add(transport);

                _logger.LogInformation("Started transport {TransportName}", transportConfig.Name);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to start transport {TransportName}", transportConfig.Name);
            }
        }
    }

    public async Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Stopping transport manager");

        var stopTasks = _activeTransports.Select(t => t.StopAsync(cancellationToken));
        await Task.WhenAll(stopTasks);

        _activeTransports.Clear();
    }
}
```

## Best Practices

### Transport Selection
- **HTTP** - REST APIs, web services, simple request-response
- **TCP** - Reliable, persistent connections, custom protocols
- **UDP** - High-throughput, low-latency, multicast scenarios
- **gRPC** - High-performance RPC, type-safe contracts
- **ActiveMQ** - Enterprise messaging, guaranteed delivery
- **ZeroMQ** - High-performance, flexible messaging patterns
- **WebSocket** - Real-time, bidirectional web communication

### Performance Optimization
- **Connection Pooling** - Reuse connections to reduce overhead
- **Message Batching** - Batch small messages for better throughput
- **Compression** - Compress large messages to reduce bandwidth
- **Async Patterns** - Use async/await throughout the transport layer

### Error Handling
- **Retry Logic** - Implement retry with exponential backoff
- **Circuit Breakers** - Prevent cascade failures
- **Dead Letter Queues** - Handle persistently failing messages
- **Health Monitoring** - Monitor transport health and connectivity

### Security
- **Encryption** - Use TLS/SSL for network security
- **Authentication** - Implement proper authentication mechanisms
- **Authorization** - Control access to transport endpoints
- **Input Validation** - Validate all incoming messages

## Next Steps

- **[Security](Security)** - Secure your transport communications
- **[Resilience](Resilience)** - Add fault tolerance to transports
- **[Configuration](Configuration)** - Configure transport settings
- **[Metrics & Monitoring](Metrics-and-Monitoring)** - Monitor transport performance
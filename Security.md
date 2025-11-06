# Security

The Conduit Framework provides a comprehensive security model with authentication, authorization, encryption, and audit logging capabilities. The security system is designed to be pluggable, allowing you to integrate with various identity providers and implement custom security policies.

## Core Security Architecture

### Security Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Security Framework                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │Authentication│ │Authorization│ │  Encryption │           │
│  │   Provider   │ │   Service   │ │   Service   │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │   Security  │ │    Audit    │ │   Session   │           │
│  │   Context   │ │   Service   │ │   Manager   │           │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
├─────────────────────────────────────────────────────────────┤
│                    Pipeline Behaviors                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │  Auth Behavior │ │ AuthZ Behavior │ │ Audit Behavior │   │
│  └─────────────┘ └─────────────┘ └─────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

### Security Interfaces

```csharp
// Core security context
public interface ISecurityContext
{
    ClaimsPrincipal? CurrentUser { get; }
    string? SessionId { get; }
    string? IpAddress { get; }
    string? UserAgent { get; }
    Dictionary<string, object> Properties { get; }

    bool IsAuthenticated { get; }
    bool HasPermission(string permission);
    bool HasRole(string role);
    T? GetClaim<T>(string claimType);
}

// Authentication provider interface
public interface IAuthenticationProvider
{
    string Name { get; }
    AuthenticationScheme Scheme { get; }

    Task<AuthenticationResult> AuthenticateAsync(AuthenticationContext context);
    Task<AuthenticationResult> ChallengeAsync(AuthenticationContext context);
    Task SignOutAsync(AuthenticationContext context);
}

// Authorization service interface
public interface IAuthorizationService
{
    Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal user, object? resource, string policy);
    Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal user, object? resource, IAuthorizationRequirement requirement);
}

// Encryption service interface
public interface IEncryptionService
{
    Task<byte[]> EncryptAsync(byte[] data, string? keyId = null);
    Task<byte[]> DecryptAsync(byte[] encryptedData, string? keyId = null);
    Task<string> EncryptStringAsync(string plainText, string? keyId = null);
    Task<string> DecryptStringAsync(string encryptedText, string? keyId = null);

    Task<byte[]> HashAsync(byte[] data, string algorithm = "SHA256");
    Task<string> HashStringAsync(string text, string algorithm = "SHA256");
    bool VerifyHash(byte[] data, byte[] hash, string algorithm = "SHA256");
}
```

## Authentication

### JWT Authentication Provider

```csharp
using Microsoft.IdentityModel.Tokens;
using System.IdentityModel.Tokens.Jwt;

public class JwtAuthenticationProvider : IAuthenticationProvider
{
    private readonly JwtAuthenticationSettings _settings;
    private readonly ILogger<JwtAuthenticationProvider> _logger;
    private readonly TokenValidationParameters _tokenValidationParameters;

    public string Name => "JWT";
    public AuthenticationScheme Scheme { get; }

    public JwtAuthenticationProvider(
        JwtAuthenticationSettings settings,
        ILogger<JwtAuthenticationProvider> logger)
    {
        _settings = settings;
        _logger = logger;
        Scheme = new AuthenticationScheme("Bearer", "JWT Bearer", typeof(JwtAuthenticationHandler));

        _tokenValidationParameters = CreateTokenValidationParameters();
    }

    public async Task<AuthenticationResult> AuthenticateAsync(AuthenticationContext context)
    {
        try
        {
            var token = ExtractTokenFromContext(context);
            if (string.IsNullOrEmpty(token))
            {
                return AuthenticationResult.Fail("No token provided");
            }

            var tokenHandler = new JwtSecurityTokenHandler();

            // Validate token
            var principal = tokenHandler.ValidateToken(token, _tokenValidationParameters, out var validatedToken);

            if (validatedToken is not JwtSecurityToken jwtToken)
            {
                return AuthenticationResult.Fail("Invalid token format");
            }

            // Additional custom validation
            if (!await ValidateCustomClaimsAsync(jwtToken))
            {
                return AuthenticationResult.Fail("Token validation failed");
            }

            _logger.LogDebug("JWT authentication successful for user {UserId}",
                principal.Identity?.Name);

            return AuthenticationResult.Success(principal, CreateAuthenticationProperties(jwtToken));
        }
        catch (SecurityTokenExpiredException)
        {
            _logger.LogWarning("JWT token expired");
            return AuthenticationResult.Fail("Token expired");
        }
        catch (SecurityTokenInvalidSignatureException)
        {
            _logger.LogWarning("JWT token has invalid signature");
            return AuthenticationResult.Fail("Invalid token signature");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "JWT authentication failed");
            return AuthenticationResult.Fail("Authentication failed");
        }
    }

    public async Task<AuthenticationResult> ChallengeAsync(AuthenticationContext context)
    {
        // Generate new JWT token for authenticated user
        var user = context.Principal;
        if (user?.Identity?.IsAuthenticated != true)
        {
            return AuthenticationResult.Fail("User not authenticated");
        }

        var token = await GenerateTokenAsync(user);

        return AuthenticationResult.Success(user, new AuthenticationProperties
        {
            Items = { ["access_token"] = token }
        });
    }

    private TokenValidationParameters CreateTokenValidationParameters()
    {
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_settings.SecretKey));

        return new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = _settings.Issuer,

            ValidateAudience = true,
            ValidAudience = _settings.Audience,

            ValidateIssuerSigningKey = true,
            IssuerSigningKey = key,

            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromMinutes(_settings.ClockSkewMinutes),

            RequireExpirationTime = true,
            RequireSignedTokens = true
        };
    }

    private async Task<string> GenerateTokenAsync(ClaimsPrincipal user)
    {
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_settings.SecretKey));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? ""),
            new(ClaimTypes.Name, user.Identity?.Name ?? ""),
            new(ClaimTypes.Email, user.FindFirst(ClaimTypes.Email)?.Value ?? ""),
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
            new(JwtRegisteredClaimNames.Iat,
                new DateTimeOffset(DateTime.UtcNow).ToUnixTimeSeconds().ToString(),
                ClaimValueTypes.Integer64)
        };

        // Add role claims
        foreach (var roleClaim in user.FindAll(ClaimTypes.Role))
        {
            claims.Add(new Claim(ClaimTypes.Role, roleClaim.Value));
        }

        // Add custom claims
        foreach (var customClaim in user.Claims.Where(c =>
            c.Type != ClaimTypes.NameIdentifier &&
            c.Type != ClaimTypes.Name &&
            c.Type != ClaimTypes.Email &&
            c.Type != ClaimTypes.Role))
        {
            claims.Add(customClaim);
        }

        var token = new JwtSecurityToken(
            issuer: _settings.Issuer,
            audience: _settings.Audience,
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(_settings.ExpirationMinutes),
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    private string? ExtractTokenFromContext(AuthenticationContext context)
    {
        // Try Authorization header first
        if (context.Headers.TryGetValue("Authorization", out var authHeader))
        {
            if (authHeader.StartsWith("Bearer ", StringComparison.OrdinalIgnoreCase))
            {
                return authHeader.Substring("Bearer ".Length).Trim();
            }
        }

        // Try query parameter
        if (context.QueryParameters.TryGetValue("access_token", out var tokenParam))
        {
            return tokenParam;
        }

        // Try cookie
        if (context.Cookies.TryGetValue("access_token", out var tokenCookie))
        {
            return tokenCookie;
        }

        return null;
    }

    private async Task<bool> ValidateCustomClaimsAsync(JwtSecurityToken token)
    {
        // Implement custom validation logic
        // Check token blacklist, validate custom claims, etc.

        var jti = token.Claims.FirstOrDefault(c => c.Type == JwtRegisteredClaimNames.Jti)?.Value;
        if (!string.IsNullOrEmpty(jti))
        {
            // Check if token is blacklisted
            // This would typically hit a cache or database
        }

        return true;
    }
}

public class JwtAuthenticationSettings
{
    public string SecretKey { get; set; } = string.Empty;
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public int ExpirationMinutes { get; set; } = 60;
    public int ClockSkewMinutes { get; set; } = 5;
    public bool ValidateLifetime { get; set; } = true;
    public bool RequireHttpsMetadata { get; set; } = true;
}
```

### API Key Authentication Provider

```csharp
public class ApiKeyAuthenticationProvider : IAuthenticationProvider
{
    private readonly ApiKeyAuthenticationSettings _settings;
    private readonly IApiKeyService _apiKeyService;
    private readonly ILogger<ApiKeyAuthenticationProvider> _logger;

    public string Name => "ApiKey";
    public AuthenticationScheme Scheme { get; }

    public ApiKeyAuthenticationProvider(
        ApiKeyAuthenticationSettings settings,
        IApiKeyService apiKeyService,
        ILogger<ApiKeyAuthenticationProvider> logger)
    {
        _settings = settings;
        _apiKeyService = apiKeyService;
        _logger = logger;
        Scheme = new AuthenticationScheme("ApiKey", "API Key", typeof(ApiKeyAuthenticationHandler));
    }

    public async Task<AuthenticationResult> AuthenticateAsync(AuthenticationContext context)
    {
        try
        {
            var apiKey = ExtractApiKeyFromContext(context);
            if (string.IsNullOrEmpty(apiKey))
            {
                return AuthenticationResult.Fail("No API key provided");
            }

            // Validate API key
            var keyInfo = await _apiKeyService.ValidateApiKeyAsync(apiKey);
            if (keyInfo == null)
            {
                _logger.LogWarning("Invalid API key attempted: {ApiKeyPrefix}",
                    apiKey.Length > 8 ? apiKey.Substring(0, 8) + "..." : "short-key");
                return AuthenticationResult.Fail("Invalid API key");
            }

            if (!keyInfo.IsActive)
            {
                _logger.LogWarning("Inactive API key attempted: {KeyId}", keyInfo.Id);
                return AuthenticationResult.Fail("API key is inactive");
            }

            if (keyInfo.ExpiresAt.HasValue && keyInfo.ExpiresAt < DateTime.UtcNow)
            {
                _logger.LogWarning("Expired API key attempted: {KeyId}", keyInfo.Id);
                return AuthenticationResult.Fail("API key has expired");
            }

            // Create claims for the API key
            var claims = new List<Claim>
            {
                new(ClaimTypes.NameIdentifier, keyInfo.UserId),
                new(ClaimTypes.Name, keyInfo.Name),
                new("api_key_id", keyInfo.Id),
                new("auth_method", "api_key")
            };

            // Add scopes as claims
            foreach (var scope in keyInfo.Scopes)
            {
                claims.Add(new Claim("scope", scope));
            }

            var identity = new ClaimsIdentity(claims, Name);
            var principal = new ClaimsPrincipal(identity);

            // Update last used timestamp
            await _apiKeyService.UpdateLastUsedAsync(keyInfo.Id);

            _logger.LogDebug("API key authentication successful for key {KeyId}", keyInfo.Id);

            return AuthenticationResult.Success(principal, new AuthenticationProperties
            {
                Items = { ["api_key_id"] = keyInfo.Id }
            });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "API key authentication failed");
            return AuthenticationResult.Fail("Authentication failed");
        }
    }

    private string? ExtractApiKeyFromContext(AuthenticationContext context)
    {
        // Try header
        if (context.Headers.TryGetValue(_settings.HeaderName, out var headerValue))
        {
            return headerValue;
        }

        // Try query parameter
        if (context.QueryParameters.TryGetValue(_settings.QueryParameterName, out var queryValue))
        {
            return queryValue;
        }

        return null;
    }
}

public interface IApiKeyService
{
    Task<ApiKeyInfo?> ValidateApiKeyAsync(string apiKey);
    Task UpdateLastUsedAsync(string keyId);
    Task<ApiKeyInfo> CreateApiKeyAsync(CreateApiKeyRequest request);
    Task RevokeApiKeyAsync(string keyId);
}

public class ApiKeyInfo
{
    public string Id { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string UserId { get; set; } = string.Empty;
    public List<string> Scopes { get; set; } = new();
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? ExpiresAt { get; set; }
    public DateTime? LastUsedAt { get; set; }
}
```

## Authorization

### Policy-Based Authorization

```csharp
public class ConduitAuthorizationService : IAuthorizationService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<ConduitAuthorizationService> _logger;
    private readonly ConcurrentDictionary<string, IAuthorizationPolicy> _policies;

    public ConduitAuthorizationService(
        IServiceProvider serviceProvider,
        ILogger<ConduitAuthorizationService> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
        _policies = new ConcurrentDictionary<string, IAuthorizationPolicy>();

        RegisterDefaultPolicies();
    }

    public async Task<AuthorizationResult> AuthorizeAsync(
        ClaimsPrincipal user,
        object? resource,
        string policy)
    {
        if (!_policies.TryGetValue(policy, out var authPolicy))
        {
            _logger.LogWarning("Unknown authorization policy: {Policy}", policy);
            return AuthorizationResult.Fail("Unknown policy");
        }

        var context = new AuthorizationContext(user, resource, policy);

        try
        {
            var result = await authPolicy.EvaluateAsync(context);

            _logger.LogDebug("Authorization {Result} for user {UserId} on policy {Policy}",
                result.Succeeded ? "succeeded" : "failed",
                user.Identity?.Name ?? "anonymous",
                policy);

            return result;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Authorization evaluation failed for policy {Policy}", policy);
            return AuthorizationResult.Fail("Authorization evaluation failed");
        }
    }

    private void RegisterDefaultPolicies()
    {
        // Role-based policies
        _policies["admin"] = new RolePolicy("admin");
        _policies["user"] = new RolePolicy("user");
        _policies["moderator"] = new RolePolicy("moderator");

        // Permission-based policies
        _policies["read"] = new PermissionPolicy("read");
        _policies["write"] = new PermissionPolicy("write");
        _policies["delete"] = new PermissionPolicy("delete");

        // Resource-based policies
        _policies["resource.owner"] = new ResourceOwnershipPolicy();
        _policies["resource.tenant"] = new TenantPolicy();

        // Custom business policies
        _policies["business.working_hours"] = new WorkingHoursPolicy();
        _policies["business.rate_limit"] = new RateLimitPolicy();
    }
}

// Base authorization policy interface
public interface IAuthorizationPolicy
{
    Task<AuthorizationResult> EvaluateAsync(AuthorizationContext context);
}

// Role-based authorization policy
public class RolePolicy : IAuthorizationPolicy
{
    private readonly string _requiredRole;

    public RolePolicy(string requiredRole)
    {
        _requiredRole = requiredRole;
    }

    public Task<AuthorizationResult> EvaluateAsync(AuthorizationContext context)
    {
        if (context.User.IsInRole(_requiredRole))
        {
            return Task.FromResult(AuthorizationResult.Success());
        }

        return Task.FromResult(AuthorizationResult.Fail($"User must have role: {_requiredRole}"));
    }
}

// Permission-based authorization policy
public class PermissionPolicy : IAuthorizationPolicy
{
    private readonly string _requiredPermission;

    public PermissionPolicy(string requiredPermission)
    {
        _requiredPermission = requiredPermission;
    }

    public Task<AuthorizationResult> EvaluateAsync(AuthorizationContext context)
    {
        var permissions = context.User.FindAll("permission").Select(c => c.Value);

        if (permissions.Contains(_requiredPermission))
        {
            return Task.FromResult(AuthorizationResult.Success());
        }

        return Task.FromResult(AuthorizationResult.Fail($"User must have permission: {_requiredPermission}"));
    }
}

// Resource ownership policy
public class ResourceOwnershipPolicy : IAuthorizationPolicy
{
    public Task<AuthorizationResult> EvaluateAsync(AuthorizationContext context)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;

        if (string.IsNullOrEmpty(userId))
        {
            return Task.FromResult(AuthorizationResult.Fail("User ID not found"));
        }

        // Check if resource has owner property
        if (context.Resource is IOwnable ownable)
        {
            if (ownable.OwnerId == userId)
            {
                return Task.FromResult(AuthorizationResult.Success());
            }
        }

        return Task.FromResult(AuthorizationResult.Fail("User does not own this resource"));
    }
}

// Custom business logic policy
public class WorkingHoursPolicy : IAuthorizationPolicy
{
    public Task<AuthorizationResult> EvaluateAsync(AuthorizationContext context)
    {
        var now = DateTime.Now;
        var isWorkingHours = now.DayOfWeek >= DayOfWeek.Monday &&
                            now.DayOfWeek <= DayOfWeek.Friday &&
                            now.Hour >= 9 && now.Hour < 17;

        if (isWorkingHours)
        {
            return Task.FromResult(AuthorizationResult.Success());
        }

        // Allow admins to bypass working hours restriction
        if (context.User.IsInRole("admin"))
        {
            return Task.FromResult(AuthorizationResult.Success());
        }

        return Task.FromResult(AuthorizationResult.Fail("Access only allowed during working hours (9 AM - 5 PM, Mon-Fri)"));
    }
}

// Interface for resources that can be owned
public interface IOwnable
{
    string OwnerId { get; }
}

// Authorization context
public class AuthorizationContext
{
    public ClaimsPrincipal User { get; }
    public object? Resource { get; }
    public string Policy { get; }
    public Dictionary<string, object> Properties { get; }

    public AuthorizationContext(ClaimsPrincipal user, object? resource, string policy)
    {
        User = user;
        Resource = resource;
        Policy = policy;
        Properties = new Dictionary<string, object>();
    }
}

// Authorization result
public class AuthorizationResult
{
    public bool Succeeded { get; private set; }
    public string? FailureReason { get; private set; }
    public List<string> FailureReasons { get; private set; }

    private AuthorizationResult()
    {
        FailureReasons = new List<string>();
    }

    public static AuthorizationResult Success()
    {
        return new AuthorizationResult { Succeeded = true };
    }

    public static AuthorizationResult Fail(string reason)
    {
        return new AuthorizationResult
        {
            Succeeded = false,
            FailureReason = reason,
            FailureReasons = { reason }
        };
    }

    public static AuthorizationResult Fail(IEnumerable<string> reasons)
    {
        var result = new AuthorizationResult { Succeeded = false };
        result.FailureReasons.AddRange(reasons);
        result.FailureReason = string.Join("; ", reasons);
        return result;
    }
}
```

### Authorization Attributes

```csharp
// Authorize attribute for commands and queries
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
public class AuthorizeAttribute : Attribute
{
    public string? Policy { get; set; }
    public string? Roles { get; set; }
    public string? Permissions { get; set; }

    public AuthorizeAttribute(string? policy = null)
    {
        Policy = policy;
    }

    public string[] GetRoles()
    {
        return Roles?.Split(',', StringSplitOptions.RemoveEmptyEntries)
            .Select(r => r.Trim()).ToArray() ?? Array.Empty<string>();
    }

    public string[] GetPermissions()
    {
        return Permissions?.Split(',', StringSplitOptions.RemoveEmptyEntries)
            .Select(p => p.Trim()).ToArray() ?? Array.Empty<string>();
    }
}

// Usage examples
[Authorize(Policy = "admin")]
public class DeleteUserCommand : ICommand
{
    public Guid UserId { get; set; }
}

[Authorize(Roles = "user,moderator")]
public class CreatePostCommand : ICommand<PostCreatedResult>
{
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
}

[Authorize(Permissions = "read,users")]
public class GetUserQuery : IQuery<UserDto>
{
    public Guid UserId { get; set; }
}

[Authorize(Policy = "resource.owner")]
public class UpdateProfileCommand : ICommand, IOwnable
{
    public Guid UserId { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;

    public string OwnerId => UserId.ToString();
}
```

## Encryption

### AES Encryption Service

```csharp
using System.Security.Cryptography;

public class AesEncryptionService : IEncryptionService
{
    private readonly AesEncryptionSettings _settings;
    private readonly IKeyManagementService _keyService;
    private readonly ILogger<AesEncryptionService> _logger;

    public AesEncryptionService(
        AesEncryptionSettings settings,
        IKeyManagementService keyService,
        ILogger<AesEncryptionService> logger)
    {
        _settings = settings;
        _keyService = keyService;
        _logger = logger;
    }

    public async Task<byte[]> EncryptAsync(byte[] data, string? keyId = null)
    {
        try
        {
            var key = await _keyService.GetEncryptionKeyAsync(keyId ?? _settings.DefaultKeyId);

            using var aes = Aes.Create();
            aes.Key = key.KeyBytes;
            aes.Mode = CipherMode.CBC;
            aes.Padding = PaddingMode.PKCS7;

            // Generate random IV
            aes.GenerateIV();

            using var encryptor = aes.CreateEncryptor();
            using var msEncrypt = new MemoryStream();

            // Write key ID, IV length, and IV to the beginning
            var keyIdBytes = Encoding.UTF8.GetBytes(key.Id);
            await msEncrypt.WriteAsync(BitConverter.GetBytes(keyIdBytes.Length));
            await msEncrypt.WriteAsync(keyIdBytes);
            await msEncrypt.WriteAsync(BitConverter.GetBytes(aes.IV.Length));
            await msEncrypt.WriteAsync(aes.IV);

            // Encrypt the data
            using var csEncrypt = new CryptoStream(msEncrypt, encryptor, CryptoStreamMode.Write);
            await csEncrypt.WriteAsync(data);
            await csEncrypt.FlushFinalBlockAsync();

            var encryptedData = msEncrypt.ToArray();

            _logger.LogDebug("Data encrypted successfully using key {KeyId}", key.Id);
            return encryptedData;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Encryption failed");
            throw new EncryptionException("Failed to encrypt data", ex);
        }
    }

    public async Task<byte[]> DecryptAsync(byte[] encryptedData, string? keyId = null)
    {
        try
        {
            using var msDecrypt = new MemoryStream(encryptedData);

            // Read key ID
            var keyIdLengthBytes = new byte[4];
            await msDecrypt.ReadAsync(keyIdLengthBytes);
            var keyIdLength = BitConverter.ToInt32(keyIdLengthBytes);

            var keyIdBytes = new byte[keyIdLength];
            await msDecrypt.ReadAsync(keyIdBytes);
            var extractedKeyId = Encoding.UTF8.GetString(keyIdBytes);

            // Read IV
            var ivLengthBytes = new byte[4];
            await msDecrypt.ReadAsync(ivLengthBytes);
            var ivLength = BitConverter.ToInt32(ivLengthBytes);

            var iv = new byte[ivLength];
            await msDecrypt.ReadAsync(iv);

            // Get decryption key
            var key = await _keyService.GetEncryptionKeyAsync(keyId ?? extractedKeyId);

            using var aes = Aes.Create();
            aes.Key = key.KeyBytes;
            aes.IV = iv;
            aes.Mode = CipherMode.CBC;
            aes.Padding = PaddingMode.PKCS7;

            using var decryptor = aes.CreateDecryptor();
            using var csDecrypt = new CryptoStream(msDecrypt, decryptor, CryptoStreamMode.Read);
            using var msPlain = new MemoryStream();

            await csDecrypt.CopyToAsync(msPlain);
            var decryptedData = msPlain.ToArray();

            _logger.LogDebug("Data decrypted successfully using key {KeyId}", key.Id);
            return decryptedData;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Decryption failed");
            throw new EncryptionException("Failed to decrypt data", ex);
        }
    }

    public async Task<string> EncryptStringAsync(string plainText, string? keyId = null)
    {
        var bytes = Encoding.UTF8.GetBytes(plainText);
        var encryptedBytes = await EncryptAsync(bytes, keyId);
        return Convert.ToBase64String(encryptedBytes);
    }

    public async Task<string> DecryptStringAsync(string encryptedText, string? keyId = null)
    {
        var encryptedBytes = Convert.FromBase64String(encryptedText);
        var decryptedBytes = await DecryptAsync(encryptedBytes, keyId);
        return Encoding.UTF8.GetString(decryptedBytes);
    }

    public async Task<byte[]> HashAsync(byte[] data, string algorithm = "SHA256")
    {
        return algorithm.ToUpper() switch
        {
            "SHA256" => SHA256.HashData(data),
            "SHA512" => SHA512.HashData(data),
            "MD5" => MD5.HashData(data),
            _ => throw new ArgumentException($"Unsupported hash algorithm: {algorithm}")
        };
    }

    public async Task<string> HashStringAsync(string text, string algorithm = "SHA256")
    {
        var bytes = Encoding.UTF8.GetBytes(text);
        var hash = await HashAsync(bytes, algorithm);
        return Convert.ToHexString(hash).ToLowerInvariant();
    }

    public bool VerifyHash(byte[] data, byte[] hash, string algorithm = "SHA256")
    {
        var computedHash = algorithm.ToUpper() switch
        {
            "SHA256" => SHA256.HashData(data),
            "SHA512" => SHA512.HashData(data),
            "MD5" => MD5.HashData(data),
            _ => throw new ArgumentException($"Unsupported hash algorithm: {algorithm}")
        };

        return hash.SequenceEqual(computedHash);
    }
}

// Key management service
public interface IKeyManagementService
{
    Task<EncryptionKey> GetEncryptionKeyAsync(string keyId);
    Task<EncryptionKey> CreateKeyAsync(string keyId, int keySize = 256);
    Task RevokeKeyAsync(string keyId);
    Task<List<EncryptionKey>> GetActiveKeysAsync();
}

public class EncryptionKey
{
    public string Id { get; set; } = string.Empty;
    public byte[] KeyBytes { get; set; } = Array.Empty<byte>();
    public DateTime CreatedAt { get; set; }
    public DateTime? ExpiresAt { get; set; }
    public bool IsActive { get; set; }
    public string Algorithm { get; set; } = "AES";
    public int KeySize { get; set; }
}

public class EncryptionException : Exception
{
    public EncryptionException(string message) : base(message) { }
    public EncryptionException(string message, Exception innerException) : base(message, innerException) { }
}
```

## Security Pipeline Behaviors

### Authentication Behavior

```csharp
public class AuthenticationBehavior : IPipelineBehavior
{
    private readonly IAuthenticationProvider _authenticationProvider;
    private readonly ISecurityContext _securityContext;
    private readonly ILogger<AuthenticationBehavior> _logger;

    public AuthenticationBehavior(
        IAuthenticationProvider authenticationProvider,
        ISecurityContext securityContext,
        ILogger<AuthenticationBehavior> logger)
    {
        _authenticationProvider = authenticationProvider;
        _securityContext = securityContext;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Check if authentication is required
        var requiresAuth = typeof(TRequest).GetCustomAttribute<AuthorizeAttribute>();

        if (requiresAuth == null)
        {
            // No authentication required
            return await next();
        }

        if (_securityContext.IsAuthenticated)
        {
            // Already authenticated
            return await next();
        }

        // Attempt authentication
        var authContext = CreateAuthenticationContext();
        var authResult = await _authenticationProvider.AuthenticateAsync(authContext);

        if (!authResult.Succeeded)
        {
            _logger.LogWarning("Authentication failed for {RequestType}: {Reason}",
                typeof(TRequest).Name, authResult.FailureReason);

            throw new UnauthorizedAccessException(authResult.FailureReason ?? "Authentication failed");
        }

        // Update security context
        UpdateSecurityContext(authResult);

        _logger.LogDebug("Authentication successful for {RequestType}", typeof(TRequest).Name);

        return await next();
    }

    private AuthenticationContext CreateAuthenticationContext()
    {
        // Create context from current HTTP context, message headers, etc.
        return new AuthenticationContext
        {
            Headers = GetCurrentHeaders(),
            QueryParameters = GetCurrentQueryParameters(),
            Cookies = GetCurrentCookies()
        };
    }

    private void UpdateSecurityContext(AuthenticationResult authResult)
    {
        // Update the security context with authenticated user
        // This would typically involve setting the current principal
    }
}
```

### Authorization Behavior

```csharp
public class AuthorizationBehavior : IPipelineBehavior
{
    private readonly IAuthorizationService _authorizationService;
    private readonly ISecurityContext _securityContext;
    private readonly ILogger<AuthorizationBehavior> _logger;

    public AuthorizationBehavior(
        IAuthorizationService authorizationService,
        ISecurityContext securityContext,
        ILogger<AuthorizationBehavior> logger)
    {
        _authorizationService = authorizationService;
        _securityContext = securityContext;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var authorizeAttribute = typeof(TRequest).GetCustomAttribute<AuthorizeAttribute>();

        if (authorizeAttribute == null)
        {
            // No authorization required
            return await next();
        }

        var currentUser = _securityContext.CurrentUser;
        if (currentUser == null || !currentUser.Identity.IsAuthenticated)
        {
            throw new UnauthorizedAccessException("User must be authenticated");
        }

        // Check policy-based authorization
        if (!string.IsNullOrEmpty(authorizeAttribute.Policy))
        {
            var policyResult = await _authorizationService.AuthorizeAsync(
                currentUser, request, authorizeAttribute.Policy);

            if (!policyResult.Succeeded)
            {
                _logger.LogWarning("Authorization failed for user {UserId} on policy {Policy}: {Reason}",
                    currentUser.Identity.Name, authorizeAttribute.Policy, policyResult.FailureReason);

                throw new UnauthorizedAccessException($"Access denied: {policyResult.FailureReason}");
            }
        }

        // Check role-based authorization
        var requiredRoles = authorizeAttribute.GetRoles();
        if (requiredRoles.Any())
        {
            var hasRequiredRole = requiredRoles.Any(role => currentUser.IsInRole(role));
            if (!hasRequiredRole)
            {
                _logger.LogWarning("Authorization failed for user {UserId}: missing required roles {Roles}",
                    currentUser.Identity.Name, string.Join(", ", requiredRoles));

                throw new UnauthorizedAccessException($"User must have one of the following roles: {string.Join(", ", requiredRoles)}");
            }
        }

        // Check permission-based authorization
        var requiredPermissions = authorizeAttribute.GetPermissions();
        if (requiredPermissions.Any())
        {
            var userPermissions = currentUser.FindAll("permission").Select(c => c.Value).ToHashSet();
            var hasRequiredPermission = requiredPermissions.Any(permission => userPermissions.Contains(permission));

            if (!hasRequiredPermission)
            {
                _logger.LogWarning("Authorization failed for user {UserId}: missing required permissions {Permissions}",
                    currentUser.Identity.Name, string.Join(", ", requiredPermissions));

                throw new UnauthorizedAccessException($"User must have one of the following permissions: {string.Join(", ", requiredPermissions)}");
            }
        }

        _logger.LogDebug("Authorization successful for user {UserId} on {RequestType}",
            currentUser.Identity.Name, typeof(TRequest).Name);

        return await next();
    }
}
```

## Audit Logging

### Audit Service

```csharp
public interface IAuditService
{
    Task LogAsync(AuditEntry entry, CancellationToken cancellationToken = default);
    Task<List<AuditEntry>> SearchAsync(AuditSearchCriteria criteria, CancellationToken cancellationToken = default);
}

public class AuditService : IAuditService
{
    private readonly IAuditRepository _repository;
    private readonly IEncryptionService _encryptionService;
    private readonly ILogger<AuditService> _logger;

    public AuditService(
        IAuditRepository repository,
        IEncryptionService encryptionService,
        ILogger<AuditService> logger)
    {
        _repository = repository;
        _encryptionService = encryptionService;
        _logger = logger;
    }

    public async Task LogAsync(AuditEntry entry, CancellationToken cancellationToken = default)
    {
        try
        {
            // Encrypt sensitive data
            if (!string.IsNullOrEmpty(entry.SensitiveData))
            {
                entry.EncryptedData = await _encryptionService.EncryptStringAsync(entry.SensitiveData);
                entry.SensitiveData = null; // Clear plain text
            }

            // Set audit metadata
            entry.Id = Guid.NewGuid().ToString();
            entry.Timestamp = DateTime.UtcNow;
            entry.Hash = await ComputeEntryHashAsync(entry);

            await _repository.SaveAsync(entry, cancellationToken);

            _logger.LogDebug("Audit entry logged: {Action} by {UserId}", entry.Action, entry.UserId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to log audit entry");
            // Don't throw - audit failure shouldn't break business operations
        }
    }

    private async Task<string> ComputeEntryHashAsync(AuditEntry entry)
    {
        var data = $"{entry.UserId}|{entry.Action}|{entry.Resource}|{entry.Timestamp:O}|{entry.IpAddress}";
        return await _encryptionService.HashStringAsync(data);
    }
}

public class AuditEntry
{
    public string Id { get; set; } = string.Empty;
    public string? UserId { get; set; }
    public string Action { get; set; } = string.Empty;
    public string Resource { get; set; } = string.Empty;
    public string? ResourceId { get; set; }
    public DateTime Timestamp { get; set; }
    public string? IpAddress { get; set; }
    public string? UserAgent { get; set; }
    public AuditStatus Status { get; set; }
    public string? ErrorMessage { get; set; }
    public string? SensitiveData { get; set; } // Plain text (will be cleared)
    public string? EncryptedData { get; set; } // Encrypted version
    public string Hash { get; set; } = string.Empty; // Integrity hash
    public Dictionary<string, object> Metadata { get; set; } = new();
}

public enum AuditStatus
{
    Success,
    Failed,
    Unauthorized,
    Forbidden
}
```

### Audit Behavior

```csharp
public class AuditBehavior : IPipelineBehavior
{
    private readonly IAuditService _auditService;
    private readonly ISecurityContext _securityContext;
    private readonly ILogger<AuditBehavior> _logger;

    public AuditBehavior(
        IAuditService auditService,
        ISecurityContext securityContext,
        ILogger<AuditBehavior> logger)
    {
        _auditService = auditService;
        _securityContext = securityContext;
        _logger = logger;
    }

    public async Task<TResponse> HandleAsync<TRequest, TResponse>(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken = default)
    {
        // Check if auditing is required
        var auditAttribute = typeof(TRequest).GetCustomAttribute<AuditAttribute>();
        if (auditAttribute == null)
        {
            return await next();
        }

        var auditEntry = CreateAuditEntry(request, auditAttribute);

        try
        {
            var response = await next();

            // Success audit
            auditEntry.Status = AuditStatus.Success;
            auditEntry.Metadata["response_type"] = typeof(TResponse).Name;

            await _auditService.LogAsync(auditEntry, cancellationToken);

            return response;
        }
        catch (UnauthorizedAccessException ex)
        {
            auditEntry.Status = AuditStatus.Unauthorized;
            auditEntry.ErrorMessage = ex.Message;
            await _auditService.LogAsync(auditEntry, cancellationToken);
            throw;
        }
        catch (Exception ex)
        {
            auditEntry.Status = AuditStatus.Failed;
            auditEntry.ErrorMessage = ex.Message;
            await _auditService.LogAsync(auditEntry, cancellationToken);
            throw;
        }
    }

    private AuditEntry CreateAuditEntry<TRequest>(TRequest request, AuditAttribute auditAttribute)
    {
        var entry = new AuditEntry
        {
            UserId = _securityContext.CurrentUser?.Identity?.Name,
            Action = auditAttribute.Action ?? GetDefaultAction(typeof(TRequest)),
            Resource = auditAttribute.Resource ?? typeof(TRequest).Name,
            IpAddress = _securityContext.IpAddress,
            UserAgent = _securityContext.UserAgent
        };

        // Add request-specific metadata
        if (auditAttribute.IncludeRequestData)
        {
            entry.SensitiveData = JsonSerializer.Serialize(request);
        }

        // Extract resource ID if available
        var resourceIdProperty = typeof(TRequest).GetProperty("Id") ??
                                typeof(TRequest).GetProperty("UserId") ??
                                typeof(TRequest).GetProperty("EntityId");

        if (resourceIdProperty != null)
        {
            entry.ResourceId = resourceIdProperty.GetValue(request)?.ToString();
        }

        return entry;
    }

    private string GetDefaultAction(Type requestType)
    {
        var name = requestType.Name;

        if (name.StartsWith("Create"))
            return "create";
        if (name.StartsWith("Update"))
            return "update";
        if (name.StartsWith("Delete"))
            return "delete";
        if (name.StartsWith("Get") || name.StartsWith("List") || name.StartsWith("Search"))
            return "read";

        return "unknown";
    }
}

[AttributeUsage(AttributeTargets.Class)]
public class AuditAttribute : Attribute
{
    public string? Action { get; set; }
    public string? Resource { get; set; }
    public bool IncludeRequestData { get; set; } = false;
    public bool IncludeResponseData { get; set; } = false;

    public AuditAttribute(string? action = null, string? resource = null)
    {
        Action = action;
        Resource = resource;
    }
}
```

## Security Configuration

### Security Settings

```yaml
conduit:
  security:
    authentication:
      defaultScheme: "JWT"
      schemes:
        jwt:
          secretKey: "${JWT_SECRET_KEY}"
          issuer: "conduit"
          audience: "api"
          expirationMinutes: 60
          clockSkewMinutes: 5
        apiKey:
          headerName: "X-API-Key"
          queryParameterName: "api_key"

    authorization:
      enablePolicyCache: true
      policyCacheMinutes: 30

    encryption:
      defaultKeyId: "primary"
      algorithm: "AES"
      keySize: 256

    audit:
      enabled: true
      encryptSensitiveData: true
      retentionDays: 2555 # 7 years

    session:
      timeout: 30
      slidingExpiration: true
      requireHttps: true
      sameSite: "Strict"
```

## Best Practices

### Security Design
- **Defense in Depth** - Layer multiple security controls
- **Principle of Least Privilege** - Grant minimum necessary permissions
- **Fail Secure** - Deny access when security checks fail
- **Input Validation** - Validate all inputs at security boundaries

### Authentication
- **Strong Passwords** - Enforce password complexity requirements
- **Multi-Factor Authentication** - Require MFA for sensitive operations
- **Token Expiration** - Use reasonable token expiration times
- **Secure Storage** - Never store passwords in plain text

### Authorization
- **Role-Based Access Control** - Use roles for common permission sets
- **Attribute-Based Access Control** - Use attributes for fine-grained control
- **Resource-Based Authorization** - Check ownership and tenancy
- **Regular Reviews** - Periodically review and audit permissions

### Encryption
- **Encryption at Rest** - Encrypt sensitive data in storage
- **Encryption in Transit** - Use TLS for all network communication
- **Key Management** - Properly manage encryption keys
- **Key Rotation** - Regularly rotate encryption keys

### Monitoring
- **Security Events** - Log all security-relevant events
- **Anomaly Detection** - Monitor for unusual access patterns
- **Real-time Alerts** - Alert on security violations
- **Regular Audits** - Conduct regular security audits

## Next Steps

- **[Pipeline System](Pipeline-System)** - Integrate security behaviors in pipelines
- **[Configuration](Configuration)** - Configure security settings
- **[Resilience](Resilience)** - Add security to resilience patterns
- **[Metrics & Monitoring](Metrics-and-Monitoring)** - Monitor security metrics
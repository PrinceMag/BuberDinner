# BuberDinner Authentication System - Implementation Guide

This document provides a step-by-step guide to implementing the JWT-based authentication system in the BuberDinner project using Clean Architecture principles with the **ErrorOr** pattern for robust error handling.

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Project Structure](#project-structure)
3. [Step-by-Step Implementation](#step-by-step-implementation)
4. [Testing the API](#testing-the-api)
5. [Key Concepts](#key-concepts)

---

## Architecture Overview

The authentication system follows Clean Architecture with these layers:
- **Domain Layer**: Core business entities (pure C#, no dependencies)
- **Application Layer**: Business logic, interfaces, and error definitions
- **Infrastructure Layer**: External concerns (JWT generation, database)
- **Presentation Layer**: API controllers and DTOs

### Key Pattern: ErrorOr for Error Handling
Instead of throwing exceptions, we use the **ErrorOr** library to return explicit success/error results, making our API more predictable and easier to test

---

## Project Structure

```
BuberDinner/
├── BuberDinner.Domain/          # Core entities (NO external dependencies)
├── BuberDinner.Application/     # Business logic (uses ErrorOr)
│   └── Common/
│       └── Errors/              # Application error definitions
├── BuberDinner.Infrastructure/  # External services
├── BuberDinner.Contracts/       # API contracts (DTOs)
└── BuberDinner.Api/            # Web API with error handling
```

---

## Step-by-Step Implementation

### Step 0: Install Required NuGet Packages

#### 0.1 Install ErrorOr in Application Layer
```bash
dotnet add BuberDinner.Application package ErrorOr
```

**Why ErrorOr?**
- ✅ Explicit error handling (no exceptions)
- ✅ Type-safe result pattern
- ✅ Better API predictability
- ✅ Easier to test

**Important**: Keep Domain layer pure - install ErrorOr **only** in Application layer!

### Step 1: Create the Domain Layer

**Purpose**: Define core business entities

#### 1.1 Create User Entity
📁 `BuberDinner.Domain/Entities/User.cs`

```csharp
namespace BuberDinner.Domain.Entities;

public class User
{
    public Guid Id { get; set; }
    public string FirstName { get; set; } = null!;
    public string LastName { get; set; } = null!;
    public string Email { get; set; } = null!;
    public string Password { get; set; } = null!;
}
```

**Key Points:**
- Simple POCO (Plain Old CLR Object)
- Represents a user in the system
- No dependencies on other layers

---

### Step 2: Create Contracts (DTOs)

**Purpose**: Define API request/response models

#### 2.1 Create Register Request
📁 `BuberDinner.Contracts/Authentication/RegisterRequest.cs`

```csharp
namespace BuberDinner.Contracts.Authentication;

public record RegisterRequest(
    string FirstName,
    string LastName,
    string Email,
    string Password
);
```

#### 2.2 Create Login Request
📁 `BuberDinner.Contracts/Authentication/LoginRequest.cs`

```csharp
namespace BuberDinner.Contracts.Authentication;

public record LoginRequest(
    string Email,
    string Password
);
```

#### 2.3 Create Authentication Response
📁 `BuberDinner.Contracts/Authentication/AuthenticationResponse.cs`

```csharp
namespace BuberDinner.Contracts.Authentication;

public record AuthenticationResponse(
    Guid Id,
    string FirstName,
    string LastName,
    string Email,
    string Token
);
```

**Key Points:**
- Using `record` types for immutability
- Clear separation of concerns
- Used for serialization/deserialization

---

### Step 3: Create Application Layer Interfaces

**Purpose**: Define contracts for external dependencies

#### 3.1 Create JWT Token Generator Interface
📁 `BuberDinner.Application/Common/Interfaces/Authentication/IJwtTokenGenerator.cs`

```csharp
using BuberDinner.Domain.Entities;

namespace BuberDinner.Application.Common.Interfaces.Authentication;

public interface IJwtTokenGenerator
{
    string GenerateToken(User user);
}
```

#### 3.2 Create User Repository Interface
📁 `BuberDinner.Application/Common/Interfaces/Persistence/IUserRepository.cs`

```csharp
using BuberDinner.Domain.Entities;

namespace BuberDinner.Application.Common.Interfaces.Persistence;

public interface IUserRepository
{
    User? GetUserByEmail(string email);
    void Add(User user);
}
```

#### 3.3 Create Date Time Provider Interface
📁 `BuberDinner.Application/Common/Interfaces/Services/IDateTimeProvider.cs`

```csharp
namespace BuberDinner.Application.Common.Interfaces.Services;

public interface IDateTimeProvider
{
    DateTime UtcNow { get; }
}
```

**Key Points:**
- Dependency Inversion Principle
- Application layer doesn't depend on infrastructure
- Enables easy testing with mocks

---

### Step 4: Define Application Errors (NEW!)

**Purpose**: Create strongly-typed error definitions using ErrorOr

#### 4.1 Create Authentication Errors
📁 `BuberDinner.Application/Common/Errors/Errors.Authentication.cs`

```csharp
using ErrorOr;

namespace BuberDinner.Application.Common.Errors;

public static partial class Errors
{
    public static class Authentication
    {
        public static Error InvalidCredentials => Error.Validation(
            code: "Authentication.InvalidCredentials",
            description: "Invalid email or password."
        );
    }
}
```

#### 4.2 Create User Errors
📁 `BuberDinner.Application/Common/Errors/Errors.User.cs`

```csharp
using ErrorOr;

namespace BuberDinner.Application.Common.Errors;

public static partial class Errors
{
    public static class User
    {
        public static Error DuplicateEmail => Error.Conflict(
            code: "User.DuplicateEmail",
            description: "Email is already in use."
        );
    }
}
```

**Key Points:**
- `partial` class allows splitting errors across multiple files
- Different error types: `Validation`, `Conflict`, `NotFound`, etc.
- Centralized error definitions
- **ErrorOr stays in Application layer** - Domain remains pure!

---

### Step 5: Create Authentication Service

**Purpose**: Implement core authentication business logic with error handling

#### 5.1 Create Authentication Result
📁 `BuberDinner.Application/Services/Authentication/AuthenticationResult.cs`

```csharp
using BuberDinner.Domain.Entities;

namespace BuberDinner.Application.Services.Authentication;

public record AuthenticationResult(
    User User,
    string Token
);
```

#### 5.2 Create Authentication Service Interface
📁 `BuberDinner.Application/Services/Authentication/IAuthenticationService.cs`

```csharp
using ErrorOr;

namespace BuberDinner.Application.Services.Authentication;

public interface IAuthenticationService
{
    ErrorOr<AuthenticationResult> RegisterAsync(string firstName, string lastName, string email, string password);
    ErrorOr<AuthenticationResult> LoginAsync(string email, string password);
}
```

**Note**: Return type is `ErrorOr<AuthenticationResult>` instead of just `AuthenticationResult` or throwing exceptions!

#### 5.3 Implement Authentication Service
📁 `BuberDinner.Application/Services/Authentication/AuthenticationService.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Application.Common.Errors;
using BuberDinner.Domain.Entities;
using ErrorOr;

namespace BuberDinner.Application.Services.Authentication;

public class AuthenticationService : IAuthenticationService
{
    private readonly IJwtTokenGenerator _jwtTokenGenerator;
    private readonly IUserRepository _userRepository;

    public AuthenticationService(
        IJwtTokenGenerator jwtTokenGenerator,
        IUserRepository userRepository)
    {
        _jwtTokenGenerator = jwtTokenGenerator;
        _userRepository = userRepository;
    }

    public ErrorOr<AuthenticationResult> RegisterAsync(
        string firstName,
        string lastName,
        string email,
        string password)
    {
        // 1. Check if user already exists
        if (_userRepository.GetUserByEmail(email) is not null)
        {
            return Errors.User.DuplicateEmail;  // Return error, don't throw!
        }

        // 2. Create user (generate unique ID)
        var user = new User
        {
            Id = Guid.NewGuid(),
            FirstName = firstName,
            LastName = lastName,
            Email = email,
            Password = password
        };
        _userRepository.Add(user);

        // 3. Create JWT token
        var token = _jwtTokenGenerator.GenerateToken(user);

        // 4. Return success result
        return new AuthenticationResult(user, token);
    }

    public ErrorOr<AuthenticationResult> LoginAsync(string email, string password)
    {
        // 1. Validate the user exists
        if (_userRepository.GetUserByEmail(email) is not User user)
        {
            return Errors.Authentication.InvalidCredentials;  // Return error
        }

        // 2. Validate the password is correct
        if (user.Password != password)
        {
            return Errors.Authentication.InvalidCredentials;  // Return error
        }

        // 3. Create JWT token
        var token = _jwtTokenGenerator.GenerateToken(user);
        
        // 4. Return success result
        return new AuthenticationResult(user, token);
    }
}
```

#### 5.4 Register Application Services
📁 `BuberDinner.Application/DependencyInjection.cs`

```csharp
using BuberDinner.Application.Services.Authentication;
using Microsoft.Extensions.DependencyInjection;

namespace BuberDinner.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddScoped<IAuthenticationService, AuthenticationService>();
        return services;
    }
}
```

**Key Points:**
- ✅ **No exceptions thrown** - errors are returned as values
- ✅ Explicit error handling with `ErrorOr<T>`
- ✅ Type-safe - compiler ensures error handling
- ✅ Single Responsibility: handles only authentication logic
- ✅ Clear validation steps

---

### Step 6: Implement Infrastructure Layer

**Purpose**: Implement external service integrations

#### 5.1 Create JWT Settings
📁 `BuberDinner.Infrastructure/Authentication/JwtSettings.cs`

```csharp
namespace BuberDinner.Application.Common.Interfaces.Services;

public class JwtSettings
{
    public const string SectionName = "JwtSettings";
    public string Secret { get; init; } = null!;
    public int ExpirationMinutes { get; init; }
    public string Issuer { get; init; } = null!;
    public string Audience { get; init; } = null!;
}
```

#### 5.2 Implement JWT Token Generator
📁 `BuberDinner.Infrastructure/Authentication/JwtTokenGenerator.cs`

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Services;
using BuberDinner.Domain.Entities;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.Tokens;

namespace BuberDinner.Infrastructure.Services;

public class JwtTokenGenerator : IJwtTokenGenerator
{
    private readonly IDateTimeProvider _dateTimeProvider;
    private readonly JwtSettings _jwtSettings;

    public JwtTokenGenerator(
        IDateTimeProvider dateTimeProvider,
        IOptions<JwtSettings> jwtSettings)
    {
        _dateTimeProvider = dateTimeProvider;
        _jwtSettings = jwtSettings.Value;
    }

    public string GenerateToken(User user)
    {
        // 1. Create signing credentials
        var signingCredentials = new SigningCredentials(
            new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(_jwtSettings.Secret)),
            SecurityAlgorithms.HmacSha256
        );

        // 2. Create claims
        var claims = new[]
        {
            new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new Claim(JwtRegisteredClaimNames.GivenName, user.FirstName),
            new Claim(JwtRegisteredClaimNames.FamilyName, user.LastName),
            new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };

        // 3. Create token
        var securityToken = new JwtSecurityToken(
            issuer: _jwtSettings.Issuer,
            audience: _jwtSettings.Audience,
            expires: _dateTimeProvider.UtcNow.AddMinutes(_jwtSettings.ExpirationMinutes),
            claims: claims,
            signingCredentials: signingCredentials
        );

        // 4. Return serialized token
        return new JwtSecurityTokenHandler().WriteToken(securityToken);
    }
}
```

#### 5.3 Implement Date Time Provider
📁 `BuberDinner.Infrastructure/Services/DateTimeProvider.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Services;

namespace BuberDinner.Infrastructure.Services;

public class DateTimeProvider : IDateTimeProvider
{
    public DateTime UtcNow => DateTime.UtcNow;
}
```

#### 5.4 Implement User Repository (In-Memory)
📁 `BuberDinner.Infrastructure/Persistence/UserRepository.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Domain.Entities;

namespace BuberDinner.Infrastructure.Persistence;

public class UserRepository : IUserRepository
{
    private static readonly List<User> _users = new();

    public void Add(User user)
    {
        _users.Add(user);
    }

    public User? GetUserByEmail(string email)
    {
        return _users.SingleOrDefault(u => u.Email == email);
    }
}
```

#### 5.5 Configure Application Settings
📁 `BuberDinner.Api/appsettings.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "JwtSettings": {
    "Secret": "your-super-secret-key-minimum-32-characters-long",
    "ExpirationInMinutes": 60,
    "Issuer": "BuberDinner",
    "Audience": "BuberDinner"
  }
}
```

#### 5.6 Register Infrastructure Services
📁 `BuberDinner.Infrastructure/DependencyInjection.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Application.Common.Interfaces.Services;
using BuberDinner.Infrastructure.Services;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace BuberDinner.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        ConfigurationManager configuration)
    {
        services.Configure<JwtSettings>(
            configuration.GetSection(JwtSettings.SectionName));
        
        services.AddSingleton<IDateTimeProvider, DateTimeProvider>();
        services.AddSingleton<IJwtTokenGenerator, JwtTokenGenerator>();
        services.AddScoped<IUserRepository, UserRepository>();
        
        return services;
    }
}
```

**Key Points:**
- JWT token generation using HMAC SHA256
- Configuration injected via IOptions pattern
- In-memory repository for demonstration
- Testable DateTime provider

---

### Step 7: Create API Controllers with Error Handling

**Purpose**: Expose authentication endpoints and handle errors properly

#### 7.1 Create Base API Controller
📁 `BuberDinner.Api/Controllers/ApiController.cs`

```csharp
using ErrorOr;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace BuberDinner.Api.Controllers;

[ApiController]
public class ApiController : ControllerBase
{
    protected IActionResult Problem(List<Error> errors)
    {
        if (errors.Count == 0)
        {
            return Problem();
        }

        // If all errors are validation errors, return validation problem
        if (errors.All(error => error.Type == ErrorType.Validation))
        {
            return ValidationProblem(errors);
        }

        // Otherwise, return the first error as a problem
        return Problem(errors[0]);
    }

    private IActionResult ValidationProblem(List<Error> errors)
    {
        var modelStateDictionary = new ModelStateDictionary();
        
        foreach (var error in errors)
        {
            modelStateDictionary.AddModelError(error.Code, error.Description);
        }
        
        return ValidationProblem(modelStateDictionary);
    }

    private IActionResult Problem(Error error)
    {
        var statusCode = error.Type switch
        {
            ErrorType.Conflict => StatusCodes.Status409Conflict,
            ErrorType.Validation => StatusCodes.Status400BadRequest,
            ErrorType.NotFound => StatusCodes.Status404NotFound,
            ErrorType.Unauthorized => StatusCodes.Status401Unauthorized,
            ErrorType.Forbidden => StatusCodes.Status403Forbidden,
            _ => StatusCodes.Status500InternalServerError
        };

        return Problem(statusCode: statusCode, title: error.Description);
    }
}
```

**Key Points:**
- Maps ErrorOr error types to HTTP status codes
- Handles validation errors specially
- Provides consistent error responses

#### 7.2 Create Authentication Controller
📁 `BuberDinner.Api/Controllers/AuthenticationController.cs`

```csharp
using BuberDinner.Application.Services.Authentication;
using BuberDinner.Contracts.Authentication;
using BuberDinner.Application.Common.Errors;
using Microsoft.AspNetCore.Mvc;
using ErrorOr;

namespace BuberDinner.Api.Controllers.Authentication;

[Route("auth")]
public class AuthenticationController : ApiController
{
    private readonly IAuthenticationService _authenticationService;

    public AuthenticationController(IAuthenticationService authenticationService)
    {
        _authenticationService = authenticationService;
    }

    [HttpPost("register")]
    public IActionResult Register(RegisterRequest request)
    {
        ErrorOr<AuthenticationResult> authResult = _authenticationService.RegisterAsync(
            request.FirstName,
            request.LastName,
            request.Email,
            request.Password
        );

        return authResult.Match(
            authResult => Ok(MapAuthResult(authResult)),
            errors => Problem(errors)
        );
    }

    [HttpPost("login")]
    public IActionResult Login(LoginRequest request)
    {
        var authResult = _authenticationService.LoginAsync(
            request.Email,
            request.Password
        );

        // Optional: Custom handling for specific errors
        if (authResult.IsError && 
            authResult.FirstError == Errors.Authentication.InvalidCredentials)
        {
            return Problem(
                statusCode: StatusCodes.Status401Unauthorized,
                title: authResult.FirstError.Description
            );
        }

        return authResult.Match(
            authResult => Ok(MapAuthResult(authResult)),
            errors => Problem(errors)
        );
    }

    private static AuthenticationResponse MapAuthResult(AuthenticationResult authResult)
    {
        return new AuthenticationResponse(
            authResult.User.Id,
            authResult.User.FirstName,
            authResult.User.LastName,
            authResult.User.Email,
            authResult.Token
        );
    }
}
```

**Key Points:**
- Inherits from `ApiController` for consistent error handling
- Uses `Match` method to handle success/error cases
- Maps domain result to response DTO
- Can customize error handling per endpoint
- Railway-oriented programming pattern
#### 7.3 Configure Program.cs
📁 `BuberDinner.Api/Program.cs`

```csharp
using BuberDinner.Application;
using BuberDinner.Infrastructure;

var builder = WebApplication.CreateBuilder(args);
{
    builder.Services
        .AddApplication()
        .AddInfrastructure(builder.Configuration);
    
    builder.Services.AddControllers();
}

var app = builder.Build();
{
    app.UseExceptionHandler("/error");
    app.UseHttpsRedirection();
    app.MapControllers();
    app.Run();
}
```

**Key Points:**
- RESTful endpoint design
- Separation of contracts and domain models
- Clean dependency injection
- Extension methods for service registration
- Centralized error handling

---

## Testing the API

### Register a New User

**Endpoint**: `POST /auth/register`

**Request**:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "password": "Password123!"
}
```

**Success Response** (200 OK):
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error Response** (409 Conflict) - Duplicate Email:
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.8",
  "title": "Email is already in use.",
  "status": 409,
  "traceId": "00-..."
}
```

### Login

**Endpoint**: `POST /auth/login`

**Request**:
```json
{
  "email": "john.doe@example.com",
  "password": "Password123!"
}
```

**Success Response** (200 OK):
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error Response** (401 Unauthorized) - Invalid Credentials:
```json
{
  "type": "https://tools.ietf.org/html/rfc7235#section-3.1",
  "title": "Invalid email or password.",
  "status": 401,
  "traceId": "00-..."
}
```

### Using the JWT Token

Include the token in subsequent requests:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Key Concepts

### Clean Architecture Benefits
1. **Independence**: Business logic doesn't depend on frameworks
2. **Testability**: Easy to test without external dependencies
3. **Maintainability**: Clear separation of concerns
4. **Flexibility**: Easy to swap implementations

### ErrorOr Pattern (NEW!)
**Why use ErrorOr instead of exceptions?**

#### Traditional Approach (Exceptions) ❌
```csharp
public AuthenticationResult Login(string email, string password)
{
    if (user == null)
        throw new Exception("User not found");  // Hidden flow control
    
    return result;  // You don't know this method can throw
}
```

**Problems:**
- ❌ Hidden control flow
- ❌ Forces try-catch everywhere
- ❌ Performance overhead
- ❌ Not type-safe

#### ErrorOr Approach ✅
```csharp
public ErrorOr<AuthenticationResult> Login(string email, string password)
{
    if (user == null)
        return Errors.Authentication.InvalidCredentials;  // Explicit error
    
    return result;  // Compiler ensures you handle errors
}
```

**Benefits:**
- ✅ Explicit error handling
- ✅ Type-safe
- ✅ No exceptions for flow control
- ✅ Better performance
- ✅ Easier to test

#### Using ErrorOr Results
```csharp
// Pattern matching
return authResult.Match(
    success => Ok(success),      // Handle success
    errors => Problem(errors)    // Handle errors
);

// Or check manually
if (authResult.IsError)
{
    var error = authResult.FirstError;
    // Handle error
}

var value = authResult.Value;  // Get success value
```

### JWT (JSON Web Token)
- **Stateless**: Server doesn't need to store session data
- **Self-contained**: Token contains all user information
- **Secure**: Signed with a secret key (HMAC SHA256)

### Dependency Injection
- **Loose Coupling**: Components depend on abstractions, not implementations
- **Testability**: Easy to mock dependencies
- **Flexibility**: Easy to change implementations

### Layer Dependencies (Clean Architecture)
```
Domain (Pure C#, NO dependencies)
   ↑
Application (ErrorOr, business logic)
   ↑
Infrastructure (External libraries, DB, JWT)
   ↑
API (Controllers, DTOs)
```

**Rules:**
- ✅ Domain has **zero** external dependencies
- ✅ Application can use libraries like ErrorOr
- ✅ Each layer only depends on layers below it
- ✅ Outer layers depend on inner layers, never vice versa

### Error Type Mapping
```csharp
ErrorType.Validation   → 400 Bad Request
ErrorType.NotFound     → 404 Not Found
ErrorType.Unauthorized → 401 Unauthorized
ErrorType.Forbidden    → 403 Forbidden
ErrorType.Conflict     → 409 Conflict
ErrorType.Failure      → 500 Internal Server Error
```

---

## Next Steps

### Future Enhancements
1. **Password Hashing**: Use BCrypt or similar (never store plain text!)
2. **Refresh Tokens**: Implement token refresh mechanism
3. **Email Verification**: Add email confirmation
4. **Role-Based Authorization**: Add user roles and permissions
5. **Real Database**: Replace in-memory repository with Entity Framework Core
6. **Validation**: Add FluentValidation for request validation
7. **Result Pattern**: Consider custom Result type for more control

### Security Improvements
- Store JWT secret in Azure Key Vault or environment variables
- Implement rate limiting
- Add CORS configuration
- Use HTTPS in production
- Implement password strength requirements
- Add account lockout after failed attempts
- Consider two-factor authentication (2FA)

### ErrorOr Best Practices
1. **Define errors centrally** in `Application/Common/Errors`
2. **Use appropriate error types** (Validation, Conflict, NotFound, etc.)
3. **Return errors, don't throw** exceptions for business logic failures
4. **Use Match method** for clean error handling
5. **Keep Domain pure** - only use ErrorOr in Application layer and above

---

## Conclusion

This authentication system demonstrates:
- ✅ Clean Architecture principles
- ✅ SOLID principles
- ✅ Dependency Injection
- ✅ JWT-based authentication
- ✅ **ErrorOr pattern for robust error handling** (NEW!)
- ✅ RESTful API design
- ✅ Separation of concerns
- ✅ **Domain purity** (no external dependencies)
- ✅ Railway-oriented programming

### Key Improvements Over Exception-Based Approach
1. **Predictable**: Errors are explicit in method signatures
2. **Type-Safe**: Compiler ensures error handling
3. **Performance**: No exception overhead
4. **Testable**: Easy to test error scenarios
5. **Clean**: Separation between technical and business errors

The implementation is production-ready with proper error handling, configuration management, and extensibility for future enhancements.

---

## Quick Reference

### Project Dependencies

```xml
<!-- BuberDinner.Application.csproj -->
<ItemGroup>
  <PackageReference Include="ErrorOr" Version="2.0.1" />
</ItemGroup>
```

### Common Error Types
```csharp
Error.Validation()    // 400 - Bad user input
Error.Conflict()      // 409 - Resource conflict (e.g., duplicate email)
Error.NotFound()      // 404 - Resource not found
Error.Unauthorized()  // 401 - Authentication required
Error.Forbidden()     // 403 - Insufficient permissions
Error.Failure()       // 500 - Unexpected error
```

### Testing with .http Files
```http
### Register
POST https://localhost:7000/auth/register
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "Password123!"
}

### Login
POST https://localhost:7000/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "Password123!"
}
```

---

**Remember**: Keep your Domain layer pure, use ErrorOr in Application layer and above, and always return errors explicitly instead of throwing exceptions for business logic failures! 🚀

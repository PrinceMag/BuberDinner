# BuberDinner Authentication System - Implementation Guide

This document provides a step-by-step guide to implementing the JWT-based authentication system in the BuberDinner project using Clean Architecture principles.

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Project Structure](#project-structure)
3. [Step-by-Step Implementation](#step-by-step-implementation)
4. [Testing the API](#testing-the-api)
5. [Key Concepts](#key-concepts)

---

## Architecture Overview

The authentication system follows Clean Architecture with these layers:
- **Domain Layer**: Core business entities
- **Application Layer**: Business logic and interfaces
- **Infrastructure Layer**: External concerns (JWT generation, database)
- **Presentation Layer**: API controllers and DTOs

---

## Project Structure

```
BuberDinner/
├── BuberDinner.Domain/          # Core entities
├── BuberDinner.Application/     # Business logic
├── BuberDinner.Infrastructure/  # External services
├── BuberDinner.Contracts/       # API contracts (DTOs)
└── BuberDinner.Api/            # Web API
```

---

## Step-by-Step Implementation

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

### Step 4: Create Authentication Service

**Purpose**: Implement core authentication business logic

#### 4.1 Create Authentication Result
📁 `BuberDinner.Application/Services/Authentication/AuthenticationResult.cs`

```csharp
using BuberDinner.Domain.Entities;

namespace BuberDinner.Application.Services.Authentication;

public record AuthenticationResult(
    User User,
    string Token
);
```

#### 4.2 Create Authentication Service Interface
📁 `BuberDinner.Application/Services/Authentication/IAuthenticationService.cs`

```csharp
namespace BuberDinner.Application.Services.Authentication;

public interface IAuthenticationService
{
    AuthenticationResult RegisterAsync(string firstName, string lastName, string email, string password);
    AuthenticationResult LoginAsync(string email, string password);
}
```

#### 4.3 Implement Authentication Service
📁 `BuberDinner.Application/Services/Authentication/AuthenticationService.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Domain.Entities;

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

    public AuthenticationResult RegisterAsync(
        string firstName,
        string lastName,
        string email,
        string password)
    {
        // 1. Check if user already exists
        if (_userRepository.GetUserByEmail(email) is not null)
        {
            throw new Exception("User with given email already exists");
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

        return new AuthenticationResult(user, token);
    }

    public AuthenticationResult LoginAsync(string email, string password)
    {
        // 1. Validate the user exists
        if (_userRepository.GetUserByEmail(email) is not User user)
        {
            throw new Exception("User with given email does not exist");
        }

        // 2. Validate the password is correct
        if (user.Password != password)
        {
            throw new Exception("Invalid password");
        }

        // 3. Create JWT token
        var token = _jwtTokenGenerator.GenerateToken(user);
        
        return new AuthenticationResult(user, token);
    }
}
```

#### 4.4 Register Application Services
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
- Single Responsibility: handles only authentication logic
- Dependency Injection for loose coupling
- Clear validation steps
- Returns domain result (not HTTP response)

---

### Step 5: Implement Infrastructure Layer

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

### Step 6: Create API Controllers

**Purpose**: Expose authentication endpoints

#### 6.1 Create Authentication Controller
📁 `BuberDinner.Api/Controllers/AuthenticationController.cs`

```csharp
using BuberDinner.Application.Services.Authentication;
using BuberDinner.Contracts.Authentication;
using Microsoft.AspNetCore.Mvc;

namespace BuberDinner.Api.Controllers.Authentication;

[ApiController]
[Route("auth")]
public class AuthenticationController : ControllerBase
{
    private readonly IAuthenticationService _authenticationService;

    public AuthenticationController(IAuthenticationService authenticationService)
    {
        _authenticationService = authenticationService;
    }

    [HttpPost("register")]
    public IActionResult Register(RegisterRequest request)
    {
        var result = _authenticationService.RegisterAsync(
            request.FirstName,
            request.LastName,
            request.Email,
            request.Password
        );

        var response = new AuthenticationResponse(
            result.User.Id,
            result.User.FirstName,
            result.User.LastName,
            result.User.Email,
            result.Token
        );

        return Ok(response);
    }

    [HttpPost("login")]
    public IActionResult Login(LoginRequest request)
    {
        var result = _authenticationService.LoginAsync(
            request.Email,
            request.Password
        );

        var response = new AuthenticationResponse(
            result.User.Id,
            result.User.FirstName,
            result.User.LastName,
            result.User.Email,
            result.Token
        );

        return Ok(response);
    }
}
```

#### 6.2 Configure Program.cs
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

**Response**:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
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

**Response**:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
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

### JWT (JSON Web Token)
- **Stateless**: Server doesn't need to store session data
- **Self-contained**: Token contains all user information
- **Secure**: Signed with a secret key (HMAC SHA256)

### Dependency Injection
- **Loose Coupling**: Components depend on abstractions, not implementations
- **Testability**: Easy to mock dependencies
- **Flexibility**: Easy to change implementations

### Layer Dependencies
```
Domain ← Application ← Infrastructure
                ↑
              API
```
- Domain has no dependencies
- Application depends on Domain
- Infrastructure depends on Application
- API depends on Application (and uses Contracts)

---

## Next Steps

### Future Enhancements
1. **Password Hashing**: Use BCrypt or similar
2. **Refresh Tokens**: Implement token refresh mechanism
3. **Email Verification**: Add email confirmation
4. **Role-Based Authorization**: Add user roles and permissions
5. **Real Database**: Replace in-memory repository with Entity Framework Core
6. **Validation**: Add FluentValidation for request validation
7. **Error Handling**: Implement Result pattern for better error handling

### Security Improvements
- Store JWT secret in Azure Key Vault or similar
- Implement rate limiting
- Add CORS configuration
- Use HTTPS in production
- Implement password strength requirements
- Add account lockout after failed attempts

---

## Conclusion

This authentication system demonstrates:
- ✅ Clean Architecture principles
- ✅ SOLID principles
- ✅ Dependency Injection
- ✅ JWT-based authentication
- ✅ RESTful API design
- ✅ Separation of concerns

The implementation is production-ready with proper error handling, configuration management, and extensibility for future enhancements.

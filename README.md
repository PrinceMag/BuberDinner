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
- **Application Layer**: Business logic, interfaces, and error definitions (uses CQRS)
- **Infrastructure Layer**: External concerns (JWT generation, database)
- **Presentation Layer**: API controllers and DTOs

### Key Patterns

#### 1. CQRS (Command Query Responsibility Segregation)
- **Commands**: Operations that modify state (Register)
- **Queries**: Operations that read data (Login)
- **MediatR**: Mediator pattern library that decouples requests from handlers

#### 2. ErrorOr for Error Handling
Instead of throwing exceptions, we use the **ErrorOr** library to return explicit success/error results, making our API more predictable and easier to test

---

## Project Structure

```
BuberDinner/
├── BuberDinner.Domain/          # Core entities (NO external dependencies)
├── BuberDinner.Application/     # Business logic (uses ErrorOr, MediatR & FluentValidation)
│   ├── Authentication/
│   │   ├── Commands/            # Write operations (Register)
│   │   │   └── Register/
│   │   │       ├── RegisterCommand.cs
│   │   │       ├── RegisterCommandHandler.cs
│   │   │       └── RegisterCommandValidator.cs  # NEW!
│   │   ├── Queries/             # Read operations (Login)
│   │   │   └── Login/
│   │   │       ├── LoginQuery.cs
│   │   │       ├── LoginQueryHandler.cs
│   │   │       └── LoginQueryValidator.cs      # NEW!
│   │   └── Common/              # Shared authentication models
│   └── Common/
│       ├── Behaviors/           # MediatR Pipeline Behaviors (NEW!)
│       │   └── ValidateBehavior.cs
│       ├── Errors/              # Application error definitions
│       └── Interfaces/          # Abstraction contracts
├── BuberDinner.Infrastructure/  # External services
├── BuberDinner.Contracts/       # API contracts (DTOs)
└── BuberDinner.Api/            # Web API with error handling & Mapster
```

---

## Step-by-Step Implementation

### Step 0: Install Required NuGet Packages

#### 0.1 Install ErrorOr in Application Layer
```bash
dotnet add BuberDinner.Application package ErrorOr
```

#### 0.2 Install MediatR in Application Layer
```bash
dotnet add BuberDinner.Application package MediatR
dotnet add BuberDinner.Application package MediatR.Extensions.Microsoft.DependencyInjection
```

#### 0.3 Install FluentValidation in Application Layer
```bash
dotnet add BuberDinner.Application package FluentValidation
dotnet add BuberDinner.Application package FluentValidation.AspNetCore
```

#### 0.4 Install Mapster in API Layer
```bash
dotnet add BuberDinner.Api package Mapster
dotnet add BuberDinner.Api package Mapster.DependencyInjection
```

**Why MediatR?**
- ✅ Implements CQRS pattern
- ✅ Decouples controllers from business logic
- ✅ Single responsibility per handler
- ✅ Easy to test in isolation
- ✅ Built-in pipeline behaviors for cross-cutting concerns

**Why ErrorOr?**
- ✅ Explicit error handling (no exceptions)
- ✅ Type-safe result pattern
- ✅ Better API predictability
- ✅ Easier to test

**Why FluentValidation?**
- ✅ Declarative validation rules
- ✅ Strongly-typed validation
- ✅ Reusable validation logic
- ✅ Integrates with MediatR pipeline
- ✅ Clear separation of validation concerns

**Why Mapster?**
- ✅ High-performance object mapping
- ✅ Convention-based configuration
- ✅ Reduces boilerplate code
- ✅ Automatic property mapping
- ✅ Custom mapping configurations

**Important**: Keep Domain layer pure - install ErrorOr and MediatR **only** in Application layer!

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

### Step 5: Implement CQRS with MediatR (NEW!)

**Purpose**: Separate read and write operations using Command Query Responsibility Segregation

#### 5.1 Create Shared Authentication Result
📁 `BuberDinner.Application/Authentication/Common/AuthenticationResult.cs`

```csharp
using BuberDinner.Domain.Entities;

namespace BuberDinner.Application.Authentication.Common;

public record AuthenticationResult(
    User User,
    string Token
);
```

#### 5.2 Create Register Command
📁 `BuberDinner.Application/Authentication/Commands/Register/RegisterCommand.cs`

```csharp
using BuberDinner.Application.Authentication.Common;
using ErrorOr;
using MediatR;

namespace BuberDinner.Application.Authentication.Commands.Register;

public record RegisterCommand(
    string FirstName,
    string LastName,
    string Email,
    string Password
) : IRequest<ErrorOr<AuthenticationResult>>;
```

**Key Points:**
- `IRequest<T>` marks this as a MediatR request
- Returns `ErrorOr<AuthenticationResult>` for type-safe error handling
- Immutable record type for data transfer

#### 5.3 Create Register Command Handler
📁 `BuberDinner.Application/Authentication/Commands/Register/RegisterCommandHandler.cs`

```csharp
using BuberDinner.Application.Authentication.Common;
using BuberDinner.Application.Common.Errors;
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Domain.Entities;
using ErrorOr;
using MediatR;

namespace BuberDinner.Application.Authentication.Commands.Register;

public class RegisterCommandHandler : IRequestHandler<RegisterCommand, ErrorOr<AuthenticationResult>>
{
    private readonly IUserRepository _userRepository;
    private readonly IJwtTokenGenerator _jwtTokenGenerator;

    public RegisterCommandHandler(
        IUserRepository userRepository,
        IJwtTokenGenerator jwtTokenGenerator)
    {
        _userRepository = userRepository;
        _jwtTokenGenerator = jwtTokenGenerator;
    }

    public async Task<ErrorOr<AuthenticationResult>> Handle(
        RegisterCommand command,
        CancellationToken cancellationToken)
    {
        // 1. Check if user already exists
        if (_userRepository.GetUserByEmail(command.Email) is not null)
        {
            return Errors.User.DuplicateEmail;
        }

        // 2. Create user (generate unique ID)
        var user = new User
        {
            Id = Guid.NewGuid(),
            FirstName = command.FirstName,
            LastName = command.LastName,
            Email = command.Email,
            Password = command.Password
        };
        _userRepository.Add(user);

        // 3. Create JWT token
        var token = _jwtTokenGenerator.GenerateToken(user);

        // 4. Return success result
        return new AuthenticationResult(user, token);
    }
}
```

#### 5.4 Create Login Query
📁 `BuberDinner.Application/Authentication/Queries/Login/LoginQuery.cs`

```csharp
using BuberDinner.Application.Authentication.Common;
using ErrorOr;
using MediatR;

namespace BuberDinner.Application.Authentication.Queies.Login;

public record LoginQuery(
    string Email,
    string Password
) : IRequest<ErrorOr<AuthenticationResult>>;
```

**Note**: The namespace uses "Queies" (typo in actual implementation) instead of "Queries"

**Key Points:**
- Query (read operation) instead of Command
- Same return type pattern with ErrorOr

#### 5.5 Create Login Query Handler
📁 `BuberDinner.Application/Authentication/Queries/Login/LoginQueryHandler.cs`

```csharp
using BuberDinner.Application.Authentication.Common;
using BuberDinner.Application.Authentication.Queies.Login;
using BuberDinner.Application.Common.Errors;
using BuberDinner.Application.Common.Interfaces.Authentication;
using BuberDinner.Application.Common.Interfaces.Persistence;
using BuberDinner.Domain.Entities;
using ErrorOr;
using MediatR;

namespace BuberDinner.Application.Authentication.Queries.Login;

public class LoginQueryHandler : IRequestHandler<LoginQuery, ErrorOr<AuthenticationResult>>
{
    private readonly IUserRepository _userRepository;
    private readonly IJwtTokenGenerator _jwtTokenGenerator;

    public LoginQueryHandler(
        IUserRepository userRepository,
        IJwtTokenGenerator jwtTokenGenerator)
    {
        _userRepository = userRepository;
        _jwtTokenGenerator = jwtTokenGenerator;
    }

    public async Task<ErrorOr<AuthenticationResult>> Handle(
        LoginQuery query,
        CancellationToken cancellationToken)
    {
        // 1. Validate the user exists
        if (_userRepository.GetUserByEmail(query.Email) is not User user)
        {
            return Errors.Authentication.InvalidCredentials;
        }

        // 2. Validate the password is correct
        if (user.Password != query.Password)
        {
            return Errors.Authentication.InvalidCredentials;
        }

        // 3. Create JWT token
        var token = _jwtTokenGenerator.GenerateToken(user);

        // 4. Return success result
        return new AuthenticationResult(user, token);
    }
}
```

#### 5.6 Register MediatR Services
📁 `BuberDinner.Application/DependencyInjection.cs`

```csharp
using MediatR;
using Microsoft.Extensions.DependencyInjection;

namespace BuberDinner.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddMediatR(typeof(DependencyInjection).Assembly);
        return services;
    }
}
```

**Key Points:**
- ✅ **Automatic handler registration** - MediatR scans assembly for handlers
- ✅ No manual service registration needed per handler
- ✅ CQRS pattern implemented
- ✅ Single responsibility per handler
- ✅ Async/await support built-in

---

### Step 6: Add FluentValidation with MediatR Pipeline Behavior (NEW!)

**Purpose**: Automatically validate requests before they reach handlers using MediatR pipeline

#### 6.1 Create Validation Behavior
📁 `BuberDinner.Application/Common/Behaviors/ValidateBehavior.cs`

```csharp
using ErrorOr;
using FluentValidation;
using MediatR;

namespace BuberDinner.Application.Common.Behaviors;

public class ValidateBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
where TRequest : IRequest<TResponse>
where TResponse : IErrorOr
{
    private readonly IValidator<TRequest>? _validator;

    public ValidateBehavior(IValidator<TRequest>? validator = null)
    {
        _validator = validator;
    }

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        // If no validator exists, continue to next behavior/handler
        if (_validator is null)
        {
            return await next();
        }

        // Validate the request
        var validationResult = await _validator.ValidateAsync(request, cancellationToken);
        
        // If valid, continue to next behavior/handler
        if (validationResult.IsValid)
        {
            return await next();
        }

        // Convert validation failures to ErrorOr errors
        var errors = validationResult.Errors
            .ConvertAll(validationFailure => Error.Validation(
                validationFailure.PropertyName,
                validationFailure.ErrorMessage
            ));

        return (dynamic)errors;
    }
}
```

**Key Points:**
- ✅ **Pipeline Behavior** - Executes before every handler
- ✅ **Optional Validation** - Only validates if validator exists
- ✅ **ErrorOr Integration** - Converts FluentValidation errors to ErrorOr
- ✅ **Short-circuits** - Prevents handler execution if validation fails
- ✅ **Type-safe** - Uses generics with constraints

#### 6.2 Create Register Command Validator
📁 `BuberDinner.Application/Authentication/Commands/Register/RegisterCommandValidator.cs`

```csharp
using FluentValidation;

namespace BuberDinner.Application.Authentication.Commands.Register;

public class RegisterCommandValidator : AbstractValidator<RegisterCommand>
{
    public RegisterCommandValidator()
    {
        RuleFor(x => x.FirstName)
            .NotEmpty().WithMessage("First name is required.")
            .MaximumLength(50).WithMessage("First name must not exceed 50 characters.");

        RuleFor(x => x.LastName)
            .NotEmpty().WithMessage("Last name is required.")
            .MaximumLength(50).WithMessage("Last name must not exceed 50 characters.");

        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required.")
            .EmailAddress().WithMessage("A valid email is required.");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required.")
            .MinimumLength(6).WithMessage("Password must be at least 6 characters long.");
    }
}
```

**Key Points:**
- ✅ Inherits from `AbstractValidator<T>`
- ✅ Declarative validation rules
- ✅ Custom error messages
- ✅ Built-in validators (NotEmpty, EmailAddress, etc.)

#### 6.3 Create Login Query Validator
📁 `BuberDinner.Application/Authentication/Queries/Login/LoginQueryValidator.cs`

```csharp
using FluentValidation;

namespace BuberDinner.Application.Authentication.Queries.Login;

public class LoginQueryValidator : AbstractValidator<LoginQuery>
{
    public LoginQueryValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required.")
            .EmailAddress().WithMessage("A valid email is required.");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required.");
    }
}
```

#### 6.4 Register Validation Services
📁 `BuberDinner.Application/DependencyInjection.cs`

```csharp
using System.Reflection;
using BuberDinner.Application.Common.Behaviors;
using FluentValidation;
using MediatR;
using Microsoft.Extensions.DependencyInjection;

namespace BuberDinner.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddMediatR(typeof(DependencyInjection).Assembly);
        
        services.AddScoped(
            typeof(IPipelineBehavior<,>),
            typeof(ValidateBehavior<,>)
        );
        
        services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
        
        return services;
    }
}
```

**Key Points:**
- ✅ **Pipeline Behavior** - Registers ValidateBehavior to run before handlers
- ✅ **Auto-discovery** - `AddValidatorsFromAssembly` finds all validators
- ✅ **Order matters** - Validation runs before handlers
- ✅ **DI Integration** - Validators are automatically injected

#### 6.5 Validation Flow Diagram
```
HTTP Request
    ↓
Controller → Creates Command/Query
    ↓
MediatR Sends Request
    ↓
ValidateBehavior (Pipeline)
    ├─ No Validator? → Continue
    ├─ Validation Fails? → Return Errors
    └─ Validation Passes → Continue
    ↓
CommandHandler/QueryHandler
    ↓
Business Logic
    ↓
ErrorOr<Result>
    ↓
Controller
```

---

### Step 7: Implement Infrastructure Layer

**Purpose**: Implement external service integrations

#### 7.1 Create JWT Settings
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

#### 7.2 Implement JWT Token Generator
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

#### 7.3 Implement Date Time Provider
📁 `BuberDinner.Infrastructure/Services/DateTimeProvider.cs`

```csharp
using BuberDinner.Application.Common.Interfaces.Services;

namespace BuberDinner.Infrastructure.Services;

public class DateTimeProvider : IDateTimeProvider
{
    public DateTime UtcNow => DateTime.UtcNow;
}
```

#### 7.4 Implement User Repository (In-Memory)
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

#### 7.5 Configure Application Settings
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

#### 7.6 Register Infrastructure Services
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

### Step 8: Configure Mapster for Object Mapping

**Purpose**: Automatically map between DTOs, Commands/Queries, and Responses

#### 8.1 Create Authentication Mapping Configuration
📁 `BuberDinner.Api/Common/Mapping/AuthenticationMappingConfig.cs`

```csharp
using BuberDinner.Application.Authentication.Commands.Register;
using BuberDinner.Application.Authentication.Common;
using BuberDinner.Application.Authentication.Queies.Login;
using BuberDinner.Contracts.Authentication;
using Mapster;

namespace BuberDinner.Api.Common.Mapping;

public class AuthenticationMappingConfig : IRegister
{
    public void Register(TypeAdapterConfig config)
    {
        config.NewConfig<RegisterRequest, RegisterCommand>();
        
        config.NewConfig<LoginRequest, LoginQuery>();
        
        config.NewConfig<AuthenticationResult, AuthenticationResponse>()
            .Map(dest => dest, src => src.User);
    }
}
```

**Key Points:**
- `RegisterRequest` → `RegisterCommand` (automatic property mapping)
- `LoginRequest` → `LoginQuery` (automatic property mapping)
- `AuthenticationResult` → `AuthenticationResponse` (flattens User properties)
- Convention-based mapping with custom configuration where needed

#### 8.2 Create Mapping Dependency Injection
📁 `BuberDinner.Api/Common/Mapping/DependencyInjection.cs`

```csharp
using System.Reflection;
using Mapster;
using MapsterMapper;

namespace BuberDinner.Api.Common.Mapping;

public static class DependencyInjection
{
    public static IServiceCollection AddMapping(this IServiceCollection services)
    {
        var config = TypeAdapterConfig.GlobalSettings;
        config.Scan(Assembly.GetExecutingAssembly());
        
        services.AddSingleton(config);
        services.AddScoped<IMapper, ServiceMapper>();
        
        return services;
    }
}
```

**Key Points:**
- ✅ Scans assembly for `IRegister` implementations
- ✅ Registers global Mapster configuration
- ✅ Makes `IMapper` available via DI
- ✅ High-performance object mapping

#### 8.3 Register Mapping in Presentation Layer
📁 `BuberDinner.Api/DependencyInjection.cs`

```csharp
using BuberDinner.Api.Common.Mapping;
using BuberDinner.API.Common.Errors;
using Microsoft.AspNetCore.Mvc.Infrastructure;

namespace BuberDinner.Api;

public static class DependencyInjection
{
    public static IServiceCollection AddPresentation(this IServiceCollection services)
    {
        services.AddControllers();
        services.AddSingleton<ProblemDetailsFactory, BuberDinnerProblemDetailsFactory>();
        services.AddMapping();
        
        return services;
    }
}
```

---

### Step 9: Create API Controllers with MediatR and Mapster

**Purpose**: Controllers now delegate to MediatR instead of direct service injection

#### 9.1 Create Base API Controller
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

#### 9.2 Create Authentication Controller with MediatR and Mapster
📁 `BuberDinner.Api/Controllers/AuthenticationController.cs`

```csharp
using BuberDinner.Application.Authentication.Commands.Register;
using BuberDinner.Application.Authentication.Common;
using BuberDinner.Application.Authentication.Queies.Login;
using BuberDinner.Application.Common.Errors;
using BuberDinner.Contracts.Authentication;
using ErrorOr;
using MapsterMapper;
using MediatR;
using Microsoft.AspNetCore.Mvc;

namespace BuberDinner.Api.Controllers.Authentication;

[Route("auth")]
public class AuthenticationController : ApiController
{
    private readonly ISender _mediator;
    private readonly IMapper _mapper;

    public AuthenticationController(ISender mediator, IMapper mapper)
    {
        _mediator = mediator;
        _mapper = mapper;
    }

    [HttpPost("register")]
    public async Task<IActionResult> Register(RegisterRequest request)
    {
        var command = _mapper.Map<RegisterCommand>(request);
        
        ErrorOr<AuthenticationResult> authResult = await _mediator.Send(command);

        return authResult.Match(
            authResult => Ok(_mapper.Map<AuthenticationResponse>(authResult)),
            errors => Problem(errors)
        );
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var query = _mapper.Map<LoginQuery>(request);

        var authResult = await _mediator.Send(query);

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
            authResult => Ok(_mapper.Map<AuthenticationResponse>(authResult)),
            errors => Problem(errors)
        );
    }
}
```

**Key Points:**
- ✅ Inject `ISender` (MediatR) and `IMapper` (Mapster)
- ✅ Use `_mapper.Map<T>()` instead of manual mapping
- ✅ No manual object construction needed
- ✅ Controllers are ultra-thin - just orchestration
- ✅ Business logic stays in handlers
- ✅ Railway-oriented programming with `Match`
- ✅ Mapster automatically handles property mapping
#### 9.3 Configure Program.cs
📁 `BuberDinner.Api/Program.cs`

```csharp
using BuberDinner.Api;
using BuberDinner.Application;
using BuberDinner.Infrastructure;

var builder = WebApplication.CreateBuilder(args);
{
    builder.Services
        .AddPresentation()          // Registers Controllers + Mapster + Error Handling
        .AddApplication()           // Registers MediatR + Handlers
        .AddInfrastructure(builder.Configuration);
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
- Thin controllers using MediatR and Mapster
- Automatic handler and mapping discovery
- Clean dependency injection with extension methods
- Centralized error handling
- Layered architecture with clear separation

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

### CQRS with MediatR (NEW!)

**What is CQRS?**
Command Query Responsibility Segregation - separating read and write operations.

#### Traditional Approach ❌
```csharp
public class AuthenticationService : IAuthenticationService
{
    public AuthenticationResult Register(...) { } // Write
    public AuthenticationResult Login(...)    { } // Read
    
    // All logic in one service
    // Hard to scale independently
    // Mixed responsibilities
}
```

#### CQRS Approach ✅
```csharp
// Commands (Write) - separated
public class RegisterCommand : IRequest<ErrorOr<AuthenticationResult>> { }
public class RegisterCommandHandler : IRequestHandler<...> { }

// Queries (Read) - separated
public class LoginQuery : IRequest<ErrorOr<AuthenticationResult>> { }
public class LoginQueryHandler : IRequestHandler<...> { }
```

**Benefits:**
- ✅ **Single Responsibility**: Each handler has one job
- ✅ **Scalability**: Can scale reads and writes independently
- ✅ **Testability**: Test each handler in isolation
- ✅ **Maintainability**: Easy to find and modify specific operations
- ✅ **Performance**: Can optimize reads vs writes differently
- ✅ **Team Collaboration**: Multiple developers can work on different handlers

#### MediatR Request Flow
```
Controller
    ↓ (creates Command/Query)
MediatR (ISender)
    ↓ (dispatches to)
CommandHandler / QueryHandler
    ↓ (calls)
Repository / Services
    ↓ (returns)
ErrorOr<Result>
    ↓ (back to)
Controller (Match success/errors)
```

#### File Organization
```
Authentication/
├── Commands/
│   └── Register/
│       ├── RegisterCommand.cs          # Request DTO
│       ├── RegisterCommandHandler.cs   # Business logic
│       └── RegisterCommandValidator.cs # Validation rules (NEW!)
├── Queries/
│   └── Login/
│       ├── LoginQuery.cs               # Request DTO
│       ├── LoginQueryHandler.cs        # Business logic
│       └── LoginQueryValidator.cs      # Validation rules (NEW!)
└── Common/
    └── AuthenticationResult.cs         # Shared response
```

### Clean Architecture Benefits
1. **Independence**: Business logic doesn't depend on frameworks
2. **Testability**: Easy to test without external dependencies
3. **Maintainability**: Clear separation of concerns
4. **Flexibility**: Easy to swap implementations

### FluentValidation with Pipeline Behaviors (NEW!)

**What is a Pipeline Behavior?**
A Pipeline Behavior in MediatR is middleware that executes before/after handlers, perfect for cross-cutting concerns like validation, logging, and caching.

#### Without Pipeline Behavior ❌
```csharp
public class RegisterCommandHandler : IRequestHandler<RegisterCommand, ...>
{
    public async Task<ErrorOr<AuthenticationResult>> Handle(...)
    {
        // Manual validation in every handler
        if (string.IsNullOrEmpty(command.FirstName))
            return Error.Validation("FirstName", "First name is required");
        
        if (string.IsNullOrEmpty(command.Email))
            return Error.Validation("Email", "Email is required");
            
        // Business logic...
    }
}
```

**Problems:**
- ❌ Validation mixed with business logic
- ❌ Duplicate validation code across handlers
- ❌ Hard to maintain
- ❌ Violates Single Responsibility Principle

#### With Pipeline Behavior ✅
```csharp
// Validator - separate from handler
public class RegisterCommandValidator : AbstractValidator<RegisterCommand>
{
    public RegisterCommandValidator()
    {
        RuleFor(x => x.FirstName).NotEmpty();
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
    }
}

// Handler - only business logic
public class RegisterCommandHandler : IRequestHandler<RegisterCommand, ...>
{
    public async Task<ErrorOr<AuthenticationResult>> Handle(...)
    {
        // No validation code - it's already done!
        // Pure business logic only
    }
}
```

**Benefits:**
- ✅ **Separation of Concerns** - Validation separated from business logic
- ✅ **DRY Principle** - Reusable validation rules
- ✅ **Automatic Execution** - Runs before every handler
- ✅ **Type-Safe** - Compile-time validation checking
- ✅ **Declarative** - Easy to read and understand

#### Pipeline Flow with Validation
```
HTTP Request
    ↓
Controller
    ↓
MediatR.Send(Command)
    ↓
╔═══════════════════════════════╗
║  ValidateBehavior (Pipeline)  ║
║  ├─ Find Validator            ║
║  ├─ Run Validation            ║
║  ├─ If Invalid → Return Errors║
║  └─ If Valid → Continue       ║
╚═══════════════════════════════╝
    ↓
CommandHandler (Business Logic)
    ↓
ErrorOr<Result>
```

#### Validation Error Response Example
**Request** (Invalid):
```json
{
  "firstName": "",
  "lastName": "Doe",
  "email": "invalid-email",
  "password": "123"
}
```

**Response** (400 Bad Request):
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "FirstName": ["First name is required."],
    "Email": ["A valid email is required."],
    "Password": ["Password must be at least 6 characters long."]
  }
}
```

#### Built-in FluentValidation Rules
- `NotEmpty()` - Ensures value is not null or empty
- `EmailAddress()` - Validates email format
- `MinimumLength(n)` / `MaximumLength(n)` - String length constraints
- `GreaterThan(n)` / `LessThan(n)` - Numeric comparisons
- `Must(predicate)` - Custom validation logic
- `Matches(regex)` - Regex pattern matching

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

### Mapster for Object Mapping (NEW!)

**Why use Mapster?**

#### Manual Mapping ❌
```csharp
var command = new RegisterCommand(
    request.FirstName,
    request.LastName,
    request.Email,
    request.Password
);

var response = new AuthenticationResponse(
    authResult.User.Id,
    authResult.User.FirstName,
    authResult.User.LastName,
    authResult.User.Email,
    authResult.Token
);
```

**Problems:**
- ❌ Verbose and repetitive
- ❌ Error-prone (easy to miss properties)
- ❌ Difficult to maintain
- ❌ Manual updates when properties change

#### Mapster Approach ✅
```csharp
var command = _mapper.Map<RegisterCommand>(request);
var response = _mapper.Map<AuthenticationResponse>(authResult);
```

**Benefits:**
- ✅ **Concise**: One-line mappings
- ✅ **Convention-based**: Automatically maps matching properties
- ✅ **High-performance**: Compiled expression trees (faster than reflection)
- ✅ **Configurable**: Custom mappings when needed
- ✅ **Maintainable**: Less code to maintain

#### Mapster Configuration
```csharp
// Automatic mapping (convention-based)
config.NewConfig<RegisterRequest, RegisterCommand>();

// Custom mapping (flatten User properties)
config.NewConfig<AuthenticationResult, AuthenticationResponse>()
    .Map(dest => dest, src => src.User);  // Spreads User properties
```

#### How Mapster Works
1. **Scan Assembly**: Finds all `IRegister` implementations
2. **Build Configurations**: Creates mapping rules
3. **Compile**: Generates fast compiled code
4. **Inject**: Makes `IMapper` available via DI
5. **Map**: Runtime mapping using compiled expressions

**Performance Comparison:**
- Manual mapping: Fastest (but most code)
- Mapster: ~95% of manual speed (compiled expressions)
- AutoMapper: ~60% of manual speed (reflection-based)

### Dependency Injection
- **Loose Coupling**: Components depend on abstractions, not implementations
- **Testability**: Easy to mock dependencies
- **Flexibility**: Easy to change implementations

### Layer Dependencies (Clean Architecture)
```
Domain (Pure C#, NO dependencies)
   ↑
Application (ErrorOr, MediatR, CQRS)
   ↑
Infrastructure (External libraries, DB, JWT)
   ↑
API (Controllers, DTOs, Mapster)
```

**Data Flow:**
```
HTTP Request
    ↓
Controller (receives DTO)
    ↓
Mapster (maps to Command/Query)
    ↓
MediatR (routes to pipeline)
    ↓
ValidateBehavior (validates request)
    ├─ Invalid? → Return validation errors
    └─ Valid? → Continue
    ↓
Command/Query Handler (business logic)
    ↓
Repository/Services (data access)
    ↓
ErrorOr<Result>
    ↓
Mapster (maps to Response DTO)
    ↓
Controller (returns HTTP response)
```

**Rules:**
- ✅ Domain has **zero** external dependencies
- ✅ Application can use libraries like ErrorOr and MediatR
- ✅ API layer uses Mapster for object mapping
- ✅ Each layer only depends on layers below it
- ✅ Outer layers depend on inner layers, never vice versa
- ✅ Commands modify state, Queries read state
- ✅ Handlers have single responsibility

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
6. ~~**FluentValidation**: Add request validation using MediatR pipeline behaviors~~ ✅ **IMPLEMENTED!**
7. **Logging**: Add logging pipeline behavior
8. **Caching**: Add caching for read queries
9. **Unit of Work**: Implement transaction management
10. **Performance Monitoring**: Add Application Insights or similar

### Security Improvements
- Store JWT secret in Azure Key Vault or environment variables
- Implement rate limiting
- Add CORS configuration
- Use HTTPS in production
- Implement password strength requirements
- Add account lockout after failed attempts
- Consider two-factor authentication (2FA)

### CQRS & MediatR Best Practices
1. **Keep Commands and Queries separated** - don't mix responsibilities
2. **One handler per request** - single responsibility principle
3. **Use pipeline behaviors** for cross-cutting concerns (validation, logging)
4. **Commands should return Unit** or results, not data
5. **Queries should only read** - never modify state
6. **Name commands with verbs** (Register, Update, Delete)
7. **Name queries with nouns** (GetUser, ListOrders)

### ErrorOr Best Practices
1. **Define errors centrally** in `Application/Common/Errors`
2. **Use appropriate error types** (Validation, Conflict, NotFound, etc.)
3. **Return errors, don't throw** exceptions for business logic failures
4. **Use Match method** for clean error handling
5. **Keep Domain pure** - only use ErrorOr in Application layer and above

### FluentValidation Best Practices (NEW!)
1. **One validator per request** - Each Command/Query should have its own validator
2. **Validators in same folder** - Place validator next to its Command/Query
3. **Descriptive error messages** - Use `.WithMessage()` for clarity
4. **Reusable rules** - Extract common validation rules into extension methods
5. **Async validation** - Use `.MustAsync()` for database checks
6. **Fail fast** - Use `.CascadeMode(CascadeMode.Stop)` to stop on first failure
7. **Test validators** - Write unit tests for complex validation logic
8. **Use built-in validators** - Leverage NotEmpty, EmailAddress, etc. before custom rules

---

## Conclusion

This authentication system demonstrates:
- ✅ Clean Architecture principles
- ✅ SOLID principles
- ✅ **CQRS with MediatR** (Commands & Queries separated)
- ✅ **FluentValidation with Pipeline Behaviors** (NEW! - Automatic validation)
- ✅ **Mapster for high-performance object mapping**
- ✅ Dependency Injection
- ✅ JWT-based authentication
- ✅ **ErrorOr pattern for robust error handling**
- ✅ RESTful API design
- ✅ Separation of concerns
- ✅ **Domain purity** (no external dependencies)
- ✅ Railway-oriented programming with Match pattern
- ✅ **Single Responsibility per handler**
- ✅ **Async/await best practices**
- ✅ **Convention-based mapping with custom configuration**
- ✅ **Cross-cutting concerns handled via pipeline behaviors**

### Key Improvements Over Traditional Approach
1. **CQRS**: Read and write operations are separated
2. **MediatR**: Decouples controllers from business logic
3. **Single Responsibility**: Each handler does one thing
4. **Testability**: Easy to test handlers in isolation
5. **Scalability**: Can optimize reads and writes independently
6. **Predictable**: Errors are explicit in method signatures
7. **Type-Safe**: Compiler ensures error handling
8. **Maintainable**: Easy to find and modify specific operations

The implementation is production-ready with proper error handling, CQRS pattern, configuration management, and extensibility for future enhancements.

---

## Quick Reference

### Project Dependencies

```xml
<!-- BuberDinner.Application.csproj -->
<ItemGroup>
  <PackageReference Include="ErrorOr" Version="2.0.1" />
  <PackageReference Include="FluentValidation" Version="12.0.0" />
  <PackageReference Include="FluentValidation.AspNetCore" Version="11.3.1" />
  <PackageReference Include="MediatR" Version="11.1.0" />
  <PackageReference Include="MediatR.Extensions.Microsoft.DependencyInjection" Version="11.1.0" />
</ItemGroup>

<!-- BuberDinner.Api.csproj -->
<ItemGroup>
  <PackageReference Include="Mapster" Version="7.4.0" />
  <PackageReference Include="Mapster.DependencyInjection" Version="1.0.1" />
</ItemGroup>
```

### MediatR Request Types
```csharp
// Command (modifies state)
public record MyCommand(...) : IRequest<ErrorOr<Result>>;

// Query (reads data)
public record MyQuery(...) : IRequest<ErrorOr<Result>>;

// Handler
public class MyCommandHandler : IRequestHandler<MyCommand, ErrorOr<Result>>
{
    public async Task<ErrorOr<Result>> Handle(MyCommand command, CancellationToken token)
    {
        // Business logic here
    }
}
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

### FluentValidation Example
```csharp
// Create validator
public class RegisterCommandValidator : AbstractValidator<RegisterCommand>
{
    public RegisterCommandValidator()
    {
        RuleFor(x => x.FirstName)
            .NotEmpty().WithMessage("First name is required.")
            .MaximumLength(50);

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress().WithMessage("A valid email is required.");

        RuleFor(x => x.Password)
            .NotEmpty()
            .MinimumLength(6).WithMessage("Password must be at least 6 characters.");
    }
}

// Register in DI
services.AddScoped(
    typeof(IPipelineBehavior<,>),
    typeof(ValidateBehavior<,>)
);
services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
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

**Remember**: Keep your Domain layer pure, use ErrorOr and MediatR in Application layer and above, implement CQRS for clear separation of concerns, and always return errors explicitly instead of throwing exceptions for business logic failures! 🚀

---

## Visual Architecture Diagram

### Overall System Flow
```
┌─────────────────────────────────────────────────────────────┐
│                        HTTP Request                          │
│                    (RegisterRequest DTO)                     │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              API Layer (Presentation)                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AuthenticationController                            │   │
│  │  • Maps DTO → Command/Query                          │   │
│  │  • Sends to MediatR                                  │   │
│  │  • Maps Result → HTTP Response                       │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │ ISender.Send(command)
                           ▼
┌─────────────────────────────────────────────────────────────┐
│           Application Layer (Business Logic)                 │
│  ┌────────────────────────┐  ┌──────────────────────────┐   │
│  │  RegisterCommand       │  │  LoginQuery              │   │
│  │  (Write Operation)     │  │  (Read Operation)        │   │
│  └──────────┬─────────────┘  └────────┬─────────────────┘   │
│             │                          │                     │
│             ▼                          ▼                     │
│  ┌────────────────────────┐  ┌──────────────────────────┐   │
│  │ RegisterCommandHandler │  │  LoginQueryHandler       │   │
│  │ • Validate business    │  │  • Validate credentials  │   │
│  │ • Create user          │  │  • Retrieve user         │   │
│  │ • Generate token       │  │  • Generate token        │   │
│  │ • Return ErrorOr<>     │  │  • Return ErrorOr<>      │   │
│  └──────────┬─────────────┘  └────────┬─────────────────┘   │
└─────────────┼────────────────────────────┼───────────────────┘
              │                            │
              │ Uses interfaces ↓          │
              ▼                            ▼
┌─────────────────────────────────────────────────────────────┐
│         Infrastructure Layer (External Concerns)             │
│  ┌──────────────────────┐    ┌────────────────────────┐     │
│  │  UserRepository      │    │  JwtTokenGenerator     │     │
│  │  (Data Access)       │    │  (Token Generation)    │     │
│  └──────────────────────┘    └────────────────────────┘     │
└──────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│              Domain Layer (Core Business)                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  User Entity (Pure C#, NO dependencies)              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### CQRS Pattern in Action
```
┌─────────────────────────────────────────────────────────────┐
│                      WRITE PATH (Command)                    │
├─────────────────────────────────────────────────────────────┤
│  POST /auth/register                                         │
│       ↓                                                      │
│  RegisterRequest (DTO)                                       │
│       ↓                                                      │
│  RegisterCommand (MediatR Request)                           │
│       ↓                                                      │
│  RegisterCommandHandler                                      │
│       ↓                                                      │
│  • Check if user exists                                      │
│  • Create new user                                           │
│  • Generate JWT token                                        │
│       ↓                                                      │
│  ErrorOr<AuthenticationResult>                               │
│       ↓                                                      │
│  200 OK + AuthenticationResponse                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                      READ PATH (Query)                       │
├─────────────────────────────────────────────────────────────┤
│  POST /auth/login                                            │
│       ↓                                                      │
│  LoginRequest (DTO)                                          │
│       ↓                                                      │
│  LoginQuery (MediatR Request)                                │
│       ↓                                                      │
│  LoginQueryHandler                                           │
│       ↓                                                      │
│  • Validate user exists                                      │
│  • Validate password                                         │
│  • Generate JWT token                                        │
│       ↓                                                      │
│  ErrorOr<AuthenticationResult>                               │
│       ↓                                                      │
│  200 OK + AuthenticationResponse                             │
└─────────────────────────────────────────────────────────────┘
```

---

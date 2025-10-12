
## Guía técnica para el equipo Backend (ASP.NET Core + PostgreSQL)

> **Objetivo**: Este documento detalla los requisitos técnicos, contratos de API y estructura de datos que el backend debe implementar para garantizar la correcta integración con el frontend de DoctorWare.

---

## 📌 Índice

1. [Stack tecnológico](#-stack-tecnológico)
2. [Arquitectura y estructura del proyecto](#-arquitectura-y-estructura-del-proyecto)
3. [Configuración inicial](#-configuración-inicial)
4. [Autenticación JWT](#-autenticación-jwt)
5. [Sistema de roles (RBAC)](#-sistema-de-roles-rbac)
6. [Modelos de datos (Entities)](#-modelos-de-datos-entities)
7. [DTOs requeridos](#-dtos-requeridos)
8. [Endpoints de la API](#-endpoints-de-la-api)
9. [Validaciones con FluentValidation](#-validaciones-con-fluentvalidation)
10. [Respuestas estándar y manejo de errores](#-respuestas-estándar-y-manejo-de-errores)
11. [CORS y seguridad](#-cors-y-seguridad)
12. [Paginación y filtros](#-paginación-y-filtros)
13. [Testing con xUnit](#-testing-con-xunit)
14. [Checklist de integración](#-checklist-de-integración)

---

## 🎯 Stack tecnológico

### Tecnologías principales

- **Framework**: ASP.NET Core 8.0+
- **Lenguaje**: C# 12
- **Base de datos**: PostgreSQL 17
- **ORM**: Entity Framework Core 8.0+
- **Autenticación**: JWT Bearer (Microsoft.AspNetCore.Authentication.JwtBearer)
- **Testing**: xUnit + Moq + FluentAssertions
- **Validación**: FluentValidation
- **Documentación**: Swagger/Swashbuckle

### Paquetes NuGet requeridos

```xml
 <PackageReference Include="Dapper" Version="2.1.66" />
 <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="9.0.9" />
 <PackageReference Include="Npgsql" Version="9.0.4" />
 <PackageReference Include="Serilog.AspNetCore" Version="9.0.0" />
 <PackageReference Include="Serilog.Sinks.Console" Version="6.0.0" />
 <PackageReference Include="Serilog.Sinks.File" Version="7.0.0" />

<!-- Testing -->
<PackageReference Include="xUnit" Version="2.6.0" />
<PackageReference Include="xUnit.runner.visualstudio" Version="2.5.0" />
<PackageReference Include="Moq" Version="4.20.0" />
<PackageReference Include="FluentAssertions" Version="6.12.0" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
```

### URL base esperada

```
Desarrollo:  https://localhost:5001/api
Producción:  https://api.doctorware.com/api
```

**IMPORTANTE**: Todas las rutas deben tener el prefijo `/api`

---

## 🏗️ Arquitectura y estructura del proyecto

### Arquitectura recomendada: Clean Architecture

```
DoctorWare/
├── DoctorWare.API/                      # Capa de presentación (Controllers)
│   ├── Controllers/
│   │   ├── AuthController.cs
│   │   ├── UsersController.cs
│   │   ├── PatientsController.cs
│   │   ├── AppointmentsController.cs
│   │   └── ScheduleController.cs
│   ├── Middleware/
│   │   ├── ErrorHandlingMiddleware.cs
│   │   └── JwtMiddleware.cs
│   ├── Filters/
│   │   └── RoleAuthorizationFilter.cs
│   ├── Extensions/
│   │   └── ServiceCollectionExtensions.cs
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   └── Program.cs
│
├── DoctorWare.Application/              # Lógica de aplicación
│   ├── DTOs/
│   │   ├── Auth/
│   │   ├── Users/
│   │   ├── Patients/
│   │   └── Appointments/
│   ├── Interfaces/
│   │   ├── IAuthService.cs
│   │   ├── IUserService.cs
│   │   ├── IPatientService.cs
│   │   └── IAppointmentService.cs
│   ├── Services/
│   │   ├── AuthService.cs
│   │   ├── UserService.cs
│   │   ├── PatientService.cs
│   │   └── AppointmentService.cs
│   ├── Validators/
│   │   ├── LoginRequestValidator.cs
│   │   ├── RegisterRequestValidator.cs
│   │   └── CreatePatientValidator.cs
│   ├── Mappings/
│   │   └── AutoMapperProfile.cs
│   └── Common/
│       ├── ApiResponse.cs
│       ├── PagedResult.cs
│       └── Exceptions/
│
├── DoctorWare.Domain/                   # Capa de dominio
│   ├── Entities/
│   │   ├── User.cs
│   │   ├── Patient.cs
│   │   ├── Appointment.cs
│   │   └── Schedule.cs
│   ├── Enums/
│   │   ├── UserRole.cs
│   │   ├── AppointmentStatus.cs
│   │   └── AppointmentType.cs
│   └── Interfaces/
│       ├── IRepository.cs
│       └── IUnitOfWork.cs
│
├── DoctorWare.Infrastructure/           # Infraestructura (DB, Repositorios)
│   ├── Data/
│   │   ├── ApplicationDbContext.cs
│   │   ├── DbInitializer.cs
│   │   └── Configurations/
│   │       ├── UserConfiguration.cs
│   │       ├── PatientConfiguration.cs
│   │       └── AppointmentConfiguration.cs
│   ├── Repositories/
│   │   ├── Repository.cs
│   │   ├── UserRepository.cs
│   │   ├── PatientRepository.cs
│   │   └── AppointmentRepository.cs
│   ├── UnitOfWork.cs
│   └── Migrations/
│
└── DoctorWare.Tests/                    # Pruebas unitarias
    ├── Unit/
    │   ├── Services/
    │   └── Validators/
    ├── Integration/
    │   └── Controllers/
    └── Helpers/
        └── TestDataBuilder.cs
```

---

## ⚙️ Configuración inicial

### Program.cs

```csharp
using DoctorWare.Infrastructure.Data;
using DoctorWare.Application.Interfaces;
using DoctorWare.Application.Services;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;
using FluentValidation;
using FluentValidation.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

// Configurar DbContext con PostgreSQL
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        b => b.MigrationsAssembly("DoctorWare.Infrastructure")
    ));

// Configurar JWT Authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"])
            ),
            ClockSkew = TimeSpan.Zero
        };
    });

// Configurar CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins(
            "http://localhost:4200",
            "https://app.doctorware.com"
        )
        .AllowAnyHeader()
        .AllowAnyMethod()
        .AllowCredentials();
    });
});

// Registrar servicios
builder.Services.AddScoped<IAuthService, AuthService>();
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<IPatientService, PatientService>();
builder.Services.AddScoped<IAppointmentService, AppointmentService>();

// FluentValidation
builder.Services.AddFluentValidationAutoValidation();
builder.Services.AddValidatorsFromAssemblyContaining<LoginRequestValidator>();

// AutoMapper
builder.Services.AddAutoMapper(typeof(AutoMapperProfile));

// Controllers
builder.Services.AddControllers();

// Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new() { Title = "DoctorWare API", Version = "v1" });
    
    // JWT en Swagger
    c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using Bearer scheme. Example: \"Bearer {token}\"",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });
    
    c.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});

var app = builder.Build();

// Middleware pipeline
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseCors("AllowFrontend");
app.UseAuthentication();
app.UseAuthorization();

// Middleware personalizado de manejo de errores
app.UseMiddleware<ErrorHandlingMiddleware>();

app.MapControllers();

app.Run();
```

### appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=doctorware;Username=postgres;Password=your_password"
  },
  "Jwt": {
    "Secret": "your-super-secret-key-min-32-characters-long",
    "Issuer": "DoctorWare",
    "Audience": "DoctorWareClients",
    "ExpirationHours": 24,
    "RefreshExpirationDays": 7
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

### ApplicationDbContext.cs

```csharp
using DoctorWare.Domain.Entities;
using Microsoft.EntityFrameworkCore;

namespace DoctorWare.Infrastructure.Data;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<User> Users { get; set; }
    public DbSet<Patient> Patients { get; set; }
    public DbSet<Appointment> Appointments { get; set; }
    public DbSet<Schedule> Schedules { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        
        // Aplicar configuraciones
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        
        // Configurar nombres de tablas en snake_case para PostgreSQL
        foreach (var entity in modelBuilder.Model.GetEntityTypes())
        {
            entity.SetTableName(entity.GetTableName().ToSnakeCase());
            
            foreach (var property in entity.GetProperties())
            {
                property.SetColumnName(property.GetColumnName().ToSnakeCase());
            }
        }
    }
}
```

---

## 🔐 Autenticación JWT

### Estructura del Token JWT (CRÍTICO)

El JWT **DEBE** contener estos claims exactamente:

```csharp
public class JwtTokenGenerator
{
    private readonly IConfiguration _configuration;

    public string GenerateToken(User user)
    {
        var securityKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_configuration["Jwt:Secret"])
        );
        var credentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256);

        var claims = new[]
        {
            new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new Claim(JwtRegisteredClaimNames.Email, user.Email),
            new Claim("role", user.Role.ToString().ToLower()), // CRÍTICO: debe ser lowercase
            new Claim("name", user.Name),
            new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };

        var token = new JwtSecurityToken(
            issuer: _configuration["Jwt:Issuer"],
            audience: _configuration["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddHours(
                Convert.ToInt32(_configuration["Jwt:ExpirationHours"])
            ),
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

# 🧩 Diagrama de Relaciones — Sistema de Personas

```text
┌─────────────┐
│  PERSONAS   │ ← Datos demográficos generales
└──────┬──────┘
       │
       ├──────────────────────┬──────────────────────┬─────────────────┐
       │                      │                      │                 │
┌──────▼──────┐      ┌───────▼────────┐    ┌───────▼────────┐  ┌─────▼──────┐
│  USUARIOS   │      │ PROFESIONALES  │    │  SECRETARIOS   │  │  PACIENTES │
│ (Credencial)│      │ (Especialidad) │    │   (Legajo)     │  │ (Obra Soc.)│
└──────┬──────┘      └────────────────┘    └────────┬───────┘  └────────────┘
       │                                             │
┌──────▼──────────┐                          ┌──────▼─────────────┐
│ USUARIOS_ROLES  │                          │ SECRETARIOS        │
│  (N:N Relación) │                          │  _PROFESIONALES    │
└─────────────────┘                          └────────────────────┘
       │
┌──────▼──────┐
│   ROLES     │
│ - Admin     │
│ - Profesion │
│ - Secretar  │
│ - Paciente  │
└─────────────┘

### 🧠 Descripción General

- **PERSONAS**: Contiene la información demográfica básica de todos los individuos.  
- **USUARIOS**: Se asocian a credenciales del sistema (login).  
- **PROFESIONALES**: Representan médicos o especialistas (con su especialidad).  
- **SECRETARIOS**: Personal administrativo con legajo.  
- **PACIENTES**: Personas atendidas, vinculadas a una obra social.  
- **USUARIOS_ROLES**: Relación **N:N** entre usuarios y roles del sistema.  
- **ROLES**: Define los tipos de permisos y niveles de acceso (Admin, Profesional, Secretario, Paciente).  
- **SECRETARIOS_PROFESIONALES**: Relación que vincula qué secretarios asisten a qué profesionales.  

---

### ⚠️ IMPORTANTE: Valores del claim "role"

El claim `role` **DEBE** ser exactamente uno de estos valores (lowercase):
- `"professional"` (médico)
- `"secretary"` (secretario/a)
- `"patient"` (paciente)
- `"admin"` (administrador Clinitech)

### AuthService

```csharp
using DoctorWare.Application.DTOs.Auth;
using DoctorWare.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using BCrypt.Net;

namespace DoctorWare.Application.Services;

public class AuthService : IAuthService
{
    private readonly ApplicationDbContext _context;
    private readonly JwtTokenGenerator _tokenGenerator;

    public AuthService(ApplicationDbContext context, JwtTokenGenerator tokenGenerator)
    {
        _context = context;
        _tokenGenerator = tokenGenerator;
    }

    public async Task<LoginResponse> LoginAsync(LoginRequest request)
    {
        var user = await _context.Users
            .FirstOrDefaultAsync(u => u.Email == request.Email);

        if (user == null || !BCrypt.Net.BCrypt.Verify(request.Password, user.Password))
        {
            throw new UnauthorizedException("Email o contraseña incorrectos");
        }

        if (!user.IsActive)
        {
            throw new ForbiddenException("Usuario inactivo");
        }

        var token = _tokenGenerator.GenerateToken(user);
        var refreshToken = _tokenGenerator.GenerateRefreshToken();

        // Actualizar último login
        user.LastLogin = DateTime.UtcNow;
        await _context.SaveChangesAsync();

        return new LoginResponse
        {
            Token = token,
            RefreshToken = refreshToken,
            User = new UserDto
            {
                Id = user.Id,
                Email = user.Email,
                Name = user.Name,
                Role = user.Role.ToString().ToLower()
            }
        };
    }

    public async Task<UserDto> RegisterAsync(RegisterRequest request)
    {
        // Validar email único
        if (await _context.Users.AnyAsync(u => u.Email == request.Email))
        {
            throw new ConflictException("El email ya está registrado");
        }

        // Validar DNI único
        if (await _context.Users.AnyAsync(u => u.Dni == request.Dni))
        {
            throw new ConflictException("El DNI ya está registrado");
        }

        var user = new User
        {
            Id = Guid.NewGuid(),
            Email = request.Email,
            Password = BCrypt.Net.BCrypt.HashPassword(request.Password),
            Name = request.Name,
            Role = Enum.Parse<UserRole>(request.Role, true),
            Phone = request.Phone,
            Dni = request.Dni,
            IsActive = true,
            CreatedAt = DateTime.UtcNow
        };

        _context.Users.Add(user);
        await _context.SaveChangesAsync();

        return new UserDto
        {
            Id = user.Id,
            Email = user.Email,
            Name = user.Name,
            Role = user.Role.ToString().ToLower()
        };
    }
}
```

### AuthController

```csharp
using DoctorWare.Application.DTOs.Auth;
using DoctorWare.Application.Interfaces;
using Microsoft.AspNetCore.Mvc;

namespace DoctorWare.API.Controllers;

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;

    public AuthController(IAuthService authService)
    {
        _authService = authService;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginRequest request)
    {
        var response = await _authService.LoginAsync(request);
        
        return Ok(new ApiResponse<LoginResponse>
        {
            Success = true,
            Data = response
        });
    }

    [HttpPost("register")]
    public async Task<IActionResult> Register([FromBody] RegisterRequest request)
    {
        var user = await _authService.RegisterAsync(request);
        
        return CreatedAtAction(
            nameof(Register),
            new ApiResponse<UserDto>
            {
                Success = true,
                Data = user,
                Message = "Usuario registrado exitosamente"
            }
        );
    }

    [HttpGet("me")]
    [Authorize]
    public async Task<IActionResult> GetMe()
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var user = await _authService.GetUserByIdAsync(Guid.Parse(userId));
        
        return Ok(new ApiResponse<UserDto>
        {
            Success = true,
            Data = user
        });
    }
}
```

---

## 👥 Sistema de roles (RBAC)

### Enum de roles

```csharp
namespace DoctorWare.Domain.Enums;

public enum UserRole
{
    Professional,  // Médico
    Secretary,     // Secretario/a
    Patient,       // Paciente
    Admin         // Administrador Clinitech
}
```

### Attribute personalizado para autorización por roles

```csharp
using Microsoft.AspNetCore.Authorization;

namespace DoctorWare.API.Attributes;

public class AuthorizeRolesAttribute : AuthorizeAttribute
{
    public AuthorizeRolesAttribute(params UserRole[] roles)
    {
        Roles = string.Join(",", roles.Select(r => r.ToString()));
    }
}
```

### Uso en Controllers

```csharp
[ApiController]
[Route("api/patients")]
[Authorize] // Requiere autenticación
public class PatientsController : ControllerBase
{
    [HttpGet]
    [AuthorizeRoles(UserRole.Professional, UserRole.Secretary, UserRole.Admin)]
    public async Task<IActionResult> GetPatients([FromQuery] PatientQueryParams queryParams)
    {
        // Solo professional, secretary y admin pueden acceder
    }

    [HttpPost]
    [AuthorizeRoles(UserRole.Professional, UserRole.Admin)]
    public async Task<IActionResult> CreatePatient([FromBody] CreatePatientRequest request)
    {
        // Solo professional y admin pueden crear pacientes
    }
}
```

### Middleware para validación de roles adicional

```csharp
public class RoleValidationMiddleware
{
    private readonly RequestDelegate _next;

    public RoleValidationMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        if (context.User.Identity?.IsAuthenticated == true)
        {
            var roleClaim = context.User.FindFirst("role")?.Value;
            
            if (string.IsNullOrEmpty(roleClaim))
            {
                context.Response.StatusCode = 403;
                await context.Response.WriteAsJsonAsync(new
                {
                    success = false,
                    error = new
                    {
                        code = "MISSING_ROLE",
                        message = "Token no contiene información de rol"
                    }
                });
                return;
            }
        }

        await _next(context);
    }
}
```

### Tabla de permisos por rol

| Rol | UserRole Enum | Endpoints permitidos | Restricciones |
|-----|--------------|---------------------|---------------|
| 🩺 **Profesional** | `Professional` | `/patients/*`, `/appointments/*`, `/schedule/*` | Solo sus propios recursos |
| 📋 **Secretario/a** | `Secretary` | `/appointments/*`, `/patients/*` (lectura) | Asignado a un profesional |
| 👤 **Paciente** | `Patient` | `/appointments/*` (propios), `/patient/*` | Solo sus propios datos |
| ⚙️ **Admin** | `Admin` | `/*` (todos) | Acceso completo |

---

## 📊 Modelos de datos (Entities)

### User.cs

```csharp
using DoctorWare.Domain.Enums;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace DoctorWare.Domain.Entities;

[Table("users")]
public class User
{
    [Key]
    public Guid Id { get; set; }

    [Required]
    [MaxLength(255)]
    public string Email { get; set; } = null!;

    [Required]
    public string Password { get; set; } = null!; // Hashed

    [Required]
    [MaxLength(255)]
    public string Name { get; set; } = null!;

    [Required]
    public UserRole Role { get; set; }

    [Required]
    [MaxLength(50)]
    public string Phone { get; set; } = null!;

    [Required]
    [MaxLength(20)]
    public string Dni { get; set; } = null!;

    [MaxLength(500)]
    public string? ProfileImage { get; set; }

    public bool IsActive { get; set; } = true;

    // Campos específicos para Professional
    [MaxLength(255)]
    public string? Specialization { get; set; }

    [MaxLength(100)]
    public string? LicenseNumber { get; set; }

    public string? Bio { get; set; }

    // Campos específicos para Secretary
    public Guid? AssignedProfessionalId { get; set; }

    [ForeignKey(nameof(AssignedProfessionalId))]
    public User? AssignedProfessional { get; set; }

    // Campos específicos para Patient
    public DateTime? BirthDate { get; set; }

    [MaxLength(20)]
    public string? Gender { get; set; }

    [MaxLength(10)]
    public string? BloodType { get; set; }

    // Timestamps
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? LastLogin { get; set; }
    public DateTime? EmailVerifiedAt { get; set; }

    // Navegación
    public ICollection<Patient> CreatedPatients { get; set; } = new List<Patient>();
    public ICollection<Appointment> ProfessionalAppointments { get; set; } = new List<Appointment>();
}
```

### Patient.cs

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace DoctorWare.Domain.Entities;

[Table("patients")]
public class Patient
{
    [Key]
    public Guid Id { get; set; }

    public Guid? UserId { get; set; }

    [ForeignKey(nameof(UserId))]
    public User? User { get; set; }

    [Required]
    [MaxLength(255)]
    public string Name { get; set; } = null!;

    [MaxLength(255)]
    public string? Email { get; set; }

    [Required]
    [MaxLength(50)]
    public string Phone { get; set; } = null!;

    [Required]
    [MaxLength(20)]
    public string Dni { get; set; } = null!;

    [Required]
    public DateTime BirthDate { get; set; }

    [NotMapped]
    public int Age => DateTime.UtcNow.Year - BirthDate.Year;

    [MaxLength(20)]
    public string? Gender { get; set; }

    [MaxLength(10)]
    public string? BloodType { get; set; }

    // Address (JSON)
    [Column(TypeName = "jsonb")]
    public Address? Address { get; set; }

    // Emergency Contact (JSON)
    [Column(TypeName = "jsonb")]
    public EmergencyContact? EmergencyContact { get; set; }

    // Medical History (JSON)
    [Column(TypeName = "jsonb")]
    public MedicalHistory? MedicalHistory { get; set; }

    // Relación con profesional que lo creó
    [Required]
    public Guid ProfessionalId { get; set; }

    [ForeignKey(nameof(ProfessionalId))]
    public User Professional { get; set; } = null!;

    // Timestamps
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? DeletedAt { get; set; } // Soft delete

    // Navegación
    public ICollection<Appointment> Appointments { get; set; } = new List<Appointment>();
}

// Clases auxiliares para JSON
public class Address
{
    public string Street { get; set; } = null!;
    public string City { get; set; } = null!;
    public string State { get; set; } = null!;
    public string ZipCode { get; set; } = null!;
    public string Country { get; set; } = "Argentina";
}

public class EmergencyContact
{
    public string Name { get; set; } = null!;
    public string Phone { get; set; } = null!;
    public string Relationship { get; set; } = null!;
}

public class MedicalHistory
{
    public List<string> Allergies { get; set; } = new();
    public List<string> ChronicDiseases { get; set; } = new();
    public List<string> CurrentMedications { get; set; } = new();
    public List<Surgery> Surgeries { get; set; } = new();
    public string? FamilyHistory { get; set; }
    public string? Notes { get; set; }
}

public class Surgery
{
    public string Type { get; set; } = null!;
    public DateTime Date { get; set; }
    public string? Notes { get; set; }
}
```

### Appointment.cs

```csharp
using DoctorWare.Domain.Enums;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace DoctorWare.Domain.Entities;

[Table("appointments")]
public class Appointment
{
    [Key]
    public Guid Id { get; set; }

    [Required]
    public Guid PatientId { get; set; }

    [ForeignKey(nameof(PatientId))]
    public Patient Patient { get; set; } = null!;

    [Required]
    public Guid ProfessionalId { get; set; }

    [ForeignKey(nameof(ProfessionalId))]
    public User Professional { get; set; } = null!;

    [Required]
    public DateOnly Date { get; set; }

    [Required]
    public TimeOnly Time { get; set; }

    [NotMapped]
    public DateTime DateTime => Date.ToDateTime(Time);

    public int Duration { get; set; } = 30; // minutos

    [Required]
    public AppointmentStatus Status { get; set; } = AppointmentStatus.Pending;

    [Required]
    public AppointmentType Type { get; set; } = AppointmentType.Consultation;

    [Required]
    public string Reason { get; set; } = null!;

    public string? Notes { get; set; }

    public string? Diagnosis { get; set; }

    public string? Treatment { get; set; }

    // Prescriptions (JSON)
    [Column(TypeName = "jsonb")]
    public List<Prescription>? Prescriptions { get; set; }

    // Attachments (JSON)
    [Column(TypeName = "jsonb")]
    public List<Attachment>? Attachments { get; set; }

    // Cancelación
    public Guid? CancelledBy { get; set; }
    public DateTime? CancelledAt { get; set; }
    public string? CancellationReason { get; set; }

    // Código de confirmación
    [MaxLength(50)]
    public string ConfirmationCode { get; set; } = null!;

    // Recordatorios
    public bool ReminderSent { get; set; } = false;
    public DateTime? ReminderSentAt { get; set; }

    // Timestamps
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? DeletedAt { get; set; }
}

public class Prescription
{
    public string Medication { get; set; } = null!;
    public string Dosage { get; set; } = null!;
    public string Frequency { get; set; } = null!;
    public string Duration { get; set; } = null!;
    public string? Notes { get; set; }
}

public class Attachment
{
    public string Id { get; set; } = null!;
    public string Filename { get; set; } = null!;
    public string Url { get; set; } = null!;
    public string Type { get; set; } = null!;
    public long Size { get; set; }
    public DateTime UploadedAt { get; set; }
}
```

### Schedule.cs

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace DoctorWare.Domain.Entities;

[Table("schedules")]
public class Schedule
{
    [Key]
    public Guid Id { get; set; }

    [Required]
    public Guid ProfessionalId { get; set; }

    [ForeignKey(nameof(ProfessionalId))]
    public User Professional { get; set; } = null!;

    // Configuración semanal (JSON)
    [Column(TypeName = "jsonb")]
    public List<WorkingDay> WorkingDays { get; set; } = new();

    // Excepciones (JSON)
    [Column(TypeName = "jsonb")]
    public List<ScheduleException> Exceptions { get; set; } = new();

    public int DefaultSlotDuration { get; set; } = 30;

    public int BufferBetweenAppointments { get; set; } = 0;

    // Timestamps
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}

public class WorkingDay
{
    public string Day { get; set; } = null!; // monday, tuesday, etc.
    public int DayNumber { get; set; } // 1-7
    public bool Enabled { get; set; }
    public List<Shift> Shifts { get; set; } = new();
}

public class Shift
{
    public string StartTime { get; set; } = null!; // HH:mm
    public string EndTime { get; set; } = null!;   // HH:mm
    public int SlotDuration { get; set; }
}

public class ScheduleException
{
    public DateOnly Date { get; set; }
    public string Reason { get; set; } = null!;
    public bool Available { get; set; }
    public List<Shift>? CustomShifts { get; set; }
}
```

### Enums

```csharp
namespace DoctorWare.Domain.Enums;

public enum AppointmentStatus
{
    Pending,    // Pendiente
    Confirmed,  // Confirmado
    Cancelled,  // Cancelado
    Completed,  // Completado
    NoShow      // No asistió
}

public enum AppointmentType
{
    Consultation,  // Consulta
    FollowUp,      // Control
    FirstTime,     // Primera vez
    Emergency,     // Urgencia
    Procedure      // Procedimiento
}
```

---

## 📦 DTOs requeridos

### Auth DTOs

```csharp
namespace DoctorWare.Application.DTOs.Auth;

public class LoginRequest
{
    public string Email { get; set; } = null!;
    public string Password { get; set; } = null!;
}

public class LoginResponse
{
    public string Token { get; set; } = null!;
    public string RefreshToken { get; set; } = null!;
    public UserDto User { get; set; } = null!;
}

public class RegisterRequest
{
    public string Email { get; set; } = null!;
    public string Password { get; set; } = null!;
    public string Name { get; set; } = null!;
    public string Role { get; set; } = null!;
    public string Phone { get; set; } = null!;
    public string Dni { get; set; } = null!;
}

public class UserDto
{
    public Guid Id { get; set; }
    public string Email { get; set; } = null!;
    public string Name { get; set; } = null!;
    public string Role { get; set; } = null!;
    public string? Phone { get; set; }
    public string? ProfileImage { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

### Patient DTOs

```csharp
namespace DoctorWare.Application.DTOs.Patients;

public class PatientDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = null!;
    public string? Email { get; set; }
    public string Phone { get; set; } = null!;
    public string Dni { get; set; } = null!;
    public DateTime BirthDate { get; set; }
    public int Age { get; set; }
    public string? Gender { get; set; }
    public string? BloodType { get; set; }
    public DateTime? LastAppointment { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class PatientDetailDto : PatientDto
{
    public Address? Address { get; set; }
    public EmergencyContact? EmergencyContact { get; set; }
    public MedicalHistory? MedicalHistory { get; set; }
    public AppointmentSummary Appointments { get; set; } = new();
    public DateTime UpdatedAt { get; set; }
}

public class AppointmentSummary
{
    public int Total { get; set; }
    public DateTime? LastDate { get; set; }
    public DateTime? NextDate { get; set; }
}

public class CreatePatientRequest
{
    public string Name { get; set; } = null!;
    public string? Email { get; set; }
    public string Phone { get; set; } = null!;
    public string Dni { get; set; } = null!;
    public DateTime BirthDate { get; set; }
    public string? Gender { get; set; }
    public string? BloodType { get; set; }
    public Address? Address { get; set; }
    public EmergencyContact? EmergencyContact { get; set; }
    public MedicalHistory? MedicalHistory { get; set; }
}

public class UpdatePatientRequest
{
    public string? Phone { get; set; }
    public Address? Address { get; set; }
    public MedicalHistory? MedicalHistory { get; set; }
}
```

### Appointment DTOs

```csharp
namespace DoctorWare.Application.DTOs.Appointments;

public class AppointmentDto
{
    public Guid Id { get; set; }
    public string Date { get; set; } = null!;
    public string Time { get; set; } = null!;
    public DateTime DateTime { get; set; }
    public int Duration { get; set; }
    public string Status { get; set; } = null!;
    public string Type { get; set; } = null!;
    public PatientSummaryDto Patient { get; set; } = null!;
    public ProfessionalSummaryDto Professional { get; set; } = null!;
    public string Reason { get; set; } = null!;
    public string? Notes { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class AppointmentDetailDto : AppointmentDto
{
    public string? Diagnosis { get; set; }
    public string? Treatment { get; set; }
    public List<Prescription>? Prescriptions { get; set; }
    public List<Attachment>? Attachments { get; set; }
    public DateTime UpdatedAt { get; set; }
}

public class PatientSummaryDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = null!;
    public string Dni { get; set; } = null!;
    public string Phone { get; set; } = null!;
}

public class ProfessionalSummaryDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = null!;
    public string? Specialization { get; set; }
}

public class CreateAppointmentRequest
{
    public Guid PatientId { get; set; }
    public Guid ProfessionalId { get; set; }
    public string Date { get; set; } = null!; // YYYY-MM-DD
    public string Time { get; set; } = null!; // HH:mm
    public int Duration { get; set; } = 30;
    public string Type { get; set; } = "consultation";
    public string Reason { get; set; } = null!;
    public string? Notes { get; set; }
}

public class UpdateAppointmentRequest
{
    public string? Status { get; set; }
    public string? Date { get; set; }
    public string? Time { get; set; }
    public string? Notes { get; set; }
}

public class AvailableSlotDto
{
    public string Time { get; set; } = null!;
    public DateTime DateTime { get; set; }
    public bool Available { get; set; }
    public string? Reason { get; set; }
}
```

---

## ✅ Validaciones con FluentValidation

### LoginRequestValidator

```csharp
using FluentValidation;
using DoctorWare.Application.DTOs.Auth;

namespace DoctorWare.Application.Validators;

public class LoginRequestValidator : AbstractValidator<LoginRequest>
{
    public LoginRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("El email es requerido")
            .EmailAddress().WithMessage("El email debe ser válido")
            .MaximumLength(255).WithMessage("El email no puede exceder 255 caracteres");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("La contraseña es requerida")
            .MinimumLength(8).WithMessage("La contraseña debe tener al menos 8 caracteres");
    }
}
```

### RegisterRequestValidator

```csharp
using FluentValidation;
using DoctorWare.Application.DTOs.Auth;

namespace DoctorWare.Application.Validators;

public class RegisterRequestValidator : AbstractValidator<RegisterRequest>
{
    public RegisterRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("El email es requerido")
            .EmailAddress().WithMessage("El email debe ser válido")
            .MaximumLength(255);

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("La contraseña es requerida")
            .MinimumLength(8).WithMessage("Mínimo 8 caracteres")
            .Matches(@"[A-Z]").WithMessage("Debe contener al menos una mayúscula")
            .Matches(@"[a-z]").WithMessage("Debe contener al menos una minúscula")
            .Matches(@"[0-9]").WithMessage("Debe contener al menos un número");

        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("El nombre es requerido")
            .MaximumLength(255);

        RuleFor(x => x.Role)
            .NotEmpty().WithMessage("El rol es requerido")
            .Must(BeValidRole).WithMessage("Rol inválido. Debe ser: professional, secretary, patient, admin");

        RuleFor(x => x.Phone)
            .NotEmpty().WithMessage("El teléfono es requerido")
            .Matches(@"^\+?\d{1,4}?[-.\s]?\(?\d{1,3}?\)?[-.\s]?\d{1,4}[-.\s]?\d{1,4}[-.\s]?\d{1,9}$")
            .WithMessage("Formato de teléfono inválido");

        RuleFor(x => x.Dni)
            .NotEmpty().WithMessage("El DNI es requerido")
            .Matches(@"^\d{7,8}$").WithMessage("El DNI debe tener 7 u 8 dígitos");
    }

    private bool BeValidRole(string role)
    {
        var validRoles = new[] { "professional", "secretary", "patient", "admin" };
        return validRoles.Contains(role.ToLower());
    }
}
```

### CreatePatientValidator

```csharp
using FluentValidation;
using DoctorWare.Application.DTOs.Patients;

namespace DoctorWare.Application.Validators;

public class CreatePatientValidator : AbstractValidator<CreatePatientRequest>
{
    public CreatePatientValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("El nombre es requerido")
            .MaximumLength(255);

        RuleFor(x => x.Email)
            .EmailAddress().When(x => !string.IsNullOrEmpty(x.Email))
            .WithMessage("Email inválido");

        RuleFor(x => x.Phone)
            .NotEmpty().WithMessage("El teléfono es requerido");

        RuleFor(x => x.Dni)
            .NotEmpty().WithMessage("El DNI es requerido")
            .Matches(@"^\d{7,8}$").WithMessage("El DNI debe tener 7 u 8 dígitos");

        RuleFor(x => x.BirthDate)
            .NotEmpty().WithMessage("La fecha de nacimiento es requerida")
            .LessThan(DateTime.UtcNow).WithMessage("La fecha de nacimiento no puede ser futura");

        RuleFor(x => x.Gender)
            .Must(g => g == null || new[] { "male", "female", "other" }.Contains(g))
            .WithMessage("Género inválido");
    }
}
```

### CreateAppointmentValidator

```csharp
using FluentValidation;
using DoctorWare.Application.DTOs.Appointments;

namespace DoctorWare.Application.Validators;

public class CreateAppointmentValidator : AbstractValidator<CreateAppointmentRequest>
{
    public CreateAppointmentValidator()
    {
        RuleFor(x => x.PatientId)
            .NotEmpty().WithMessage("El ID del paciente es requerido");

        RuleFor(x => x.ProfessionalId)
            .NotEmpty().WithMessage("El ID del profesional es requerido");

        RuleFor(x => x.Date)
            .NotEmpty().WithMessage("La fecha es requerida")
            .Must(BeValidDate).WithMessage("Formato de fecha inválido (YYYY-MM-DD)")
            .Must(BeNotPastDate).WithMessage("La fecha no puede ser en el pasado");

        RuleFor(x => x.Time)
            .NotEmpty().WithMessage("La hora es requerida")
            .Matches(@"^([01]\d|2[0-3]):([0-5]\d)$").WithMessage("Formato de hora inválido (HH:mm)");

        RuleFor(x => x.Duration)
            .GreaterThanOrEqualTo(15).WithMessage("La duración mínima es 15 minutos")
            .LessThanOrEqualTo(120).WithMessage("La duración máxima es 120 minutos")
            .Must(x => x % 15 == 0).WithMessage("La duración debe ser múltiplo de 15");

        RuleFor(x => x.Reason)
            .NotEmpty().WithMessage("El motivo de consulta es requerido")
            .MaximumLength(500);
    }

    private bool BeValidDate(string date)
    {
        return DateOnly.TryParseExact(date, "yyyy-MM-dd", out _);
    }

    private bool BeNotPastDate(string date)
    {
        if (DateOnly.TryParseExact(date, "yyyy-MM-dd", out var parsedDate))
        {
            return parsedDate >= DateOnly.FromDateTime(DateTime.UtcNow);
        }
        return false;
    }
}
```

---

## 📤 Respuestas estándar y manejo de errores

### ApiResponse.cs

```csharp
namespace DoctorWare.Application.Common;

public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string? Message { get; set; }

    public static ApiResponse<T> SuccessResponse(T data, string? message = null)
    {
        return new ApiResponse<T>
        {
            Success = true,
            Data = data,
            Message = message
        };
    }
}

public class ErrorResponse
{
    public bool Success { get; set; } = false;
    public ErrorDetail Error { get; set; } = null!;
}

public class ErrorDetail
{
    public string Code { get; set; } = null!;
    public string Message { get; set; } = null!;
    public Dictionary<string, string>? Fields { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    public string? Path { get; set; }
    public string? RequestId { get; set; }
}
```

### PagedResult.cs

```csharp
namespace DoctorWare.Application.Common;

public class PagedResult<T>
{
    public List<T> Items { get; set; } = new();
    public PaginationMetadata Pagination { get; set; } = new();
}

public class PaginationMetadata
{
    public int Page { get; set; }
    public int Limit { get; set; }
    public int Total { get; set; }
    public int TotalPages { get; set; }
    public bool HasNextPage { get; set; }
    public bool HasPrevPage { get; set; }
}
```

### Excepciones personalizadas

```csharp
namespace DoctorWare.Application.Common.Exceptions;

public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
}

public class UnauthorizedException : Exception
{
    public UnauthorizedException(string message) : base(message) { }
}

public class ForbiddenException : Exception
{
    public ForbiddenException(string message) : base(message) { }
}

public class ConflictException : Exception
{
    public ConflictException(string message) : base(message) { }
}

public class ValidationException : Exception
{
    public Dictionary<string, string> Errors { get; }

    public ValidationException(Dictionary<string, string> errors)
        : base("Errores de validación")
    {
        Errors = errors;
    }
}

public class BusinessRuleException : Exception
{
    public BusinessRuleException(string message) : base(message) { }
}
```

### ErrorHandlingMiddleware.cs

```csharp
using DoctorWare.Application.Common;
using DoctorWare.Application.Common.Exceptions;
using System.Net;
using System.Text.Json;

namespace DoctorWare.API.Middleware;

public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ErrorHandlingMiddleware> _logger;

    public ErrorHandlingMiddleware(RequestDelegate next, ILogger<ErrorHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var response = context.Response;
        response.ContentType = "application/json";

        var errorResponse = new ErrorResponse
        {
            Error = new ErrorDetail
            {
                Timestamp = DateTime.UtcNow,
                Path = context.Request.Path,
                RequestId = context.TraceIdentifier
            }
        };

        switch (exception)
        {
            case UnauthorizedException:
                response.StatusCode = (int)HttpStatusCode.Unauthorized;
                errorResponse.Error.Code = "UNAUTHORIZED";
                errorResponse.Error.Message = exception.Message;
                break;

            case ForbiddenException:
                response.StatusCode = (int)HttpStatusCode.Forbidden;
                errorResponse.Error.Code = "FORBIDDEN";
                errorResponse.Error.Message = exception.Message;
                break;

            case NotFoundException:
                response.StatusCode = (int)HttpStatusCode.NotFound;
                errorResponse.Error.Code = "NOT_FOUND";
                errorResponse.Error.Message = exception.Message;
                break;

            case ConflictException:
                response.StatusCode = (int)HttpStatusCode.Conflict;
                errorResponse.Error.Code = "CONFLICT";
                errorResponse.Error.Message = exception.Message;
                break;

            case ValidationException validationEx:
                response.StatusCode = (int)HttpStatusCode.BadRequest;
                errorResponse.Error.Code = "VALIDATION_ERROR";
                errorResponse.Error.Message = "Errores de validación en los datos enviados";
                errorResponse.Error.Fields = validationEx.Errors;
                break;

            case BusinessRuleException:
                response.StatusCode = (int)HttpStatusCode.UnprocessableEntity;
                errorResponse.Error.Code = "BUSINESS_RULE_VIOLATION";
                errorResponse.Error.Message = exception.Message;
                break;

            default:
                response.StatusCode = (int)HttpStatusCode.InternalServerError;
                errorResponse.Error.Code = "INTERNAL_ERROR";
                errorResponse.Error.Message = "Error interno del servidor";
                _logger.LogError(exception, "Unhandled exception occurred");
                break;
        }

        var jsonResponse = JsonSerializer.Serialize(errorResponse, new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        });

        await response.WriteAsync(jsonResponse);
    }
}
```

---

## 🌐 CORS y seguridad

### Configuración CORS en Program.cs

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins(
            "http://localhost:4200",              // Desarrollo
            "https://app.doctorware.com",         // Producción
            "https://staging.doctorware.com"      // Staging
        )
        .AllowAnyHeader()
        .AllowAnyMethod()
        .AllowCredentials()
        .WithExposedHeaders("X-Pagination", "X-Request-Id");
    });
});

// Aplicar en pipeline
app.UseCors("AllowFrontend");
```

### Headers de seguridad

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
    context.Response.Headers.Add("Referrer-Policy", "strict-origin-when-cross-origin");
    
    await next();
});
```

### Rate Limiting (ASP.NET Core 7+)

```csharp
using Microsoft.AspNetCore.RateLimiting;
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api", limiterOptions =>
    {
        limiterOptions.PermitLimit = 100;
        limiterOptions.Window = TimeSpan.FromMinutes(15);
        limiterOptions.QueueLimit = 0;
    });

    options.OnRejected = async (context, cancellationToken) =>
    {
        context.HttpContext.Response.StatusCode = 429;
        await context.HttpContext.Response.WriteAsJsonAsync(new
        {
            success = false,
            error = new
            {
                code = "RATE_LIMIT_EXCEEDED",
                message = "Demasiadas peticiones, intenta más tarde"
            }
        }, cancellationToken);
    };
});

// Aplicar
app.UseRateLimiter();

// En controllers
[EnableRateLimiting("api")]
public class AuthController : ControllerBase
{
    // ...
}
```

---

## 📄 Paginación y filtros

### Query Parameters Base

```csharp
namespace DoctorWare.Application.Common;

public class QueryParameters
{
    private int _page = 1;
    private int _limit = 20;

    public int Page
    {
        get => _page;
        set => _page = value < 1 ? 1 : value;
    }

    public int Limit
    {
        get => _limit;
        set => _limit = value > 100 ? 100 : (value < 1 ? 20 : value);
    }

    public string? Search { get; set; }
    public string? SortBy { get; set; } = "CreatedAt";
    public string? Order { get; set; } = "desc";
}
```

### Implementación de paginación

```csharp
public static class PaginationExtensions
{
    public static async Task<PagedResult<T>> ToPagedResultAsync<T>(
        this IQueryable<T> query,
        int page,
        int limit)
    {
        var total = await query.CountAsync();
        var totalPages = (int)Math.Ceiling(total / (double)limit);

        var items = await query
            .Skip((page - 1) * limit)
            .Take(limit)
            .ToListAsync();

        return new PagedResult<T>
        {
            Items = items,
            Pagination = new PaginationMetadata
            {
                Page = page,
                Limit = limit,
                Total = total,
                TotalPages = totalPages,
                HasNextPage = page < totalPages,
                HasPrevPage = page > 1
            }
        };
    }
}
```

### Ejemplo en Controller

```csharp
[HttpGet]
[AuthorizeRoles(UserRole.Professional, UserRole.Secretary, UserRole.Admin)]
public async Task<IActionResult> GetPatients([FromQuery] PatientQueryParams queryParams)
{
    var query = _context.Patients
        .Where(p => p.DeletedAt == null)
        .AsQueryable();

    // Aplicar búsqueda
    if (!string.IsNullOrEmpty(queryParams.Search))
    {
        query = query.Where(p =>
            p.Name.Contains(queryParams.Search) ||
            p.Dni.Contains(queryParams.Search) ||
            (p.Email != null && p.Email.Contains(queryParams.Search))
        );
    }

    // Aplicar ordenamiento
    query = queryParams.SortBy?.ToLower() switch
    {
        "name" => queryParams.Order == "asc"
            ? query.OrderBy(p => p.Name)
            : query.OrderByDescending(p => p.Name),
        _ => query.OrderByDescending(p => p.CreatedAt)
    };

    var result = await query.ToPagedResultAsync(queryParams.Page, queryParams.Limit);

    var response = new
    {
        patients = _mapper.Map<List<PatientDto>>(result.Items),
        pagination = result.Pagination
    };

    return Ok(ApiResponse<object>.SuccessResponse(response));
}
```

---

## 🧪 Testing con xUnit

### Estructura de pruebas

```csharp
// DoctorWare.Tests/Unit/Services/AuthServiceTests.cs
using Xunit;
using Moq;
using FluentAssertions;
using DoctorWare.Application.Services;
using DoctorWare.Application.DTOs.Auth;
using DoctorWare.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

namespace DoctorWare.Tests.Unit.Services;

public class AuthServiceTests
{
    private readonly Mock<ApplicationDbContext> _mockContext;
    private readonly Mock<JwtTokenGenerator> _mockTokenGenerator;
    private readonly AuthService _authService;

    public AuthServiceTests()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;

        _mockContext = new Mock<ApplicationDbContext>(options);
        _mockTokenGenerator = new Mock<JwtTokenGenerator>();
        _authService = new AuthService(_mockContext.Object, _mockTokenGenerator.Object);
    }

    [Fact]
    public async Task LoginAsync_WithValidCredentials_ReturnsLoginResponse()
    {
        // Arrange
        var request = new LoginRequest
        {
            Email = "test@example.com",
            Password = "Test1234!"
        };

        // Act
        var result = await _authService.LoginAsync(request);

        // Assert
        result.Should().NotBeNull();
        result.Token.Should().NotBeNullOrEmpty();
        result.User.Email.Should().Be(request.Email);
    }

    [Fact]
    public async Task LoginAsync_WithInvalidCredentials_ThrowsUnauthorizedException()
    {
        // Arrange
        var request = new LoginRequest
        {
            Email = "invalid@example.com",
            Password = "WrongPassword"
        };

        // Act & Assert
        await Assert.ThrowsAsync<UnauthorizedException>(
            () => _authService.LoginAsync(request)
        );
    }

    [Theory]
    [InlineData("professional")]
    [InlineData("secretary")]
    [InlineData("patient")]
    [InlineData("admin")]
    public async Task RegisterAsync_WithValidRole_CreatesUser(string role)
    {
        // Arrange
        var request = new RegisterRequest
        {
            Email = $"{role}@test.com",
            Password = "Test1234!",
            Name = $"Test {role}",
            Role = role,
            Phone = "+54 11 1234-5678",
            Dni = "12345678"
        };

        // Act
        var result = await _authService.RegisterAsync(request);

        // Assert
        result.Should().NotBeNull();
        result.Role.Should().Be(role.ToLower());
    }
}
```

### Integration Tests

```csharp
// DoctorWare.Tests/Integration/Controllers/AuthControllerTests.cs
using Xunit;
using Microsoft.AspNetCore.Mvc.Testing;
using System.Net.Http.Json;
using FluentAssertions;

namespace DoctorWare.Tests.Integration.Controllers;

public class AuthControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public AuthControllerTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Login_WithValidCredentials_ReturnsOk()
    {
        // Arrange
        var loginRequest = new
        {
            email = "doctor@test.com",
            password = "Test1234!"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/auth/login", loginRequest);

        // Assert
        response.StatusCode.Should().Be(System.Net.HttpStatusCode.OK);
        var content = await response.Content.ReadFromJsonAsync<ApiResponse<LoginResponse>>();
        content.Should().NotBeNull();
        content!.Success.Should().BeTrue();
        content.Data.Token.Should().NotBeNullOrEmpty();
    }

    [Fact]
    public async Task Login_WithInvalidCredentials_ReturnsUnauthorized()
    {
        // Arrange
        var loginRequest = new
        {
            email = "invalid@test.com",
            password = "WrongPassword"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/auth/login", loginRequest);

        // Assert
        response.StatusCode.Should().Be(System.Net.HttpStatusCode.Unauthorized);
    }
}
```

### Test Helpers

```csharp
// DoctorWare.Tests/Helpers/TestDataBuilder.cs
using DoctorWare.Domain.Entities;
using DoctorWare.Domain.Enums;

namespace DoctorWare.Tests.Helpers;

public static class TestDataBuilder
{
    public static User CreateTestUser(UserRole role = UserRole.Professional)
    {
        return new User
        {
            Id = Guid.NewGuid(),
            Email = $"test_{role}@example.com",
            Password = BCrypt.Net.BCrypt.HashPassword("Test1234!"),
            Name = $"Test {role}",
            Role = role,
            Phone = "+54 11 1234-5678",
            Dni = "12345678",
            IsActive = true,
            CreatedAt = DateTime.UtcNow
        };
    }

    public static Patient CreateTestPatient(Guid professionalId)
    {
        return new Patient
        {
            Id = Guid.NewGuid(),
            Name = "Juan Pérez",
            Email = "juan@example.com",
            Phone = "+54 11 9876-5432",
            Dni = "87654321",
            BirthDate = new DateTime(1985, 5, 15),
            Gender = "male",
            ProfessionalId = professionalId,
            CreatedAt = DateTime.UtcNow
        };
    }

    public static Appointment CreateTestAppointment(Guid patientId, Guid professionalId)
    {
        return new Appointment
        {
            Id = Guid.NewGuid(),
            PatientId = patientId,
            ProfessionalId = professionalId,
            Date = DateOnly.FromDateTime(DateTime.UtcNow.AddDays(1)),
            Time = new TimeOnly(10, 0),
            Duration = 30,
            Status = AppointmentStatus.Pending,
            Type = AppointmentType.Consultation,
            Reason = "Consulta de control",
            ConfirmationCode = $"DW-{DateTime.UtcNow:yyyyMMdd}-{Guid.NewGuid():N}",
            CreatedAt = DateTime.UtcNow
        };
    }
}
```

---

## 📋 Endpoints de la API - Ejemplos completos

### AuthController completo

```csharp
using DoctorWare.Application.DTOs.Auth;
using DoctorWare.Application.Interfaces;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;

namespace DoctorWare.API.Controllers;

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;

    public AuthController(IAuthService authService)
    {
        _authService = authService;
    }

    /// <summary>
    /// Iniciar sesión
    /// </summary>
    [HttpPost("login")]
    [ProducesResponseType(typeof(ApiResponse<LoginResponse>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> Login([FromBody] LoginRequest request)
    {
        var response = await _authService.LoginAsync(request);
        return Ok(ApiResponse<LoginResponse>.SuccessResponse(response));
    }

    /// <summary>
    /// Registrar nuevo usuario
    /// </summary>
    [HttpPost("register")]
    [ProducesResponseType(typeof(ApiResponse<UserDto>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Register([FromBody] RegisterRequest request)
    {
        var user = await _authService.RegisterAsync(request);
        return StatusCode(201, ApiResponse<UserDto>.SuccessResponse(
            user, 
            "Usuario registrado exitosamente"
        ));
    }

    /// <summary>
    /// Obtener información del usuario actual
    /// </summary>
    [HttpGet("me")]
    [Authorize]
    [ProducesResponseType(typeof(ApiResponse<UserDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> GetMe()
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var user = await _authService.GetUserByIdAsync(Guid.Parse(userId!));
        return Ok(ApiResponse<UserDto>.SuccessResponse(user));
    }

    /// <summary>
    /// Renovar token JWT
    /// </summary>
    [HttpPost("refresh")]
    [ProducesResponseType(typeof(ApiResponse<TokenResponse>), StatusCodes.Status200OK)]
    public async Task<IActionResult> RefreshToken([FromBody] RefreshTokenRequest request)
    {
        var response = await _authService.RefreshTokenAsync(request);
        return Ok(ApiResponse<TokenResponse>.SuccessResponse(response));
    }

    /// <summary>
    /// Solicitar recuperación de contraseña
    /// </summary>
    [HttpPost("forgot-password")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    public async Task<IActionResult> ForgotPassword([FromBody] ForgotPasswordRequest request)
    {
        await _authService.ForgotPasswordAsync(request);
        return Ok(ApiResponse<object>.SuccessResponse(
            null, 
            "Se ha enviado un correo con instrucciones"
        ));
    }
}
```

### PatientsController completo

```csharp
using DoctorWare.Application.DTOs.Patients;
using DoctorWare.Application.Interfaces;
using DoctorWare.API.Attributes;
using DoctorWare.Domain.Enums;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;

namespace DoctorWare.API.Controllers;

[ApiController]
[Route("api/patients")]
[Authorize]
public class PatientsController : ControllerBase
{
    private readonly IPatientService _patientService;

    public PatientsController(IPatientService patientService)
    {
        _patientService = patientService;
    }

    /// <summary>
    /// Listar pacientes con paginación y filtros
    /// </summary>
    [HttpGet]
    [AuthorizeRoles(UserRole.Professional, UserRole.Secretary, UserRole.Admin)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status200OK)]
    public async Task<IActionResult> GetPatients([FromQuery] PatientQueryParams queryParams)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        var result = await _patientService.GetPatientsAsync(queryParams, userId, userRole!);
        
        return Ok(ApiResponse<object>.SuccessResponse(new
        {
            patients = result.Items,
            pagination = result.Pagination
        }));
    }

    /// <summary>
    /// Obtener detalle de un paciente
    /// </summary>
    [HttpGet("{id:guid}")]
    [AuthorizeRoles(UserRole.Professional, UserRole.Secretary, UserRole.Admin)]
    [ProducesResponseType(typeof(ApiResponse<PatientDetailDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetPatient(Guid id)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        var patient = await _patientService.GetPatientByIdAsync(id, userId, userRole!);
        return Ok(ApiResponse<PatientDetailDto>.SuccessResponse(patient));
    }

    /// <summary>
    /// Crear nuevo paciente
    /// </summary>
    [HttpPost]
    [AuthorizeRoles(UserRole.Professional, UserRole.Admin)]
    [ProducesResponseType(typeof(ApiResponse<PatientDto>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreatePatient([FromBody] CreatePatientRequest request)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var patient = await _patientService.CreatePatientAsync(request, userId);
        
        return CreatedAtAction(
            nameof(GetPatient),
            new { id = patient.Id },
            ApiResponse<PatientDto>.SuccessResponse(
                patient, 
                "Paciente creado exitosamente"
            )
        );
    }

    /// <summary>
    /// Actualizar paciente
    /// </summary>
    [HttpPut("{id:guid}")]
    [AuthorizeRoles(UserRole.Professional, UserRole.Admin)]
    [ProducesResponseType(typeof(ApiResponse<PatientDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> UpdatePatient(Guid id, [FromBody] UpdatePatientRequest request)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var patient = await _patientService.UpdatePatientAsync(id, request, userId);
        
        return Ok(ApiResponse<PatientDto>.SuccessResponse(
            patient, 
            "Paciente actualizado exitosamente"
        ));
    }

    /// <summary>
    /// Eliminar paciente (soft delete)
    /// </summary>
    [HttpDelete("{id:guid}")]
    [AuthorizeRoles(UserRole.Professional, UserRole.Admin)]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> DeletePatient(Guid id)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        await _patientService.DeletePatientAsync(id, userId);
        
        return Ok(ApiResponse<object>.SuccessResponse(
            null, 
            "Paciente eliminado exitosamente"
        ));
    }
}
```

### AppointmentsController completo

```csharp
using DoctorWare.Application.DTOs.Appointments;
using DoctorWare.Application.Interfaces;
using DoctorWare.API.Attributes;
using DoctorWare.Domain.Enums;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;

namespace DoctorWare.API.Controllers;

[ApiController]
[Route("api/appointments")]
[Authorize]
public class AppointmentsController : ControllerBase
{
    private readonly IAppointmentService _appointmentService;

    public AppointmentsController(IAppointmentService appointmentService)
    {
        _appointmentService = appointmentService;
    }

    /// <summary>
    /// Listar turnos
    /// </summary>
    [HttpGet]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAppointments([FromQuery] AppointmentQueryParams queryParams)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        var result = await _appointmentService.GetAppointmentsAsync(queryParams, userId, userRole!);
        
        return Ok(ApiResponse<object>.SuccessResponse(new
        {
            appointments = result.Items,
            pagination = result.Pagination
        }));
    }

    /// <summary>
    /// Obtener detalle de un turno
    /// </summary>
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(ApiResponse<AppointmentDetailDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetAppointment(Guid id)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        var appointment = await _appointmentService.GetAppointmentByIdAsync(id, userId, userRole!);
        return Ok(ApiResponse<AppointmentDetailDto>.SuccessResponse(appointment));
    }

    /// <summary>
    /// Crear nuevo turno
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(ApiResponse<AppointmentDto>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreateAppointment([FromBody] CreateAppointmentRequest request)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        var appointment = await _appointmentService.CreateAppointmentAsync(request, userId, userRole!);
        
        return CreatedAtAction(
            nameof(GetAppointment),
            new { id = appointment.Id },
            ApiResponse<AppointmentDto>.SuccessResponse(
                appointment, 
                "Turno creado exitosamente"
            )
        );
    }

    /// <summary>
    /// Actualizar turno
    /// </summary>
    [HttpPut("{id:guid}")]
    [AuthorizeRoles(UserRole.Professional, UserRole.Secretary, UserRole.Admin)]
    [ProducesResponseType(typeof(ApiResponse<AppointmentDto>), StatusCodes.Status200OK)]
    public async Task<IActionResult> UpdateAppointment(Guid id, [FromBody] UpdateAppointmentRequest request)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var appointment = await _appointmentService.UpdateAppointmentAsync(id, request, userId);
        
        return Ok(ApiResponse<AppointmentDto>.SuccessResponse(
            appointment, 
            "Turno actualizado exitosamente"
        ));
    }

    /// <summary>
    /// Cancelar turno
    /// </summary>
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status422UnprocessableEntity)]
    public async Task<IActionResult> CancelAppointment(Guid id, [FromBody] CancelAppointmentRequest? request)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var userRole = User.FindFirst("role")?.Value;

        await _appointmentService.CancelAppointmentAsync(id, request?.CancellationReason, userId, userRole!);
        
        return Ok(ApiResponse<object>.SuccessResponse(
            null, 
            "Turno cancelado exitosamente"
        ));
    }

    /// <summary>
    /// Obtener horarios disponibles
    /// </summary>
    [HttpGet("available")]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAvailableSlots(
        [FromQuery] Guid professionalId, 
        [FromQuery] string date)
    {
        var slots = await _appointmentService.GetAvailableSlotsAsync(professionalId, date);
        
        return Ok(ApiResponse<object>.SuccessResponse(new
        {
            date,
            professional = new { id = professionalId },
            availableSlots = slots
        }));
    }
}
```

---

## 🗄️ Migraciones de Entity Framework Core

### Crear migración inicial

```bash
# Desde la carpeta raíz del proyecto
dotnet ef migrations add InitialCreate --project DoctorWare.Infrastructure --startup-project DoctorWare.API

# Aplicar migración
dotnet ef database update --project DoctorWare.Infrastructure --startup-project DoctorWare.API
```

### DbInitializer para datos de prueba

```csharp
using DoctorWare.Domain.Entities;
using DoctorWare.Domain.Enums;

namespace DoctorWare.Infrastructure.Data;

public static class DbInitializer
{
    public static async Task SeedAsync(ApplicationDbContext context)
    {
        if (context.Users.Any())
            return; // Ya hay datos

        var users = new[]
        {
            new User
            {
                Id = Guid.NewGuid(),
                Email = "doctor@test.com",
                Password = BCrypt.Net.BCrypt.HashPassword("Test1234!"),
                Name = "Dr. Juan Pérez",
                Role = UserRole.Professional,
                Phone = "+54 11 1111-1111",
                Dni = "11111111",
                Specialization = "Cardiología",
                LicenseNumber = "MN-12345",
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            },
            new User
            {
                Id = Guid.NewGuid(),
                Email = "secretary@test.com",
                Password = BCrypt.Net.BCrypt.HashPassword("Test1234!"),
                Name = "María González",
                Role = UserRole.Secretary,
                Phone = "+54 11 2222-2222",
                Dni = "22222222",
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            },
            new User
            {
                Id = Guid.NewGuid(),
                Email = "patient@test.com",
                Password = BCrypt.Net.BCrypt.HashPassword("Test1234!"),
                Name = "Carlos Rodríguez",
                Role = UserRole.Patient,
                Phone = "+54 11 3333-3333",
                Dni = "33333333",
                BirthDate = new DateTime(1990, 5, 15),
                Gender = "male",
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            },
            new User
            {
                Id = Guid.NewGuid(),
                Email = "admin@test.com",
                Password = BCrypt.Net.BCrypt.HashPassword("Test1234!"),
                Name = "Admin Clinitech",
                Role = UserRole.Admin,
                Phone = "+54 11 4444-4444",
                Dni = "44444444",
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            }
        };

        context.Users.AddRange(users);
        await context.SaveChangesAsync();
    }
}

// Llamar desde Program.cs
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    await context.Database.MigrateAsync();
    
    if (app.Environment.IsDevelopment())
    {
        await DbInitializer.SeedAsync(context);
    }
}
```

---

## ✅ Checklist de integración

### Antes de conectar con el frontend

- [ ] **JWT configurado correctamente**
  - [ ] Secret key de al menos 32 caracteres
  - [ ] Claim `role` en lowercase: `professional`, `secretary`, `patient`, `admin`
  - [ ] Claim `sub` con el ID del usuario (Guid)
  - [ ] Expiración de 24 horas

- [ ] **Todos los endpoints implementados**
  - [ ] POST `/api/auth/login`
  - [ ] POST `/api/auth/register`
  - [ ] GET `/api/auth/me`
  - [ ] GET `/api/users/me`
  - [ ] PUT `/api/users/me`
  - [ ] GET `/api/patients`
  - [ ] POST `/api/patients`
  - [ ] GET `/api/patients/{id}`
  - [ ] PUT `/api/patients/{id}`
  - [ ] DELETE `/api/patients/{id}`
  - [ ] GET `/api/appointments`
  - [ ] POST `/api/appointments`
  - [ ] GET `/api/appointments/{id}`
  - [ ] PUT `/api/appointments/{id}`
  - [ ] DELETE `/api/appointments/{id}`
  - [ ] GET `/api/appointments/available`
  - [ ] GET `/api/schedule`
  - [ ] PUT `/api/schedule`

- [ ] **CORS configurado**
  - [ ] Permite `http://localhost:4200`
  - [ ] Permite credenciales
  - [ ] Headers correctos

- [ ] **Respuestas estandarizadas**
  - [ ] Formato `{ success, data, message }` para éxitos
  - [ ] Formato `{ success, error: { code, message } }` para errores
  - [ ] Códigos HTTP correctos (200, 201, 400, 401, 403, 404, 422, 500)

- [ ] **Validaciones implementadas**
  - [ ] FluentValidation en todos los DTOs
  - [ ] Validaciones de negocio (fechas, horarios, etc.)
  - [ ] DNI y email únicos

- [ ] **Roles funcionando**
  - [ ] Attribute `[AuthorizeRoles]` implementado
  - [ ] Filtrado por rol en queries (pacientes solo ven sus turnos)
  - [ ] Secretarios no pueden ver historia clínica completa

- [ ] **Paginación funcionando**
  - [ ] Query params: page, limit, search, sortBy, order
  - [ ] Respuesta incluye metadata de paginación

- [ ] **Base de datos PostgreSQL**
  - [ ] Conexión funcionando
  - [ ] Migraciones aplicadas
  - [ ] Tipos JSONB para campos complejos
  - [ ] Índices en campos críticos (email, dni, dates)

- [ ] **Datos de prueba creados**
  - [ ] Al menos un usuario por rol
  - [ ] Contraseñas de prueba conocidas

- [ ] **Swagger documentado**
  - [ ] Todos los endpoints documentados
  - [ ] JWT en Swagger configurado
  - [ ] Ejemplos de request/response

---

## 🧪 Pruebas de integración con curl

### Test de Login

```bash
curl -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "doctor@test.com",
    "password": "Test1234!"
  }'

# Debe retornar:
# {
#   "success": true,
#   "data": {
#     "token": "eyJhbGc...",
#     "refreshToken": "...",
#     "user": {
#       "id": "...",
#       "email": "doctor@test.com",
#       "name": "Dr. Juan Pérez",
#       "role": "professional"
#     }
#   }
# }
```

### Test de endpoint protegido

```bash
TOKEN="your-jwt-token-here"

curl -X GET https://localhost:5001/api/auth/me \
  -H "Authorization: Bearer $TOKEN"

# Debe retornar datos del usuario
```

### Test de autorización por rol

```bash
# Con token de paciente (debe fallar - 403)
curl -X GET https://localhost:5001/api/patients \
  -H "Authorization: Bearer $PATIENT_TOKEN"

# Con token de profesional (debe funcionar - 200)
curl -X GET https://localhost:5001/api/patients \
  -H "Authorization: Bearer $PROFESSIONAL_TOKEN"
```

---

## 📚 Recursos y documentación

### Documentación oficial

- [ASP.NET Core Documentation](https://docs.microsoft.com/en-us/aspnet/core/)
- [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
- [PostgreSQL con EF Core](https://www.npgsql.org/efcore/)
- [FluentValidation](https://docs.fluentvalidation.net/)
- [xUnit](https://xunit.net/)

### Herramientas útiles

- **Postman**: Para probar endpoints
- **DBeaver**: Cliente PostgreSQL
- **Swagger UI**: Documentación interactiva (incluida)
- **dotnet-ef**: CLI para migraciones

---

## 📝 Notas finales para el equipo Backend

### Puntos críticos a tener en cuenta

1. **Campo `role` en JWT**: DEBE ser lowercase y exactamente uno de: `professional`, `secretary`, `patient`, `admin`

2. **Formato de fechas**: Usar ISO 8601 (UTC) para todas las fechas: `2024-10-11T14:30:00Z`

3. **Soft deletes**: Usar `DeletedAt` nullable en lugar de eliminar físicamente

4. **Validación doble**: Validar en backend aunque el frontend valide

5. **Filtrado por rol**: Los pacientes solo deben ver sus propios datos, los profesionales solo sus recursos

6. **CORS**: Debe estar configurado ANTES de probar con el frontend

7. **Paginación**: Limitar resultados con máximo de 100 items por página

8. **Códigos de confirmación**: Generar códigos únicos para turnos (ej: `DW-20241011-ABC123`)

9. **Índices de base de datos**: Agregar índices en: email, dni, appointment dates, patient_id, professional_id

10. **Logging**: Loguear todos los errores 500 con stack trace en desarrollo

### Comunicación con Frontend

- Cualquier cambio en estructura de respuesta debe notificarse
- Nuevos campos opcionales pueden agregarse libremente
- Cambios en campos existentes requieren coordinación
- Documentar en Swagger todos los cambios

---

## 🎯 Resumen ejecutivo

**Para el desarrollador Backend:**

Este proyecto requiere una API REST en **ASP.NET Core 8** con **PostgreSQL 17** que implemente:

1. ✅ Autenticación JWT con 4 roles específicos
2. ✅ CRUD completo de Usuarios, Pacientes, Turnos y Agendas
3. ✅ Sistema de autorización basado en roles (RBAC)
4. ✅ Validación con FluentValidation
5. ✅ Respuestas estandarizadas
6. ✅ Paginación y filtros
7. ✅ Testing con xUnit
8. ✅ Documentación con Swagger

**El frontend espera:**
- Prefijo `/api` en todas las rutas
- Claim `role` en lowercase en JWT
- Formato específico de respuestas JSON
- CORS habilitado para `localhost:4200`
- Códigos HTTP correctos

**Stack completo:**
- ASP.NET Core 8.0+
- Entity Framework Core 8.0
- PostgreSQL 17
- JWT Bearer Authentication
- FluentValidation
- xUnit + Moq
- Swagger/Swashbuckle

---

**Documento actualizado**: Octubre 2025  
**Versión**: 1.0.0 (ASP.NET Core)  
**Desarrollado por**: CLINITECH © 2025
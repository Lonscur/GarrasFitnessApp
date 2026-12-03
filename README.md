# GarrasFitnessApp

Gym management system built with **.NET 10**, **ASP.NET Core Web API**, **ASP.NET Core MVC**, and **MySQL** (via Entity Framework Core + Pomelo).

## Architecture

- **`GarrasFitnessAPI/`** — RESTful backend API (`net10.0`)
  - Entity Framework Core 9.0 + `Pomelo.EntityFrameworkCore.MySql` 9.0
  - Password hashing with `BCrypt.Net-Next`
  - API documentation via Swagger / OpenAPI (`Swashbuckle.AspNetCore`)
  - CORS policy configured for client consumption
- **`GarrasFitnessApp/`** — Web frontend client (`net10.0`, ASP.NET Core MVC / Razor Views)
  - Consumes `GarrasFitnessAPI` via `HttpClient`
  - Cookie-based authentication (`CookieAuthenticationDefaults`)

## Modules & Domain Features

- **Authentication & Users (`Auth`):** Login/logout, user accounts (`Usuario`), and roles (`Rol`)
- **Members (`Socios`):** Member management and delinquency tracking
- **Access & Attendance (`Acceso`):** Check-in / attendance tracking (`Asistencia`)
- **Plans & Promotions (`Promociones`):** Membership plans (`Plan`) and promotional offers (`Promocion`)
- **Payments & Cash Register (`Pagos`, `Caja`):** Payment registration (`Pago`), payment history, and cash register operations

## Project Structure

```text
├── GarrasFitnessApp.slnx
├── GarrasFitnessAPI/
│   ├── Controllers/      # AccesoApiController, AuthApiController, CajaApiController, PagosApiController, PromocionesApiController, SociosApiController
│   ├── Data/             # ApplicationDbContext
│   ├── Migrations/       # EF Core migrations
│   ├── Models/           # Asistencia, Pago, Plan, Promocion, Rol, Socio, Usuario
│   └── Program.cs
└── GarrasFitnessApp/
    ├── Controllers/      # AccesoController, AuthController, CajaController, HomeController, PagosController, PromocionesController, SociosController
    ├── Models/
    ├── Views/            # Razor views per module
    ├── wwwroot/
    └── Program.cs
```

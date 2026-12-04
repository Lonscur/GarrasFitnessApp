# GarrasFitnessApp

Gym management system built with **.NET 10**, **ASP.NET Core Web API**, **ASP.NET Core MVC**, and **MySQL** (via Entity Framework Core + Pomelo).

## Screenshots

### Web Client (`GarrasFitnessApp` — Home)
![Home View](docs/screenshots/home-club.png)

### Front-Desk Access Control (`Acceso`)
![Access Control View](docs/screenshots/control-acceso.png)

### REST API Documentation (`Swagger / OpenAPI`)
![Swagger UI](docs/screenshots/swagger-api.png)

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

## Getting Started (Local)

```bash
# 1. Start MySQL and configure ConnectionStrings:DefaultConnection in appsettings.json
# 2. Build the solution
dotnet build GarrasFitnessApp.slnx

# 3. Run the API (HTTPS profile on https://localhost:7286 & http://localhost:5094)
dotnet run --project GarrasFitnessAPI/GarrasFitnessAPI.csproj --launch-profile https

# 4. Run the MVC Web Client (in a second terminal)
dotnet run --project GarrasFitnessApp/GarrasFitnessApp.csproj --launch-profile https
```

- Swagger UI: `http://localhost:5094/swagger`
- Web App: `https://localhost:7022` (or `http://localhost:5166`)

## Project Structure

```text
├── GarrasFitnessApp.slnx
├── docs/
│   └── screenshots/      # UI and Swagger screenshots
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

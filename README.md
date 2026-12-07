# Portfolio API

A RESTful backend API for a developer portfolio, built with ASP.NET Core 9. It manages profiles, projects, skills, tech stacks, technologies, certificates, GitHub integration, analytics, contact messages, and JWT-based authentication.

## Technologies Used

- **ASP.NET Core 9.0** (`net9.0`)
- **Entity Framework Core 9.0** with **SQL Server**
- **ASP.NET Core Identity** & **JWT Bearer Authentication**
- **AutoMapper**
- **FluentValidation**
- **Swashbuckle (Swagger / OpenAPI)**
- **MailKit** & **MimeKit**

## Project Structure

- `Portfolio.sln` – Visual Studio / .NET solution file
- `Portfolio/` – Main ASP.NET Core Web API project
  - `Controllers/` – API endpoints (`Authentication`, `Profile`, `Projects`, `Skills`, `Stacks`, `Technologies`, `Certificates`, `Contact`, `GitHub`, `Analytics`)
  - `Entities/`, `DTOs/`, `Models/` – Domain entities, data transfer objects, and request/response models
  - `Persistence/` – `DbContext` and database configurations
  - `Services/`, `Interfaces/`, `Abstractions/` – Business logic and service abstractions
  - `Authentication/` – JWT and identity setup
  - `Mapping/` – AutoMapper profiles
  - `Errors/` – Error handling and responses
  - `wwwroot/` – Static files and uploaded images

## Getting Started

1. **Prerequisites**: [.NET 9 SDK](https://dotnet.microsoft.com/download) and SQL Server.
2. **Configure settings**: Update `Portfolio/appsettings.json` (or user secrets) with your SQL Server connection string, JWT settings, and mail configuration.
3. **Run the API**:
   ```bash
   cd Portfolio
   dotnet restore
   dotnet ef database update
   dotnet run
   ```
4. **Explore endpoints**: Open Swagger UI in your browser when running in development mode.

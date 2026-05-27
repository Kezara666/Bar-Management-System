# Bar Management System API

ASP.NET Core Web API for bar and restaurant back-office operations — branches, products, and suppliers.

## Overview

RESTful backend with Entity Framework Core, repository pattern, AutoMapper, JWT authentication, and Docker support. Designed to pair with an Angular frontend for full-stack bar inventory management.

## Features

- Branch management API
- Product catalog CRUD
- Supplier management
- JWT Bearer authentication
- Entity Framework Core migrations
- Swagger/OpenAPI documentation
- Docker containerization

## Tech Stack

- **.NET 6** / ASP.NET Core Web API
- **Entity Framework Core 7** + SQL Server
- **AutoMapper**
- **JWT Bearer** authentication
- **Swagger** (Swashbuckle)

## Getting Started

### Prerequisites

- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- SQL Server (local or Docker)

### Run locally

```bash
dotnet restore
dotnet ef database update
dotnet run
```

Swagger UI is available at `/swagger` in Development.

### Docker

```bash
docker build -t bar-management-api .
docker run -p 8080:8080 bar-management-api
```

## Project Structure

```
Controllers/     # Branch, Product, Supplier endpoints
Model/           # Entity models
Repository/      # Data access layer
DTO/             # Request/response objects
Migrations/      # EF Core migrations
```

## Author

Kezara Lakshan — [GitHub](https://github.com/Kezara666)

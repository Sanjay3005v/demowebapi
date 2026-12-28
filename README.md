# demowebapi

An ASP.NET Core Web API (.NET 10) project for managing **Products** and **Categories** using Entity Framework Core, SQL Server, DTOs, a service layer, and interactive API documentation with Swagger UI and Scalar.

## Tech Stack & Dependencies

- **Language / Framework**: C# / ASP.NET Core (`net10.0`)
- **ORM & Database**:
  - `Microsoft.EntityFrameworkCore` (`10.0.8`)
  - `Microsoft.EntityFrameworkCore.SqlServer` (`10.0.8`)
  - `Microsoft.EntityFrameworkCore.Design` (`10.0.8`)
  - `Microsoft.EntityFrameworkCore.Tools` (`10.0.8`)
- **API Documentation**:
  - `Microsoft.AspNetCore.OpenApi` (`10.0.8`)
  - `Swashbuckle.AspNetCore` (`10.1.7`) — Swagger UI served at the application root (`/`) in `Development`
  - `Scalar.AspNetCore` (`2.14.14`) — Scalar API reference mapped in `Development`

## Project Structure

```text
demowebapi.slnx
demowebapi/
├── Controllers/
│   ├── CategoryController.cs        # Category CRUD endpoints (api/Category/[action])
│   ├── ProductsController.cs        # ProductController: CRUD & search endpoints (api/Product/[action])
│   └── WeatherForecastController.cs # Sample WeatherForecast endpoint (/WeatherForecast)
├── Data/
│   └── AppDbContext.cs              # EF Core DbContext (Products, Categories, model config)
├── Dtos/
│   ├── CategoryDTO.cs
│   ├── CreateCategoryDTO.cs
│   ├── UpdateCategoryDTO.cs
│   ├── DeleteCategoryDTO.cs
│   ├── ProductDTO.cs
│   ├── CreateProductDTO.cs
│   ├── UpdateProductDTO.cs
│   └── DeleteProductDTO.cs
├── Migrations/
│   ├── 20260529092110_InitialCreate.cs
│   ├── 20260529100400_UpdateModelConfig.cs
│   └── AppDbContextModelSnapshot.cs
├── Models/
│   ├── Category.cs                  # CatId, CatName
│   └── Product.cs                   # ProductId, ProductName, ProductPrice, Descriptions, isAvailable, CatId
├── Properties/
│   └── launchSettings.json          # Development HTTP (5059) and HTTPS (7086) profiles
├── Services/
│   ├── ICategoryService.cs
│   ├── CategoryService.cs
│   ├── IProductService.cs
│   └── ProductService.cs
├── Program.cs                       # DI, DbContext, OpenAPI/Swagger/Scalar, and HTTP pipeline setup
├── WeatherForecast.cs
├── appsettings.json                 # Logging and DefaultConnection SQL Server connection string
├── appsettings.Development.json
├── demowebapi.csproj
└── demowebapi.http                  # Sample HTTP request targeting http://localhost:5059/weatherforecast/
```

## API Overview

### Categories (`api/Category/[action]`)

- `GET /api/Category/GetCategory`
- `GET /api/Category/Get`
- `GET /api/Category/GetCategoryById/{catId}`
- `POST /api/Category/Create`
- `PUT /api/Category/Update?id={id}`
- `DELETE /api/Category/Delete/{cid}`

### Products (`api/Product/[action]`)

- `GET /api/Product/GetProduct`
- `GET /api/Product/Get`
- `GET /api/Product/GetAllProducts`
- `GET /api/Product/GetProductById/{pid}`
- `GET /api/Product/SearchProduct/Search?price={price}`
- `GET /api/Product/GetProdPriceAvail/Price/{price}/Avail/{Avail}`
- `GET /api/Product/GetProdNamePriceAvail/Name/{name}/Price/{price}/Avail/{Avail}`
- `POST /api/Product/Create`
- `PUT /api/Product/Update?id={id}`
- `DELETE /api/Product/Delete/{pid}`

### Sample Endpoint

- `GET /WeatherForecast` (also referenced in `demowebapi/demowebapi.http`)

## Configuration & Running Locally

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/)
- SQL Server / SQL Server LocalDB (configured by default in `demowebapi/appsettings.json`)

### Database Setup

`demowebapi/appsettings.json` defines `ConnectionStrings:DefaultConnection` as:

```text
Server=(localdb)\MSSQLLocalDB;Database=demowebapi;Trusted_Connection=True;TrustServerCertificate=True;
```

Update the connection string if using a different SQL Server instance, then apply the existing EF Core migrations from the repository root:

```powershell
dotnet ef database update --project demowebapi
```

### Run the Application

From the repository root:

```powershell
dotnet run --project demowebapi
```

Or launch with the `https` profile defined in `demowebapi/Properties/launchSettings.json`:

```powershell
dotnet run --project demowebapi --launch-profile https
```

Configured development URLs in `demowebapi/Properties/launchSettings.json`:
- HTTP: `http://localhost:5059`
- HTTPS: `https://localhost:7086`

In the `Development` environment (`Program.cs`), Swagger UI is served at `/` (and `/swagger`), OpenAPI at `/openapi/v1.json`, and Scalar API Reference via `MapScalarApiReference()`.

# Bizportal Demo: REST API with EF Core

A demo task (2020): a REST API for a small online shop with clients, wallets, categories, products and orders.

## Projects

| Project | Purpose |
|---|---|
| **Bizportal.Api** | Domain entities, `BizportalDbContext` (EF Core, SQL Server) and a generic data manager |
| **Bizportal.WebApi** | ASP.NET Core Web API with one controller per entity |
| **Bizportal.Api.NUnit** | NUnit integration tests that call the API through an in-process `TestServer` |

## Design

- **Generic data access**: `BizportalManager<T>` (`IBizportalManager<T>`) provides add, delete, get by id and query for any entity derived from `BaseEntity`.
- **Generic controllers**: `BaseController<T>` holds the endpoints (list, get by id, create, delete), so each entity controller (`/api/client`, `/api/product`, `/api/category`, `/api/order`, `/api/wallet`) is only a few lines.
- **Consistent errors**: invalid models return a unified `ErrorResource` through a custom `InvalidModelStateResponseFactory`.
- Queries are read-only (`AsNoTracking`) and can be shaped by the caller.

## Run

Requires the .NET Core 3.1 SDK and SQL Server. Set the `BizportalDemoDb` connection string in `Bizportal.WebApi/appsettings.json`, then:

```
dotnet run --project Bizportal.WebApi
dotnet test
```

## Tech stack

C# · ASP.NET Core 3.1 Web API · Entity Framework Core 3.1 · SQL Server · NUnit

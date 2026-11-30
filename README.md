# Inventory Management (ABP Framework · .NET 8 · Angular 18)

A full-stack inventory and sales app built on the [ABP Framework](https://abp.io) with a layered, domain-driven structure: ASP.NET Core Web API on the backend and an Angular SPA on the frontend.

## Features
- **Customers**: create, edit and list customers
- **Products**: product catalogue with categories and units
- **Sales**: sales invoices with line items (master/detail)
- **Stock summary**: stock in/out transactions and current stock per product
- Authentication and permissions through ABP's built-in OpenIddict identity

## Tech stack
| Layer | Tech |
|---|---|
| Backend | C#, .NET 8, ASP.NET Core, ABP Framework 8.3 (DDD layers: Domain, Application, HttpApi, EF Core) |
| Data | Entity Framework Core, SQL Server, code-first migrations, data seeding |
| Frontend | Angular 18, TypeScript, ABP Angular UI, auto-generated API client proxies |

## Project structure
```
InvManagement/
├── aspnet-core/   # .NET solution (Domain, Application, EF Core, HttpApi.Host, DbMigrator, tests)
└── angular/       # Angular client (customer, product, inv-sales, stock-summary modules)
```

## Running locally
1. Requires .NET 8 SDK, Node.js 18+, and SQL Server (LocalDB or full).
2. Set the connection string in `aspnet-core/src/InvManagement.DbMigrator/appsettings.json` and `InvManagement.HttpApi.Host/appsettings.json`.
3. Run the **DbMigrator** project to create the database and seed data.
4. Start `InvManagement.HttpApi.Host`.
5. In `angular/`, run `npm install` then `npm start`, and open http://localhost:4200.

# Thinh PC Store

E-commerce website for computers and PC parts, built with ASP.NET Core 8 MVC and Entity Framework Core. Lab project for the Web Programming course at HUTECH.

## Features

- **Catalog:** browse products by category and view product details.
- **Cart and checkout:** session-based cart with quantity updates and order placement.
- **Accounts:** register, log in and out, and view order history and order details.
- **Admin:** product create / edit / delete and a dashboard (restricted to the Admin role).

## Stack

ASP.NET Core 8 MVC · Entity Framework Core 8 (code-first migrations) · SQL Server LocalDB · Bootstrap

## Running locally

Requires the .NET 8 SDK and SQL Server LocalDB (installed with Visual Studio).

```bash
dotnet tool install --global dotnet-ef   # if not installed
dotnet ef database update                # creates ThinhPC_Db and seeds products
dotnet run
```

The connection string is in `appsettings.json` (`ConnectionStrings:DefaultConnection`).

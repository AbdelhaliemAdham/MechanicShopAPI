# MechanicShop

MechanicShop is a sample workshop management system built with a server-hosted Blazor WebAssembly front-end and an ASP.NET Core back-end. It demonstrates a modern .NET web app architecture with JWT authentication, CQRS-style application layer, EF Core persistence, SignalR real-time updates, PDF generation, OpenTelemetry, and structured logging.

Key points discovered while scanning the codebase
- Solution hosts a server project that also serves the Blazor WebAssembly client: `src/MechanicShop.Api`.
- Blazor WebAssembly client lives in: `src/MechanicShop.Client`.
- Clean separation into layers: `Application`, `Domain`, `Infrastructure`, `Contracts`.
- Authentication uses JWT with endpoints under `identity` (`/identity/token/generate`, `/identity/token/refresh-token`).
- API exposes versioned controllers (example: `api/v1/invoices`) and Swagger/OpenAPI in development.
- Real-time updates with SignalR: hub at `/hubs/workorders`.
- PDF invoice generation uses `QuestPDF`.
- Observability: OpenTelemetry + Prometheus exporter; logging with Serilog (+ Seq sink).
- Tests: multiple test projects under `tests/` including integration, unit, and subcutaneous tests.
- .NET target: `net9.0`. C# language: 13.0.

Tech stack
- .NET 9, C# 13
- Blazor WebAssembly (hosted)
- ASP.NET Core Web API
- Entity Framework Core (SQL Server)
- MediatR-style handlers / CQRS patterns (Application layer)
- FluentValidation
- SignalR
- Serilog (+ Seq), OpenTelemetry
- QuestPDF for PDF generation
- Blazored.LocalStorage (client)
- Test projects use xUnit and Microsoft.AspNetCore.Mvc.Testing

Repository layout (important folders)
- `src/MechanicShop.Api` — API host, serves Blazor client and REST API controllers.
- `src/MechanicShop.Client` — Blazor WebAssembly client project.
- `src/MechanicShop.Application` — application services, commands/queries, DTOs.
- `src/MechanicShop.Infrastructure` — EF Core, Identity integration, data access.
- `src/MechanicShop.Domain` — domain entities and business logic.
- `src/MechanicShop.Contracts` — shared DTOs and component contracts used by client.
- `tests/*` — unit, integration and subcutaneous test projects.

Getting started (development)
Prerequisites
- .NET 9 SDK installed.
- Visual Studio (recommended) or `dotnet` CLI.
- SQL Server (local or container) for the app database if not using in-memory.

Run with Visual Studio
1. Open the solution in Visual Studio.
2. Set the startup project to `MechanicShop.Api`.
3. Start debugging or run without debugging (F5 / Ctrl+F5). The API project hosts the Blazor WebAssembly client and maps Razor components with `MapRazorComponents<App>()`.

Run with dotnet CLI
- Build:
  - `dotnet build`
- Run the server (which serves the client):
  - `dotnet run --project src/MechanicShop.Api/MechanicShop.Api.csproj`
- Tests:
  - `dotnet test`

Notes about development behavior
- In `Development` environment the API maps Swagger/OpenAPI and calls `InitialiseDatabaseAsync()` during startup to seed or apply migrations. Expect database initialization when launching in development.
- Swagger/OpenAPI is mapped in development; UI is available when running the API (see console output or visit `/swagger` or `/openapi/v1.json` depending on hosting).
- Blazor client is served by the API: the client `Program.cs` uses the host base address. Running the API is sufficient to run the client.

Authentication & useful endpoints
- Generate tokens:
  - POST `identity/token/generate` with credentials JSON — returns `TokenResponse` (access token + refresh token).
- Refresh token:
  - POST `identity/token/refresh-token` with `{ "refreshToken": "...", "expiredAccessToken": "..." }`.
- Invoice examples (requires Manager role/authorization):
  - POST `api/v1/invoices/workorders/{workOrderId}` — issue invoice for a work order.
  - GET `api/v1/invoices/{invoiceId}`
  - GET `api/v1/invoices/{invoiceId}/pdf` — downloads generated PDF.

Running tests
- Use Visual Studio __Test Explorer__ or:
  - `dotnet test tests/MechanicShop.Application.UnitTests`
  - `dotnet test tests/MechanicShop.Domain.UnitTests`
  - `dotnet test tests/MechanicShop.Api.IntegrationTests`
  - etc.

Development tips
- To debug client and server together, run `src/MechanicShop.Api` (it hosts the wasm app).
- The client stores tokens in local storage (Blazored.LocalStorage) and uses `BearerTokenHandler` to attach tokens to API requests.
- Real-time updates: the client uses `WorkOrderHubClient` to connect to `/hubs/workorders`.
- Look into `src/MechanicShop.Application/Features/Identity/Queries` for token generation and refresh handlers.

Configuration
- App settings (connection strings, JWT signing keys, observability) are provided via `appsettings.json` / environment variables. Inspect `src/MechanicShop.Api` configuration usage for the required keys.
- Logging and Seq sink are configured via Serilog in the host builder.

Contributing
- Follow repository coding conventions (layered architecture).
- Add tests for new features (unit + integration where applicable).
- Ensure migrations and database changes are included when modifying the model.

License
- this project belongs to AbdelhaliemAdham.


- Add quick-start scripts (PowerShell/bash) to run API + tests.
- Extract and include exact `appsettings.json` keys required (I can scan for configuration keys next).

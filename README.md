# MvcBase (.NET port)

ASP.NET Core MVC (.NET 9) port of [Roberto-Celano/MVCbase](https://github.com/Roberto-Celano/MVCbase),
a small PHP MVC teaching skeleton. Same pages and roles, rebuilt on the .NET stack with tests.

![.NET 9](https://img.shields.io/badge/.NET-9-512bd4) ![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core-MVC-512bd4) ![EF Core](https://img.shields.io/badge/EF_Core-SQLite-003b57) ![warnings](https://img.shields.io/badge/warnings-treated_as_errors-brightgreen) ![nullable](https://img.shields.io/badge/nullable-enabled-brightgreen)

## How a request flows

```mermaid
flowchart LR
  B([Browser]) --> R[Routing]
  R --> H[HomeController<br/>/]
  R --> U[UserController<br/>login, register, profile, logout]
  R --> A[AdminController<br/>dashboard]
  R --> E[ErrorController<br/>/error/404, /error/500]
  U --> S[IAuthService<br/>CookieAuthService]
  S --> DB[(AppDbContext<br/>EF Core, SQLite)]
  A -. "policy: Admin role claim" .-> P{{Authorization}}
  U -. "[Authorize] on profile, logout" .-> P
  H & U & A & E --> V[Razor views<br/>_Layout, _Notifications]
```

## What maps to what

| PHP skeleton | This port |
| --- | --- |
| Front controller and route table | ASP.NET Core routing, attribute routes on `ErrorController` |
| Session login checks | Cookie authentication (`CookieAuthService`) and `[Authorize]` |
| Admin check in the controller | A named policy, `PolicyNames.Admin`, requiring the `Admin` role claim |
| Hand-written SQL | EF Core with a migration (`InitialCreate`) and `DbInitializer` |
| PHP templates | Razor views with a shared layout and a notifications partial |
| Password hashing | ASP.NET Core Identity's password hasher, covered by tests |

<details>
<summary><b>Project layout</b></summary>

| Path | What it is |
| --- | --- |
| `src/MvcBase.Web/Controllers/` | Home, User, Admin, Error |
| `src/MvcBase.Web/Services/` | `IAuthService` and its cookie implementation |
| `src/MvcBase.Web/Data/` | `AppDbContext`, seeding |
| `src/MvcBase.Web/Models/` | `User`, `UserRole`, view models for login, register, profile |
| `src/MvcBase.Web/Views/` | Razor views |
| `tests/MvcBase.Tests/` | Auth service and password hasher tests |
| `Directory.Build.props` | .NET 9, nullable on, warnings treated as errors |

</details>

## Run locally

```bash
dotnet restore
dotnet ef database update --project src/MvcBase.Web
dotnet run --project src/MvcBase.Web
```

In Development the database is `mvcbase.dev.db`; elsewhere set `ConnectionStrings:DefaultConnection`.

Optional: seed an admin account before first run:

```bash
dotnet user-secrets set "Seed:AdminEmail" "admin@example.com" --project src/MvcBase.Web
dotnet user-secrets set "Seed:AdminPassword" "<choose-a-password>" --project src/MvcBase.Web
```

## Verify

```bash
dotnet build
dotnet format --verify-no-changes
dotnet test
```

## Scope notes

`config/routes.php` in the original repo referenced `BlogController` and `PageController`
routes that were never implemented in the source, so they are intentionally not ported.

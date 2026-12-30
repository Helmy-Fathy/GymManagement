# Gym Management System

A web application for running a gym, built with ASP.NET Core MVC on .NET 9.

## Features

- Members and their health records, with photo upload
- Trainers, plans and memberships
- Session scheduling, booking and attendance
- Analytics dashboard
- Login and role-based access (SuperAdmin, Admin) with ASP.NET Core Identity

## Tech Stack

ASP.NET Core MVC, C#, Entity Framework Core, SQL Server, ASP.NET Core Identity, AutoMapper

## Architecture

| Project | Responsibility |
|---|---|
| `GymManagement` (PL) | Controllers and Razor views |
| `GymManagement.BLL` | Services, view models, mapping |
| `GymManagement.DAL` | Entities, DbContext, repositories, Unit of Work, seeding |

## Getting Started

Requirements: .NET 9 SDK and SQL Server.

1. Check the connection string in `GymManagement/appsettings.Development.json`.
2. Set the password for the seeded admin accounts (at least 6 characters, with upper case, lower case, a digit and a symbol):

```bash
cd GymManagement
dotnet user-secrets set "SeedAdmin:Password" "<your password>"
```

3. Run the app. Migrations and seed data are applied on startup.

```bash
dotnet run --launch-profile https
```

4. Open `https://localhost:7080` and sign in with a seeded account (see `IdentityDataSeeding.cs`).

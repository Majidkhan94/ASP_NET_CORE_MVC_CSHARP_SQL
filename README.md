# ASP.NET Core MVC | C# | SQL

A collection of projects and practice exercises completed during my **6-month ASP.NET Core MVC certification**, covering C# fundamentals, Object-Oriented Programming, database integration, CRUD operations, authentication, and API development.

📄 **Certification:** [View Certificate (PDF)](./EWX_Certificate.pdf)

## Tech Stack

- **Language:** C#
- **Framework:** ASP.NET Core MVC
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQL Server, Entity Framework Core

## What I Learned

### C# Fundamentals
- Arrays, For, While, Do-While, Foreach loops
- Switch statements (Add, Sub, Mul, Div operations)
- Nested loops
- Calculator application
- Age verification logic

### Object-Oriented Programming
- Student details through Classes
- Student details through Static members
- Student details through Abstract classes
- Student details through Interfaces

### CRUD & Database Operations
- CRUD (auto-generated and manually built)
- CRUD for Products
- Student details saved directly to database
- Student details saved using Repository pattern
- Stored Procedures with CRUD operations
- Table data display using For-loop and methods

### Authentication
- Login & Signup system with session expiry handling

### API Development
- Customer Details (Repository + APIs)
- Student Details through APIs

### Projects
- **Blog Website** — A functional blog platform built with ASP.NET Core MVC
- **E-commerce** — An e-commerce application with product and order management
- **Shop Management System** — Includes a full SQL database (`Shop Management System.sql`) for inventory and shop management

## How to Run

Each folder is an independent project. To run any of them:

1. Open the project folder in Visual Studio
2. Update the connection string in `appsettings.json` to point to your local SQL Server instance
3. Run Entity Framework migrations (if applicable):
   ```bash
   dotnet ef database update
   ```
4. Run the project:
   ```bash
   dotnet run
   ```

## Purpose

This repository documents my journey through a 6-month ASP.NET Core MVC certification — starting from core C# fundamentals and OOP concepts, progressing through database integration and CRUD operations, and culminating in authentication and API-driven applications.

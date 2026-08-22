# Customer Management API | ASP.NET Core MVC

A full-stack customer management application built with **ASP.NET Core**, featuring a RESTful Web API for backend operations and an MVC-based frontend that consumes the API via `HttpClient`. The project follows a clean layered architecture: Model → DBContext → Repository → API → Controller.

## 🚀 Features
- Full **CRUD operations** (Create, Read, Update, Delete) for customer records
- **RESTful Web API** (`CustAPISController`) exposing customer data endpoints
- **MVC Controller** (`CustomerController`) consuming the API using `HttpClient` for a complete end-to-end flow
- **Repository Pattern** for clean separation between business logic and data access
- **Entity Framework Core** for database operations and migrations
- JSON-based data exchange between MVC frontend and Web API backend

## 🛠️ Tech Stack
| Category | Technology |
|---|---|
| Language | C# |
| Framework | ASP.NET Core MVC & Web API |
| Database | SQL Server |
| ORM | Entity Framework Core |
| Architecture | Repository Pattern |
| Data Transfer | HttpClient, JSON (Newtonsoft.Json) |

## 📁 Project Structure
- **CustomerDetail(Repo+APIS)/**
  - **1.Model** → Customer entity/data model
  - **2.DBContext** → Database context configuration (EF Core)
  - **3.Repository** → Data access layer implementing Repository Pattern
  - **4.APIS** → CustAPISController - RESTful API endpoints
  - **5.Controllers** → CustomerController - MVC controller consuming the API
  - **Migrations** → EF Core database migration files
  - **CustomerDetail(Repo+APIS).csproj**

## 📌 API Endpoints
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/CustAPIS` | Get all customers |
| GET | `/api/CustAPIS/{id}` | Get a customer by ID |
| POST | `/api/CustAPIS` | Create a new customer |
| PUT | `/api/CustAPIS/{id}` | Update an existing customer |
| DELETE | `/api/CustAPIS/{id}` | Delete a customer |

## ⚙️ How to Run
1. Clone the repository and open the project folder in **Visual Studio**
2. Update the connection string in `appsettings.json` to point to your local SQL Server instance
3. Apply database migrations using: dotnet ef database update
4. Run the project using: dotnet run
5. Update the `APIURL` in `CustomerController.cs` if your API runs on a different port
6. Access the MVC views through the browser to perform CRUD operations, which internally call the Web API

## 🎯 Purpose
This project demonstrates how to build a decoupled architecture within ASP.NET Core, where an MVC frontend communicates with a separate Web API layer using `HttpClient` — reflecting real-world patterns used in production applications where frontend and backend are often separated.

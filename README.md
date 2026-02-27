📌 Company Management System
📖 Overview

This project is a Company Management System built using ASP.NET Core MVC following a layered architecture approach.
The system is designed to manage company data efficiently with clean separation of concerns.

🏗️ Architecture

The project is structured into three main layers:

🔹 BLL (Business Logic Layer)

Contains business logic and application rules

Includes:

Services

DTOs

Mapping Profiles

Factories

🔹 DAL (Data Access Layer)

Responsible for database operations

Includes:

Models

Repositories

Data (DbContext)

🔹 PL (Presentation Layer)

Handles UI and user interaction

Built using ASP.NET Core MVC

Includes:

Controllers

Views

ViewModels

Static files (wwwroot)

🚀 Features

Manage company data (Add, Update, Delete, View)

Clean separation between layers

Reusable services and repositories

Data transfer using DTOs

Mapping using AutoMapper

MVC design pattern

🛠️ Technologies Used

ASP.NET Core MVC

Entity Framework Core

SQL Server

AutoMapper

LINQ

⚙️ How to Run

Clone the repository

git clone https://github.com/your-username/company-system.git

Open the solution in Visual Studio

Update connection string in:

appsettings.json

Apply migrations:

Update-Database

Run the project

📌 Design Patterns Used

Repository Pattern

Dependency Injection

MVC Pattern

Layered Architecture

👩‍💻 Author

Aya Raafat

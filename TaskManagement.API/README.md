# Task Management API

This is a **Task Management Web API** built with **.NET 9** and **Entity Framework Core** with **MySQL**. It supports JWT authentication, user-specific task operations, and CRUD functionality.

---

## **Table of Contents**

* [Features](#features)
* [Prerequisites](#prerequisites)
* [Setup & Installation](#setup--installation)
* [Database Migration](#database-migration)
* [Running the Application](#running-the-application)
* [API Endpoints](#api-endpoints)
* [Authentication](#authentication)
* [Notes](#notes)

---

## **Features**

* JWT-based authentication
* User-specific task CRUD operations (Create, Read, Update, Delete)
* Task filtering by status
* Task validation: title, description, due date, status
* CORS support for Angular frontend

---

## **Prerequisites**

* [.NET 9 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* [MySQL Server](https://dev.mysql.com/downloads/mysql/)
* [Visual Studio 2026 / VS Code](https://code.visualstudio.com/)
* Node.js + Angular frontend (optional, for testing API integration)

---

## **Setup & Installation**

1. Download the zip file:

 TaskManagement.API

2. Install required NuGet packages:

```bash
dotnet restore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Pomelo.EntityFrameworkCore.MySql
```

3. Configure **connection string** in `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "server=localhost;user=root;password=yourpassword;database=TaskManagementDb"
},
"Jwt": {
  "Key": "your-secret-key",
  "Issuer": "YourApp",
  "Audience": "YourAppUsers"
}
```

---

## **Database Migration**

1. Install EF Core CLI tool globally if not installed:

```powershell
dotnet tool install --global dotnet-ef
```

2. Add initial migration:

```powershell
dotnet ef migrations add InitialCreate
```

3. Update database:

```powershell
dotnet ef database update
```

This will create the database and tables according to `AppDbContext` and `TaskItem` model.

---

## **Running the Application**

1. Run the API:

```powershell
dotnet run
```

2. The API will be available at:

```
http://localhost:5165
```

3. Swagger UI is available at:

```
http://localhost:5165/swagger
```

---

## **API Endpoints**

### **Authentication**

* `POST /api/auth/login`
  Request Body:

  ```json
  {
    "username": "admin",
    "password": "password"
  }
  ```

  Response:

  ```json
  {
    "token": "<JWT_TOKEN>"
  }
  ```

### **Tasks** (Require JWT Token)

* `GET /api/tasks` → Get all tasks for the logged-in user
* `GET /api/tasks/{id}` → Get a single task (only if it belongs to user)
* `POST /api/tasks` → Create a new task
* `PUT /api/tasks/{id}` → Update a task (only if it belongs to user)
* `DELETE /api/tasks/{id}` → Delete a task (only if it belongs to user)

**Task Model:**

```json
{
  "id": 0,
  "title": "Workout",
  "description": "Attend gym session",
  "dueDate": "2025-12-04T07:00:00",
  "status": "Completed",
  "userId": 1
}
```

---

## **Authentication**

* JWT token is required in the `Authorization` header for all task endpoints:

```
Authorization: Bearer <JWT_TOKEN>
```

* UserId is automatically extracted from the JWT; frontend should not send it manually.

---

## **Notes**

* CORS policy is configured for Angular frontend (`http://localhost:4200`)
* Ensure `DueDate` is a **future date** for validation
* Task operations are **user-specific**; users cannot access others’ tasks
* Swagger UI can be used for testing endpoints

---

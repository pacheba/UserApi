# 📊 User API (CRUD) - C# .NET 6

A simple REST API built with **C#** and **.NET 6** to manage users.  
This project demonstrates how to implement a CRUD (Create, Read, Update, Delete) using **ASP.NET Core Web API**.

---

## 🚀 Tech Stack
- C#
- .NET 6
- ASP.NET Core Web API
- Swagger (API documentation)

---

## ⚙️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/pacheba/UserApi.git
cd UserApi
```
### 2. Restore dependencies
```bash
dotnet restore
```
### 3. Run the project
```bash
dotnet run
```
### 4. Access Swagger UI
```bash
https://localhost:7278/swagger
```

---

## 📌 API Endpoints

# Get all users

```bash
GET /api/users
```

### Get user by ID

```bash
GET /api/users/{id}
```

### Create new user

```bash
POST /api/users
```

Example body:

```json
{
  "name": "Pacheba",
  "email": "pacheba@gmail.com"
}
```

### Update user

```bash
PUT /api/users/{id}
```
### Delete User
```bash
DELETE /api/users/{id}
```

## 📸 Example Response
```json
{
  "id": 3,
  "name": "Pacheba",
  "email": "pacheba@gmail.com"
}
```

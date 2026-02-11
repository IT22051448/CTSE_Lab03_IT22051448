# Product Service (CTSE Lab 03 Assignment)

This project is a simple Spring Boot RESTful microservice created for **CTSE Lab 03 Assignment**.

It provides CRUD REST APIs for managing `Product` data and uses:

- Spring Web (REST APIs)
- Spring Data JPA
- H2 In-Memory Database
- Springdoc OpenAPI (Swagger UI)

---

## Features

- Create a Product (POST)
- View all Products (GET)
- View Product by ID (GET)
- Delete Product by ID (DELETE)
- H2 Console enabled for in-memory database access
- Swagger UI enabled for API testing/documentation

---

## Tech Stack

- Java 21
- Spring Boot
- Maven
- H2 Database
- Springdoc OpenAPI UI

---

## How to Run (VS Code / PowerShell)

> Note: If Maven Wrapper gives Temp folder permission issues, use the TEMP/TMP commands below.

### 1) Open terminal in project root

### 2) (Recommended) Set TEMP folder (Windows PowerShell)

```powershell
mkdir D:\temp -Force
$env:TEMP="D:\temp"
$env:TMP="D:\temp"
```

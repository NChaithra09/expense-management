# Expense Management API

A REST API for managing users and their expenses, built with **Java 21**, **Spring Boot**,
**Spring Data JPA** and **PostgreSQL**. Expenses move through an approval workflow
(`PENDING → APPROVED / REJECTED`).

## Features

- Create and list users, each with a role
- Full CRUD for expenses (create, view, list, update, delete)
- Expense status workflow: `PENDING`, `APPROVED`, `REJECTED`
- Request validation with Bean Validation (`spring-boot-starter-validation`)
- Clean layering: Controller → Service → Repository, with separate request/response DTOs
- Centralized error handling with a global exception handler (e.g. user or expense not found)

## Tech stack

- Java 21, Spring Boot (Web MVC, Data JPA, Validation, Security)
- PostgreSQL + Hibernate
- Lombok
- Maven

## API

| Method | Endpoint              | Description         |
|--------|-----------------------|---------------------|
| POST   | `/api/users`          | Create a user       |
| GET    | `/api/users`          | List users          |
| GET    | `/api/users/{id}`     | Get a user          |
| POST   | `/api/expenses`       | Create an expense   |
| GET    | `/api/expenses`       | List expenses       |
| GET    | `/api/expenses/{id}`  | Get an expense      |
| PUT    | `/api/expenses/{id}`  | Update an expense   |
| DELETE | `/api/expenses/{id}`  | Delete an expense   |

## Run locally

1. Create a PostgreSQL database named `expense_management`.
2. Copy `src/main/resources/application.properties.example` to `application.properties` and set your database password.
3. Start the app:

```bash
./mvnw spring-boot:run
```

The API runs at http://localhost:8080.

> Note: Spring Security is included, and all endpoints are currently open (`permitAll`) for local development.

## Author

**N Chaithra** · [LinkedIn](https://linkedin.com/in/nchaithra03) · [GitHub](https://github.com/NChaithra09)

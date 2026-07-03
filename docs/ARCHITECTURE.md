# ARCHITECTURE.md

# Video Vintage Center API - Architecture

## Overview

Video Vintage Center API is a RESTful backend application developed using Python and FastAPI.

The purpose of this project is to provide secure user authentication and user management while following modern software engineering practices.

The architecture follows a layered design to separate concerns and improve maintainability, scalability, and testability.

---

# Technology Stack

| Layer                 | Technology        |
| --------------------- | ----------------- |
| Language              | Python 3.13+      |
| Framework             | FastAPI           |
| Database              | PostgreSQL        |
| ORM                   | SQLAlchemy        |
| Database Migrations   | Alembic           |
| Authentication        | JWT               |
| Password Hashing      | Argon2            |
| Testing               | Pytest            |
| Documentation         | Swagger / OpenAPI |
| Environment Variables | python-dotenv     |

---

# High-Level Architecture

```text
                Client

                   │

          HTTP Request (JSON)

                   │

            FastAPI Controllers

                   │

              Service Layer

                   │

            Repository Layer

                   │

              SQLAlchemy ORM

                   │

              PostgreSQL
```

Each layer has a single responsibility.

---

# Project Structure

```text
movies-center-api/

│

├── app/

│   ├── api/
│   │      auth.py
│   │      users.py
│   │
│   ├── core/
│   │      config.py
│   │      security.py
│   │      dependencies.py
│   │
│   ├── database/
│   │      database.py
│   │
│   ├── models/
│   │      user.py
│   │
│   ├── repositories/
│   │      user_repository.py
│   │
│   ├── schemas/
│   │      user_schema.py
│   │      auth_schema.py
│   │
│   ├── services/
│   │      auth_service.py
│   │      user_service.py
│   │
│   └── main.py

│

├── tests/
│   ├── api/
│   ├── integration/
│   └── unit/

│

├── docs/
│      README.md
│      ARCHITECTURE.md
│      BDD_ACCEPTANCE_CRITERIA.md

│

├── alembic/

├── requirements.txt

├── .env

└── .gitignore
```

---

# Responsibilities

## API Layer

Responsible for:

* Receiving HTTP requests
* Returning HTTP responses
* Input validation
* Calling the service layer

Example

```
POST /api/auth/register
```

---

## Service Layer

Responsible for:

* Business rules
* Password hashing
* JWT generation
* User validation
* Calling repositories

The service layer should never execute SQL directly.

---

## Repository Layer

Responsible for:

* CRUD operations
* Database queries
* ORM interaction

Repositories isolate SQLAlchemy from the rest of the application.

---

## Database Layer

Responsible for storing persistent information.

Tables

```
users
```

Future

```
movies

reviews

favorites
```

---

# Authentication Flow

## User Registration

```
Client

↓

POST /auth/register

↓

Validate request

↓

Validate email uniqueness

↓

Hash password using Argon2

↓

Save user

↓

Return HTTP 201
```

---

## User Login

```
Client

↓

POST /auth/login

↓

Find user

↓

Verify password

↓

Generate JWT Access Token

↓

Generate Refresh Token

↓

Return Tokens
```

---

# Authorization

Protected endpoints require

```
Authorization: Bearer <access_token>
```

Flow

```
Receive Token

↓

Validate Signature

↓

Validate Expiration

↓

Load User

↓

Allow Access
```

---

# User Table

```
users

id

username

email

password_hash

created_at

updated_at
```

Passwords are never stored in plain text.

---

# API Endpoints

Authentication

```
POST /api/auth/register

POST /api/auth/login
```

Users

```
GET /api/users

GET /api/users/{id}

GET /api/users/me
```

---

# Error Handling

The API returns consistent error responses.

Example

```json
{
    "error": true,
    "message": "User not found"
}
```

Example

```json
{
    "error": true,
    "message": "Invalid credentials"
}
```

---

# HTTP Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 409  | Conflict              |
| 500  | Internal Server Error |

---

# Testing Strategy

The project contains three testing levels.

## Unit Tests

Test business logic.

Examples

* Password hashing
* JWT generation
* User validation

---

## Integration Tests

Test communication between services and PostgreSQL.

Examples

* Create user
* Login
* Query database

---

## API Tests

Test REST endpoints.

Examples

```
POST /auth/register

POST /auth/login

GET /users

GET /users/me
```

---

# Security

The application follows OWASP recommendations.

Implemented

* Argon2 password hashing
* JWT authentication
* Environment variables
* PostgreSQL parameterized queries
* SQLAlchemy ORM
* Input validation
* Password never returned in responses

Future improvements

* Rate limiting
* Refresh token rotation
* MFA
* Email verification
* Audit logs

---

# Future Modules

Version 2

```
Movies
```

Version 3

```
Favorites
```

Version 4

```
Reviews
```

Version 5

```
Admin Dashboard
```

---

# Development Roadmap

## Phase 1

✅ User Registration

✅ User Login

✅ JWT Authentication

✅ PostgreSQL

---

## Phase 2

Users CRUD

---

## Phase 3

Movies CRUD

---

## Phase 4

Favorites

---

## Phase 5

Reviews

---

## Phase 6

Docker

GitHub Actions

CI/CD

Deployment

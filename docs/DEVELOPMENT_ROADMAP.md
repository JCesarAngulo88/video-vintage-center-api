# DEVELOPMENT_ROADMAP.md

# Video Vintage Center API - Development Roadmap

## Project Goal

Develop a production-inspired RESTful API using modern Python technologies and best practices.

The project emphasizes:

* Clean Architecture
* REST API Design
* Authentication & Authorization
* Database Design
* Automated Testing
* Documentation
* CI/CD
* Secure Development

---

# Technology Stack

| Layer             | Technology        |
| ----------------- | ----------------- |
| Language          | Python 3.13+      |
| Framework         | FastAPI           |
| Database          | PostgreSQL        |
| ORM               | SQLAlchemy        |
| Migrations        | Alembic           |
| Authentication    | JWT               |
| Password Hashing  | Argon2            |
| Testing           | Pytest            |
| API Documentation | OpenAPI / Swagger |
| CI/CD             | GitHub Actions    |
| Containerization  | Docker (Future)   |

---

# Phase 0 — Project Planning

## Objectives

* Define project scope.
* Design the API.
* Design the database.
* Establish architecture.
* Prepare development roadmap.

### Deliverables

* README.md
* ARCHITECTURE.md
* API_DESIGN.md
* DATABASE_SCHEMA.md
* BDD_ACCEPTANCE_CRITERIA.md
* DEVELOPMENT_ROADMAP.md

### Definition of Done

* All documentation completed and reviewed.
* API endpoints approved.
* Database schema finalized.

Status

✅ Completed

---

# Phase 1 — Project Setup

## Objectives

Create the project foundation.

### Tasks

* Create Git repository.
* Configure virtual environment.
* Install dependencies.
* Configure FastAPI.
* Configure PostgreSQL.
* Configure SQLAlchemy.
* Configure Alembic.
* Configure environment variables.
* Configure logging.

### Deliverables

```text
movies-center-api/

app/

tests/

docs/

.env

.gitignore

requirements.txt

main.py
```

### Acceptance Criteria

* FastAPI starts successfully.
* PostgreSQL connection established.
* Alembic configured.
* Swagger UI available.
* Project committed to GitHub.

### Definition of Done

* Application starts without errors.
* Database connection verified.

Status

⬜ Pending

---

# Phase 2 — Database

## Objectives

Implement the database schema.

### Tasks

* Create User model.
* Configure SQLAlchemy models.
* Generate first Alembic migration.
* Create users table.
* Validate constraints.

### Deliverables

* User model
* Database migration
* PostgreSQL schema

### Acceptance Criteria

* users table exists.
* Email uniqueness enforced.
* Password hash column created.
* Timestamps generated automatically.

### Definition of Done

* Migration executes successfully.
* Data can be inserted and queried.

Status

⬜ Pending

---

# Phase 3 — Authentication

## Objectives

Implement secure authentication.

### Features

* User registration
* User login
* JWT Access Token
* Refresh Token

### Tasks

* Hash passwords using Argon2.
* Validate email uniqueness.
* Verify credentials.
* Generate JWT tokens.

### Endpoints

```http
POST /api/auth/register

POST /api/auth/login
```

### Acceptance Criteria

* User registers successfully.
* Duplicate email rejected.
* Login returns JWT tokens.
* Invalid credentials return HTTP 401.
* Passwords never stored in plain text.

### Definition of Done

* Authentication flow operational.
* Swagger documentation updated.

Status

⬜ Pending

---

# Phase 4 — User Module

## Objectives

Develop protected user endpoints.

### Endpoints

```http
GET /api/users

GET /api/users/{id}

GET /api/users/me
```

### Tasks

* JWT authentication dependency.
* User repository.
* User service.
* Protected endpoints.

### Acceptance Criteria

* JWT required.
* User profile returned correctly.
* Unauthorized requests rejected.

### Definition of Done

* Protected endpoints operational.

Status

⬜ Pending

---

# Phase 5 — Automated Testing

## Objectives

Create a comprehensive automated test suite.

### Testing Levels

* Unit Tests
* Integration Tests
* API Tests

### Coverage

Authentication

* Register
* Login
* Invalid Login

Users

* Get Users
* Get User by ID
* Get Current User

### Acceptance Criteria

* All tests passing.
* No critical defects.
* API coverage documented.

### Definition of Done

* Test suite green.
* Coverage report generated.

Status

⬜ Pending

---

# Phase 6 — Documentation

## Objectives

Finalize project documentation.

### Tasks

* Update README.
* Improve Swagger descriptions.
* Add examples.
* Add installation guide.

### Acceptance Criteria

* New developer can run the project using only the documentation.

### Definition of Done

* Documentation complete.

Status

⬜ Pending

---

# Phase 7 — CI/CD

## Objectives

Automate project validation.

### Tasks

* Configure GitHub Actions.
* Run linting.
* Execute automated tests.
* Validate pull requests.

### Acceptance Criteria

Every push triggers:

* Build
* Tests
* Lint

### Definition of Done

* CI pipeline passing.

Status

⬜ Pending

---

# Phase 8 — Future Features

## Movies Module

Endpoints

```http
GET /api/movies

POST /api/movies

PUT /api/movies/{id}

DELETE /api/movies/{id}
```

---

## Favorites

```http
GET /api/favorites

POST /api/favorites/{movie_id}

DELETE /api/favorites/{movie_id}
```

---

## Reviews

```http
GET /api/movies/{movie_id}/reviews

POST /api/movies/{movie_id}/reviews
```

---

## Roles

* USER
* ADMIN
* MODERATOR

---

## Audit Logs

* Login history
* User activity
* API requests

---

## Docker

Containerize the application.

---

## Deployment

Deploy to a cloud provider.

---

# Git Workflow

## Main Branch

```text
main
```

Stable production-ready code.

## Feature Branches

Examples

```text
feature/project-setup

feature/database

feature/authentication

feature/users

feature/testing

feature/documentation
```

Each feature branch should:

* Focus on a single feature.
* Include tests.
* Update documentation if necessary.
* Be merged through a Pull Request.

---

# Coding Standards

* Follow PEP 8.
* Use type hints.
* Write docstrings for public functions.
* Keep functions focused on a single responsibility.
* Use dependency injection where appropriate.
* Validate inputs with Pydantic.
* Handle exceptions consistently.
* Write tests for new functionality.

---

# Definition of Project Completion

The project is considered Version 1.0 complete when:

* User registration implemented.
* User login implemented.
* JWT authentication operational.
* Protected user endpoints implemented.
* PostgreSQL database integrated.
* Automated tests passing.
* Documentation completed.
* CI/CD pipeline passing.
* Project published on GitHub.

# CHANGELOG.md

# Changelog

All notable changes to the **Movies Center API** project will be documented in this file.

The format is inspired by the *Keep a Changelog* specification and follows Semantic Versioning (SemVer).

---

## Versioning

This project follows Semantic Versioning:

```text
MAJOR.MINOR.PATCH

Example:

1.0.0
│ │ └── Bug fixes
│ └──── New features
└────── Breaking changes
```

---

## [Unreleased]

### Planned

#### Authentication

* User Registration
* User Login
* JWT Authentication
* Refresh Token

#### User Management

* Get all users
* Get user by ID
* Get authenticated user

#### Testing

* Unit Tests
* Integration Tests
* API Tests

#### Documentation

* Swagger improvements
* Installation guide
* API examples

---

# [1.0.0] - Initial Release

Release Date: TBD

## Added

### Documentation

* README.md
* ARCHITECTURE.md
* API_DESIGN.md
* DATABASE_SCHEMA.md
* DEVELOPMENT_ROADMAP.md
* BDD_ACCEPTANCE_CRITERIA.md
* CHANGELOG.md

### Project Planning

* Defined project architecture.
* Designed REST API endpoints.
* Designed PostgreSQL schema.
* Defined authentication strategy.
* Established development roadmap.
* Defined coding standards.
* Planned testing strategy.

---

# [1.1.0] - Authentication Module

Release Date: TBD

## Added

* User registration endpoint.
* User login endpoint.
* Argon2 password hashing.
* JWT access token generation.
* JWT refresh token generation.

## Security

* Password hashing using Argon2.
* Passwords never stored in plain text.
* Protected authentication endpoints.

---

# [1.2.0] - User Module

Release Date: TBD

## Added

* Get all users endpoint.
* Get user by ID endpoint.
* Get current authenticated user endpoint.

## Improved

* JWT authorization middleware.
* Request validation.

---

# [1.3.0] - Testing

Release Date: TBD

## Added

### Unit Tests

* Authentication tests.
* Password hashing tests.
* JWT generation tests.

### Integration Tests

* PostgreSQL integration.
* Repository testing.

### API Tests

* Register endpoint.
* Login endpoint.
* Users endpoints.

---

# [1.4.0] - CI/CD

Release Date: TBD

## Added

* GitHub Actions workflow.
* Automated testing.
* Linting.
* Pull Request validation.

---

# [2.0.0] - Movies Module

Release Date: TBD

## Added

* Movies CRUD.
* Movie search.
* Movie details.
* Movie categories.

---

# [2.1.0] - Favorites

Release Date: TBD

## Added

* Add favorite movie.
* Remove favorite movie.
* Get favorite movies.

---

# [2.2.0] - Reviews

Release Date: TBD

## Added

* Create review.
* Update review.
* Delete review.
* Get movie reviews.

---

# [3.0.0] - Administration

Release Date: TBD

## Added

* User roles.
* Administrator dashboard.
* Role-based authorization.
* Audit logging.

---

# [4.0.0] - Production

Release Date: TBD

## Added

* Docker support.
* Docker Compose.
* Production configuration.
* Deployment scripts.

## Improved

* Performance optimization.
* Logging.
* Monitoring.

---

# Change Categories

The following categories are used throughout this changelog.

| Category      | Description                       |
| ------------- | --------------------------------- |
| Added         | New features                      |
| Changed       | Changes to existing functionality |
| Deprecated    | Features planned for removal      |
| Removed       | Removed functionality             |
| Fixed         | Bug fixes                         |
| Security      | Security improvements             |
| Documentation | Documentation updates             |
| Performance   | Performance improvements          |
| Testing       | New or updated tests              |

---

# Project Timeline

| Version | Status                   |
| ------- | ------------------------ |
| 1.0.0   | Planning & Documentation |
| 1.1.0   | Authentication           |
| 1.2.0   | User Management          |
| 1.3.0   | Testing                  |
| 1.4.0   | CI/CD                    |
| 2.0.0   | Movies                   |
| 2.1.0   | Favorites                |
| 2.2.0   | Reviews                  |
| 3.0.0   | Administration           |
| 4.0.0   | Production Ready         |

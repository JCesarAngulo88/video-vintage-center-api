# API_DESIGN.md

# Video Vintage Center API - API Design Specification

## Version

Current Version: **v1.0**

Base URL

```text
http://localhost:8000/api
```

Content-Type

```http
Content-Type: application/json
```

Authentication

Protected endpoints require a JWT access token.

```http
Authorization: Bearer <access_token>
```

---

# Authentication

## Register User

Creates a new user account.

### Endpoint

```http
POST /api/auth/register
```

### Request Body

```json
{
    "username": "julio",
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

### Validation Rules

| Field    | Required | Validation            |
| -------- | -------- | --------------------- |
| username | Yes      | 3-50 characters       |
| email    | Yes      | Valid email format    |
| password | Yes      | Minimum 12 characters |

---

### Success Response

Status Code

```http
201 Created
```

Response

```json
{
    "id": 1,
    "username": "julio",
    "email": "julio@example.com",
    "created_at": "2026-01-10T15:20:00Z"
}
```

---

### Error Responses

Duplicate Email

```http
409 Conflict
```

```json
{
    "error": true,
    "message": "Email already exists"
}
```

Invalid Request

```http
400 Bad Request
```

```json
{
    "error": true,
    "message": "Invalid request data"
}
```

---

# Login

Authenticates an existing user.

### Endpoint

```http
POST /api/auth/login
```

### Request

```json
{
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

---

### Success Response

```http
200 OK
```

```json
{
    "access_token": "<jwt_access_token>",
    "refresh_token": "<jwt_refresh_token>",
    "token_type": "Bearer",
    "expires_in": 900
}
```

---

### Error Response

```http
401 Unauthorized
```

```json
{
    "error": true,
    "message": "Invalid email or password"
}
```

---

# Users

## Get All Users

Returns every registered user.

### Endpoint

```http
GET /api/users
```

Authentication

Required

---

### Headers

```http
Authorization: Bearer <access_token>
```

---

### Success Response

```http
200 OK
```

```json
[
    {
        "id": 1,
        "username": "julio",
        "email": "julio@example.com"
    },
    {
        "id": 2,
        "username": "john",
        "email": "john@example.com"
    }
]
```

---

## Get User By Id

### Endpoint

```http
GET /api/users/{id}
```

Authentication

Required

---

### Path Parameter

| Name | Type    |
| ---- | ------- |
| id   | Integer |

---

### Success Response

```json
{
    "id": 1,
    "username": "julio",
    "email": "julio@example.com"
}
```

---

### Error Response

```http
404 Not Found
```

```json
{
    "error": true,
    "message": "User not found"
}
```

---

## Get Current User

Returns information about the authenticated user.

### Endpoint

```http
GET /api/users/me
```

Authentication

Required

---

### Success Response

```json
{
    "id": 1,
    "username": "julio",
    "email": "julio@example.com"
}
```

---

# Authentication Matrix

| Endpoint            | Authentication Required |
| ------------------- | ----------------------- |
| POST /auth/register | No                      |
| POST /auth/login    | No                      |
| GET /users          | Yes                     |
| GET /users/{id}     | Yes                     |
| GET /users/me       | Yes                     |

---

# Request Headers

Public Endpoints

```http
Content-Type: application/json
```

Protected Endpoints

```http
Content-Type: application/json
Authorization: Bearer <access_token>
```

---

# Standard Error Format

Every API error follows the same structure.

```json
{
    "error": true,
    "message": "Human readable message"
}
```

Future versions may include:

```json
{
    "error": true,
    "code": "USER_NOT_FOUND",
    "message": "User not found",
    "details": []
}
```

---

# HTTP Status Codes

| Code | Description           |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 204  | No Content            |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 409  | Conflict              |
| 422  | Validation Error      |
| 500  | Internal Server Error |

---

# Security Requirements

* Passwords must never be stored in plain text.
* Passwords must be hashed using Argon2.
* Password hashes must never be returned in responses.
* JWT Access Tokens expire after 15 minutes.
* Refresh Tokens expire after 7 days.
* HTTPS is required in production.

---

# API Versioning

Current Version

```text
v1
```

Future versions

```text
/api/v2
/api/v3
```

---

# Future Endpoints

## Movies

```http
GET    /api/movies
GET    /api/movies/{id}

POST   /api/movies
PUT    /api/movies/{id}
DELETE /api/movies/{id}
```

---

## Favorites

```http
GET    /api/favorites

POST   /api/favorites/{movie_id}

DELETE /api/favorites/{movie_id}
```

---

## Reviews

```http
GET    /api/movies/{movie_id}/reviews

POST   /api/movies/{movie_id}/reviews

PUT    /api/reviews/{review_id}

DELETE /api/reviews/{review_id}
```

---

# Development Guidelines

* Follow RESTful API principles.
* Use nouns for endpoint names.
* Return appropriate HTTP status codes.
* Validate all incoming requests.
* Never expose sensitive information.
* Keep response formats consistent.
* Document every new endpoint before implementation.

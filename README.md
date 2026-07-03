# Video Vintage Center API

Video Vintage Center API is a RESTful web service built with Python that provides user authentication and user management capabilities.

This project was created as a learning and portfolio project to practice:

* REST API development
* Authentication and authorization
* PostgreSQL database integration
* JWT token management
* Password hashing
* Automated API testing
* BDD acceptance criteria

---

## Tech Stack

* Python 3.13+
* FastAPI
* PostgreSQL
* SQLAlchemy
* Alembic
* JWT Authentication
* Argon2 Password Hashing
* Pytest

---

## Features

### Authentication

* User Registration
* User Login
* JWT Access Token
* JWT Refresh Token

### User Management

* Get all users
* Get user by ID
* Get current user profile

---

## API Endpoints

### Authentication

| Method | Endpoint           | Description       |
| ------ | ------------------ | ----------------- |
| POST   | /api/auth/register | Register new user |
| POST   | /api/auth/login    | User login        |

### Users

| Method | Endpoint        | Description      |
| ------ | --------------- | ---------------- |
| GET    | /api/users      | Get all users    |
| GET    | /api/users/{id} | Get user by id   |
| GET    | /api/users/me   | Get current user |

---

## Request Examples

### Register User

POST /api/auth/register

```json
{
    "username": "julio",
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

Response

```json
{
    "id": 101,
    "username": "julio",
    "email": "julio@example.com"
}
```

---

### Login

POST /api/auth/login

```json
{
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

Response

```json
{
    "access_token": "jwt_access_token",
    "refresh_token": "jwt_refresh_token",
    "token_type": "Bearer"
}
```

---

## Security

The application follows modern security practices:

* Passwords are hashed using Argon2.
* Passwords are never stored in plain text.
* JWT Access Tokens are used for authorization.
* HTTPS should be enabled in production environments.
* Sensitive configuration is managed through environment variables.

---

## Project Structure

```text
movies-center-api/
│
├── app/
│   ├── api/
│   ├── core/
│   ├── database/
│   ├── models/
│   ├── schemas/
│   └── services/
│
├── tests/
│   ├── api/
│   └── integration/
│
├── docs/
│   └── BDD_ACCEPTANCE_CRITERIA.md
│
├── requirements.txt
├── .env
├── README.md
└── main.py
```

---

## Running the Project

Create virtual environment:

```bash
python -m venv .venv
```

Activate environment:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run application:

```bash
uvicorn main:app --reload
```

---

## Running Tests

```bash
pytest -v
```

---

## Future Improvements

* Movie catalog
* Movie reviews
* Favorite movies
* User roles
* Docker support
* CI/CD with GitHub Actions
* API rate limiting
* MFA authentication

---

## Author

Julio Angulo

QA Engineer | Python Automation | API Testing

## 🏗️ Future Dependencies (We'll Add Later)

As the project grows, we may introduce additional tools only when there's a real need:

Package	Purpose	When we'll add it
redis	Token blacklist, caching	Authentication improvements
celery	Background jobs	Sending emails, long-running tasks
flower	Celery monitoring	After Celery
pytest-asyncio	Async testing	If we move to async endpoints
locust	Performance/load testing	Performance testing phase
bandit	Security scanning	Security phase
detect-secrets	Secret detection	CI/CD phase


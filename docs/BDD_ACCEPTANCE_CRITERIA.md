# BDD Acceptance Criteria

## Feature: User Registration

### Scenario: Register a new user successfully

Given the user wants to register a new account

And the endpoint `/api/auth/register` is available

When the user sends a POST request with:

```json
{
    "username": "julio",
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

Then the API should respond with status code `201`

And the response body should contain:

```json
{
    "id": 101,
    "username": "julio",
    "email": "julio@example.com"
}
```

And the password should not be returned in the response.

---

### Scenario: Register with existing email

Given a user already exists with email `julio@example.com`

When the user sends a registration request using the same email

Then the API should respond with status code `409`

And an error message indicating the email already exists.

---

### Scenario: Register with invalid email

Given the user enters an invalid email address

When the registration request is submitted

Then the API should respond with status code `400`

And an appropriate validation error message.

---

## Feature: User Login

### Scenario: Login successfully

Given a registered user exists

When the user sends a POST request to `/api/auth/login`

With:

```json
{
    "email": "julio@example.com",
    "password": "MySecurePassword123"
}
```

Then the API should respond with status code `200`

And return:

```json
{
    "access_token": "jwt_access_token",
    "refresh_token": "jwt_refresh_token",
    "token_type": "Bearer"
}
```

---

### Scenario: Login with invalid password

Given a registered user exists

When the user provides an incorrect password

Then the API should respond with status code `401`

And an authentication error message.

---

## Feature: Get All Users

### Scenario: Retrieve all registered users

Given the user is authenticated

And a valid access token is provided

When the user sends a GET request to `/api/users`

Then the API should respond with status code `200`

And return a list of registered users.

---

### Scenario: Unauthorized access to users endpoint

Given the user is not authenticated

When the user sends a GET request to `/api/users`

Then the API should respond with status code `401`

And an authorization error message.

---

## Feature: Get User By Id

### Scenario: Retrieve user information

Given the user is authenticated

When the user sends a GET request to `/api/users/{id}`

Then the API should respond with status code `200`

And return the user information.

---

### Scenario: User not found

Given the user is authenticated

When the user requests a non-existing user id

Then the API should respond with status code `404`

And a not found error message.

---

## Feature: Get Current User Profile

### Scenario: Retrieve current user profile

Given the user is authenticated

When the user sends a GET request to `/api/users/me`

Then the API should respond with status code `200`

And return the authenticated user's profile information.

---

## Non-Functional Acceptance Criteria

### Security

* Passwords must be stored as Argon2 hashes.
* Passwords must never be returned by the API.
* JWT tokens must be required for protected endpoints.
* HTTPS must be enabled in production.

### Performance

* Authentication endpoints should respond within 2 seconds.
* User endpoints should respond within 2 seconds.

### Reliability

* API availability should be at least 99%.
* Database transactions must be rolled back on failures.

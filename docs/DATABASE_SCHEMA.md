# DATABASE_SCHEMA.md

# Video Vintage Center API - Database Schema

## Overview

This document describes the PostgreSQL database design for the Movies Center API.

The database is designed using normalization principles to reduce redundancy, enforce data integrity, and support future application growth.

Current Version

* User Authentication
* User Management

Future Versions

* Movies
* Reviews
* Favorites
* User Roles
* Audit Logs

---

# Database Engine

| Property           | Value      |
| ------------------ | ---------- |
| Database           | PostgreSQL |
| Character Encoding | UTF-8      |
| Time Zone          | UTC        |
| ORM                | SQLAlchemy |
| Migrations         | Alembic    |

---

# Entity Relationship Diagram (Version 1)

```text
+------------------------+
|         users          |
+------------------------+
| id (PK)                |
| username               |
| email                  |
| password_hash          |
| created_at             |
| updated_at             |
+------------------------+
```

---

# Table: users

Stores registered application users.

## Columns

| Column        | Type         | Constraints        | Description           |
| ------------- | ------------ | ------------------ | --------------------- |
| id            | INTEGER      | PK, Auto Increment | Unique identifier     |
| username      | VARCHAR(50)  | NOT NULL           | Username              |
| email         | VARCHAR(255) | UNIQUE, NOT NULL   | User email            |
| password_hash | TEXT         | NOT NULL           | Argon2 password hash  |
| created_at    | TIMESTAMP    | NOT NULL           | Creation timestamp    |
| updated_at    | TIMESTAMP    | NOT NULL           | Last update timestamp |

---

## SQL Representation

```sql
CREATE TABLE users (

    id SERIAL PRIMARY KEY,

    username VARCHAR(50) NOT NULL,

    email VARCHAR(255) UNIQUE NOT NULL,

    password_hash TEXT NOT NULL,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP

);
```

---

# Constraints

## Primary Key

```text
PK_users
```

Uses

```text
id
```

---

## Unique Constraints

```text
UQ_users_email
```

Prevents duplicate email registration.

---

# Recommended Indexes

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Searching by email is the most common operation during login.

---

# Sample Data

```text
id: 1

username: julio

email: julio@example.com

password_hash:
$argon2id$v=19$m=65536,t=3,p=4$...

created_at:
2026-06-25 12:30:45

updated_at:
2026-06-25 12:30:45
```

---

# Authentication Flow

## Registration

```text
User

↓

POST /auth/register

↓

Validate Request

↓

Validate Email

↓

Hash Password (Argon2)

↓

INSERT INTO users

↓

Return 201 Created
```

---

## Login

```text
User

↓

POST /auth/login

↓

SELECT * FROM users

↓

Verify Argon2 Hash

↓

Generate JWT

↓

Return Tokens
```

---

# Security Considerations

Passwords

✔ Store only password hashes

✘ Never store plain text passwords

---

Emails

✔ Must be unique

✔ Indexed

---

Timestamps

✔ UTC

✔ Automatically generated

---

# Future Schema (Version 2)

```text
+------------------------+
|         users          |
+------------------------+
| id                     |
| username               |
| email                  |
| password_hash          |
| created_at             |
| updated_at             |
+-----------+------------+
            |
            |
            | 1
            |
            |
            | N
+-----------v------------+
|        movies          |
+------------------------+
| id                     |
| title                  |
| genre                  |
| year                   |
| description            |
| created_by             |
| created_at             |
+------------------------+
```

Relationship

```text
One User

↓

Many Movies
```

---

# Future Schema (Version 3)

Favorites

```text
users

1

↓

favorites

↓

1

movies
```

Table

```text
favorites

id

user_id (FK)

movie_id (FK)

created_at
```

A user can have many favorite movies.

A movie can be favorited by many users.

This is a many-to-many relationship.

---

# Future Schema (Version 4)

Reviews

```text
users

1

↓

reviews

↓

1

movies
```

Table

```text
reviews

id

user_id

movie_id

rating

comment

created_at
```

Each review belongs to one user and one movie.

---

# Future Schema (Version 5)

Roles

```text
roles

id

name
```

```text
users

role_id
```

Roles

* ADMIN
* USER
* MODERATOR

---

# Naming Conventions

Tables

Plural nouns

Examples

```text
users

movies

favorites

reviews
```

Columns

snake_case

Examples

```text
password_hash

created_at

updated_at
```

Primary Keys

```text
id
```

Foreign Keys

```text
user_id

movie_id

role_id
```

---

# Migration Strategy

All schema changes must be managed using Alembic migrations.

Example

```bash
alembic revision --autogenerate -m "Create users table"

alembic upgrade head
```

---

# Database Design Principles

* Third Normal Form (3NF)
* One responsibility per table
* Surrogate primary keys
* Foreign key constraints
* Indexed lookup columns
* UTC timestamps
* Password hashing with Argon2
* SQLAlchemy ORM
* Database migrations with Alembic

---

# Version Roadmap

## Version 1

✔ Users

✔ Authentication

---

## Version 2

Movies

---

## Version 3

Favorites

---

## Version 4

Reviews

---

## Version 5

Roles & Permissions

---

## Version 6

Audit Logs

Activity History

Soft Deletes

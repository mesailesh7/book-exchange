## Getting Started

### Prerequisites

Make sure you have [uv](https://docs.astral.sh/uv/) installed.

### Install Dependencies

Clone the repository and install the project dependencies using `uv sync`:

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>

uv sync
```

`uv sync` creates/updates the virtual environment and installs the dependencies defined by the project.

### Run the API

After installing the dependencies, start the development server with:

```bash
uv run fastapi dev
```

If your FastAPI application is located in a specific module, for example `app/main.py`, use:

```bash
uv run fastapi dev app/main.py
```

The API will typically be available at:

```text
http://127.0.0.1:8000
```

### API Documentation

If the project is using FastAPI's default documentation, interactive API documentation is available at:

* Swagger UI: `http://127.0.0.1:8000/docs`
* ReDoc: `http://127.0.0.1:8000/redoc`

### Run Without Development Mode

To run the application with Uvicorn directly:

```bash
uv run uvicorn app.main:app --reload
```

Replace `app.main:app` with the actual import path of your FastAPI application if it differs.

# Book Exchange API

A simple REST API for exchanging used books.

## Overview

**Version:** `1.0.0`
**OpenAPI:** `3.1.0`

The Book Exchange API provides endpoints for:

* Registering and listing users
* Creating, searching, and updating books
* Marking books as sold
* Checking the API home endpoint

## Base URL

Replace this with the URL where your API is deployed:

```text
https://your-api-domain.com
```

## Authentication

Some endpoints require an API key supplied through the `x-api-key` header.

```http
x-api-key: YOUR_API_KEY
```

The following endpoints require authentication:

* `POST /users/`
* `POST /books/`
* `PATCH /books/{book_id}`
* `PATCH /books/{book_id}/sold`

The user-listing and book-listing endpoints do not require an API key.

---

## Endpoints

### Home

#### `GET /`

Returns the API home response.

**Authentication:** Not required.

---

## Users

### Register a User

#### `POST /users/`

Registers a new user.

**Authentication:** Required

#### Headers

| Name        | Type   | Required |
| ----------- | ------ | -------- |
| `x-api-key` | string | Yes      |

#### Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "college": "Example University"
}
```

#### Response

```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "college": "Example University"
}
```

**Status codes**

* `200` — User registered successfully
* `422` — Validation error

---

### List Users

#### `GET /users/`

Returns a list of registered users.

**Authentication:** Not required.

#### Response

```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "college": "Example University"
  }
]
```

**Status code:** `200`

---

## Books

### List Books

#### `GET /books/`

Returns a list of books. Books can optionally be filtered by title or author.

**Authentication:** Not required.

#### Query Parameters

| Parameter | Type   | Required | Description            |
| --------- | ------ | -------- | ---------------------- |
| `title`   | string | No       | Filter books by title  |
| `author`  | string | No       | Filter books by author |

#### Example

```http
GET /books/?title=Harry%20Potter&author=J.K.%20Rowling
```

#### Response

```json
[
  {
    "id": 1,
    "title": "Harry Potter and the Philosopher's Stone",
    "author": "J.K. Rowling",
    "price": 15,
    "is_sold": false,
    "user_id": 1
  }
]
```

**Status codes**

* `200` — Successful response
* `422` — Validation error

---

### Create a Book

#### `POST /books/`

Adds a new book to the exchange.

**Authentication:** Required

#### Headers

| Name        | Type   | Required |
| ----------- | ------ | -------- |
| `x-api-key` | string | Yes      |

#### Request Body

```json
{
  "title": "Harry Potter and the Philosopher's Stone",
  "author": "J.K. Rowling",
  "price": 15,
  "user_id": 1
}
```

#### Response

```json
{
  "id": 1,
  "title": "Harry Potter and the Philosopher's Stone",
  "author": "J.K. Rowling",
  "price": 15,
  "is_sold": false,
  "user_id": 1
}
```

**Status codes**

* `200` — Book created successfully
* `422` — Validation error

---

### Update a Book

#### `PATCH /books/{book_id}`

Updates the price or sold status of an existing book.

**Authentication:** Required

#### Path Parameters

| Parameter | Type    | Required | Description    |
| --------- | ------- | -------- | -------------- |
| `book_id` | integer | Yes      | ID of the book |

#### Headers

| Name        | Type   | Required |
| ----------- | ------ | -------- |
| `x-api-key` | string | Yes      |

#### Request Body

All fields are optional.

```json
{
  "price": 12,
  "is_sold": false
}
```

#### Response

```json
{
  "id": 1,
  "title": "Harry Potter and the Philosopher's Stone",
  "author": "J.K. Rowling",
  "price": 12,
  "is_sold": false,
  "user_id": 1
}
```

**Status codes**

* `200` — Book updated successfully
* `422` — Validation error

---

### Mark a Book as Sold

#### `PATCH /books/{book_id}/sold`

Marks a book as sold.

**Authentication:** Required

#### Path Parameters

| Parameter | Type    | Required | Description    |
| --------- | ------- | -------- | -------------- |
| `book_id` | integer | Yes      | ID of the book |

#### Headers

| Name        | Type   | Required |
| ----------- | ------ | -------- |
| `x-api-key` | string | Yes      |

#### Response

```json
{
  "id": 1,
  "title": "Harry Potter and the Philosopher's Stone",
  "author": "J.K. Rowling",
  "price": 15,
  "is_sold": true,
  "user_id": 1
}
```

**Status codes**

* `200` — Book marked as sold
* `422` — Validation error

---

# Data Models

## UserCreate

Used when registering a user.

| Field     | Type   | Required |
| --------- | ------ | -------- |
| `name`    | string | Yes      |
| `email`   | string | Yes      |
| `college` | string | Yes      |

---

## UserRead

Returned when retrieving a user.

| Field     | Type    | Required |
| --------- | ------- | -------- |
| `id`      | integer | Yes      |
| `name`    | string  | Yes      |
| `email`   | string  | Yes      |
| `college` | string  | Yes      |

---

## BookCreate

Used when creating a book.

| Field     | Type    | Required |
| --------- | ------- | -------- |
| `title`   | string  | Yes      |
| `author`  | string  | Yes      |
| `price`   | integer | Yes      |
| `user_id` | integer | Yes      |

---

## BookRead

Returned when retrieving a book.

| Field     | Type    | Required |
| --------- | ------- | -------- |
| `id`      | integer | Yes      |
| `title`   | string  | Yes      |
| `author`  | string  | Yes      |
| `price`   | integer | Yes      |
| `is_sold` | boolean | Yes      |
| `user_id` | integer | Yes      |

---

## BookUpdate

Used when updating a book.

| Field     | Type            | Required |
| --------- | --------------- | -------- |
| `price`   | integer or null | No       |
| `is_sold` | boolean or null | No       |

Example:

```json
{
  "price": 10
}
```

---

# Validation Errors

Invalid requests return HTTP `422`.

Example:

```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "Field required",
      "type": "missing"
    }
  ]
}
```

Each validation error may contain:

| Field   | Type   | Description                   |
| ------- | ------ | ----------------------------- |
| `loc`   | array  | Location of the invalid field |
| `msg`   | string | Human-readable error message  |
| `type`  | string | Error type                    |
| `input` | any    | Input that caused the error   |
| `ctx`   | object | Additional error context      |

---

# Quick Start

### 1. Register a user

```bash
curl -X POST "https://your-api-domain.com/users/" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "college": "Example University"
  }'
```

### 2. Create a book

```bash
curl -X POST "https://your-api-domain.com/books/" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "title": "The Alchemist",
    "author": "Paulo Coelho",
    "price": 10,
    "user_id": 1
  }'
```

### 3. List books

```bash
curl "https://your-api-domain.com/books/"
```

### 4. Search for a book

```bash
curl "https://your-api-domain.com/books/?title=The%20Alchemist"
```

### 5. Mark a book as sold

```bash
curl -X PATCH "https://your-api-domain.com/books/1/sold" \
  -H "x-api-key: YOUR_API_KEY"
```

---

## API Reference

| Method  | Endpoint                | Auth | Description         |
| ------- | ----------------------- | ---- | ------------------- |
| `GET`   | `/`                     | No   | API home            |
| `POST`  | `/users/`               | Yes  | Register a user     |
| `GET`   | `/users/`               | No   | List users          |
| `GET`   | `/books/`               | No   | List/search books   |
| `POST`  | `/books/`               | Yes  | Create a book       |
| `PATCH` | `/books/{book_id}`      | Yes  | Update a book       |
| `PATCH` | `/books/{book_id}/sold` | Yes  | Mark a book as sold |

---

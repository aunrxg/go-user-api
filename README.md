# go-user-api

A RESTful API built with [Go Fiber](https://gofiber.io/) that manages users with a date of birth and calculates their age dynamically at query time.

## Tech Stack

| Concern | Library |
|---|---|
| HTTP framework | [Fiber v2](https://gofiber.io/) |
| Database | PostgreSQL 16 |
| DB access layer | [sqlc](https://sqlc.dev/) + [pgx/v5](https://github.com/jackc/pgx) |
| Logging | [Uber Zap](https://github.com/uber-go/zap) |
| Validation | [go-playground/validator v10](https://github.com/go-playground/validator) |
| Config | [godotenv](https://github.com/joho/godotenv) |
| Containerisation | Docker + Docker Compose |

---

## Project Structure

```
.
├── cmd/server/main.go          # Entrypoint: wires and starts the HTTP server
├── config/config.go            # Loads configuration from environment variables
├── db/
│   ├── init/001_init.sql       # Schema applied automatically by docker-compose
│   ├── migrations/             # Up / down SQL migration files
│   ├── queries/users.sql       # SQLC annotated SQL queries
│   └── sqlc/                   # SQLC-generated Go code (db.go, models.go, users.sql.go)
├── internal/
│   ├── handler/                # HTTP handlers + error helpers
│   │   ├── errors.go
│   │   ├── health_handler.go
│   │   └── user_handler.go
│   ├── logger/logger.go        # Zap logger factory
│   ├── middleware/             # Request-ID injection + duration logging
│   │   ├── logger.go
│   │   └── request_id.go
│   ├── models/                 # Request / response DTOs + custom validator rules
│   │   ├── user.go
│   │   └── validation.go
│   ├── repository/             # Data-access layer wrapping sqlc Queries
│   │   └── user_repository.go
│   ├── routes/routes.go        # Route registration
│   └── service/
│       ├── age.go              # CalculateAge() — pure function, fully unit tested
│       ├── age_test.go         # 12 table-driven test cases
│       └── user_service.go     # Business logic, DTO mapping
├── sqlc.yaml                   # SQLC configuration
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── README.md
```

---

## Prerequisites

- Go 1.22+
- PostgreSQL 16 (or Docker + Docker Compose)
- `sqlc` CLI — only needed if you modify SQL queries (see [Regenerating SQLC code](#regenerating-sqlc-code))

---

## Running with Docker Compose (recommended)

This is the fastest way to get the full stack up.

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/go-user-api.git
cd go-user-api

# 2. Copy the example env file (edit values if you wish)
cp .env.example .env

# 3. Start Postgres + API in the background
docker compose up --build -d

# 4. Check logs
docker compose logs -f api
```

The API will be available at **http://localhost:8080**.

To stop everything:

```bash
docker compose down          # keeps DB volume
docker compose down -v       # also deletes the DB volume
```

---

## Running Locally (without Docker)

### 1. Start PostgreSQL

Make sure a PostgreSQL 16 instance is running and accessible.

### 2. Create the database and apply the schema

```bash
psql -U postgres -c "CREATE DATABASE userdb;"
psql -U postgres -d userdb -f db/migrations/000001_create_users_table.up.sql
```

### 3. Configure environment variables

```bash
cp .env.example .env
# Edit .env to match your local Postgres credentials
```

### 4. Install dependencies and build

```bash
go mod download
go build -o server ./cmd/server
```

### 5. Run the server

```bash
./server
```

Or in one step without an explicit build:

```bash
go run ./cmd/server
```

The server starts on the port defined in `SERVER_PORT` (default `8080`).

---

## API Reference

All request and response bodies are JSON. All responses include an `X-Request-Id` header.

### Health Check

```
GET /health
```

**Response `200 OK`**
```json
{ "status": "ok" }
```

---

### Create User

```
POST /users
Content-Type: application/json
```

**Request body**
```json
{
  "name": "Alice",
  "dob":  "1990-05-10"
}
```

| Field | Type | Constraints |
|---|---|---|
| `name` | string | required, 1–255 chars |
| `dob` | string | required, `YYYY-MM-DD`, not in the future |

**Response `201 Created`**
```json
{
  "id":   1,
  "name": "Alice",
  "dob":  "1990-05-10"
}
```

---

### Get User by ID

```
GET /users/:id
```

**Response `200 OK`** — includes dynamically calculated `age`
```json
{
  "id":   1,
  "name": "Alice",
  "dob":  "1990-05-10",
  "age":  35
}
```

**Response `404 Not Found`**
```json
{ "error": "user not found" }
```

---

### Update User

```
PUT /users/:id
Content-Type: application/json
```

**Request body** — same constraints as create
```json
{
  "name": "Alice Updated",
  "dob":  "1991-03-15"
}
```

**Response `200 OK`**
```json
{
  "id":   1,
  "name": "Alice Updated",
  "dob":  "1991-03-15"
}
```

---

### Delete User

```
DELETE /users/:id
```

**Response `204 No Content`** — empty body on success.

**Response `404 Not Found`** if the user does not exist.

---

### List Users (with Pagination)

```
GET /users?page=1&limit=10
```

| Query param | Default | Max | Description |
|---|---|---|---|
| `page` | `1` | — | 1-indexed page number |
| `limit` | `10` | `100` | Items per page |

**Response `200 OK`** — body is a JSON array (matches assignment spec); pagination metadata is returned in response headers.

```
X-Page: 1
X-Page-Size: 10
X-Total-Count: 42
X-Total-Pages: 5
```

```json
[
  {
    "id":   1,
    "name": "Alice",
    "dob":  "1990-05-10",
    "age":  35
  },
  {
    "id":   2,
    "name": "Bob",
    "dob":  "2000-06-15",
    "age":  24
  }
]
```

---

### Error Responses

**Validation failure `400 Bad Request`**
```json
{
  "error": "validation failed",
  "fields": {
    "dob": "must be a valid date in YYYY-MM-DD format"
  }
}
```

**Generic error `400 / 404 / 500`**
```json
{ "error": "user not found" }
```

---

## Running Tests

```bash
go test ./...
```

The `internal/service` package contains 12 table-driven unit tests for the `CalculateAge` function, covering:

- birthday already passed this year
- birthday is today
- birthday is tomorrow (not yet turned N)
- leap-year birthdays (Feb 29) in non-leap years
- newborns (age = 0)
- defensive guard for future dates

```bash
go test -v ./internal/service/
```

---

## Architecture Notes

### Age calculation

Age is **never stored** in the database. It is computed on every read by `service.CalculateAge(dob, time.Now())`. The implementation uses the conventional "completed birthdays" definition and handles all edge cases including leap-year birthdays.

### Layered architecture

```
HTTP Request
    │
    ▼
Handler        parse & validate input → JSON response
    │
    ▼
Service        business logic, DTO mapping, age calculation
    │
    ▼
Repository     database abstraction, error translation (ErrUserNotFound)
    │
    ▼
sqlc / pgx     generated type-safe SQL queries → PostgreSQL
```

### Middleware pipeline

```
RequestID  →  RequestLogger  →  Route handler
```

- **RequestID** — generates a UUID v4 if none was provided; injects it as `X-Request-Id` in every response.
- **RequestLogger** — logs method, path, status code, duration in milliseconds, client IP and request id via Zap after every request.

### SQLC generated code

The files in `db/sqlc/` are pre-generated and committed. If you modify `db/queries/users.sql` or `db/migrations/`, regenerate them with:

```bash
sqlc generate
```

---

## Bonus Features

| Feature | Status | Details |
|---|---|---|
| Docker support | ✅ | Multi-stage `Dockerfile` + `docker-compose.yml` with health-check dependency |
| Pagination | ✅ | `?page=` and `?limit=` query params; metadata returned in response headers |
| Age unit tests | ✅ | 12 table-driven cases in `internal/service/age_test.go` |
| Request ID middleware | ✅ | `internal/middleware/request_id.go` — UUID injected via `X-Request-Id` header |
| Request duration logging | ✅ | `internal/middleware/logger.go` — Zap structured log per request with `duration_ms` |

---

## Environment Variables Reference

| Variable | Default | Description |
|---|---|---|
| `SERVER_PORT` | `8080` | TCP port the HTTP server listens on |
| `ENV` | `development` | `development` (console logs) or `production` (JSON logs) |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_USER` | `postgres` | PostgreSQL user |
| `DB_PASSWORD` | `postgres` | PostgreSQL password |
| `DB_NAME` | `userdb` | PostgreSQL database name |
| `DB_SSLMODE` | `disable` | `disable` for local dev; `require` in production |

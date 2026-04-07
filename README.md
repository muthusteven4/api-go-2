# Go REST API

A lightweight RESTful API built with Go's standard library — no external frameworks.

## Features

- RESTful endpoints with JSON responses
- Middleware: request logging, CORS
- Clean project structure following Go conventions
- Environment-based configuration

## Project Structure

```
go-rest-api/
├── cmd/server/         # Application entrypoint
├── internal/
│   ├── handlers/       # HTTP route handlers
│   ├── middleware/     # Logger, CORS
│   └── models/         # Data models
└── pkg/config/         # App configuration
```

## Getting Started

**Prerequisites:** Go 1.21+

```bash
git clone https://github.com/sahilaliansari/go-rest-api.git
cd go-rest-api
go run ./cmd/server
```

Server starts on `http://localhost:8080`

## API Endpoints

| Method | Endpoint             | Description    |
|--------|----------------------|----------------|
| GET    | /health              | Health check   |
| GET    | /api/v1/users        | List users     |
| POST   | /api/v1/users        | Create user    |
| GET    | /api/v1/users/{id}   | Get user by ID |

## Example Requests

```bash
curl http://localhost:8080/health
curl http://localhost:8080/api/v1/users
curl -X POST http://localhost:8080/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","role":"user"}'
curl http://localhost:8080/api/v1/users/1
```

## Configuration

| Variable  | Default       | Description      |
|-----------|---------------|------------------|
| PORT      | 8080          | Server port      |
| APP_ENV   | development   | Environment name |

## License

MIT

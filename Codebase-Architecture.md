This service implements Clean Architecture principles to maintain modularity, separation of concerns, and testability across layers. The service is organized into the following key layers:

# Project Structure

```
hr-service/
├── cmd/                      # Application entrypoint (main.go)
├── config/                   # Global configuration loader (env, app config)
├── database/                 # DB setup (e.g. migrations, connection)
├── internal/
│   └── module/
│       └── employee/         # Employee domain module
│           ├── config/       # Module-specific config
│           ├── internal/
│           │   └── entity/   # Core domain entities
│           ├── repository/   # Database interaction layer
│           ├── usecase/      # Business logic (application layer)
│           │   └── mocks/    # Mocks for unit testing
│           └── transport/
│               └── rest/     # REST transport layer
├── .env                      # Env vars for local setup
├── .env.sample               # Sample env file
├── go.mod                    # Go module file
├── go.sum                    # Dependencies checksum
└── README.md                 # Project overview & docs
```

# Layers Explained

**1. cmd/**
- Contains the main application entrypoint.
- Responsible for wiring up dependencies and starting the server.

**2. config/**
- Loads and parses configuration (e.g., from .env or yaml).
- Shared across modules.

**3. database/**
- Handles DB initialization (e.g., connection pooling, migrations).
- May include GORM or SQL boilerplate.

**4. Module: employee/**

**4.1. internal/entity/**
- Domain entities: User, Attendance, Payroll, etc.
- No logic here — just types, fields, and relationships.

**4.2. repository/**
- Implements data access logic (via GORM or raw SQL).

Examples:
* employee.go: Fetch employee records
* user.go: User authentication/lookup
* audit_log.go: Save historical changes

**4.3. usecase/**
- Contains the application business logic.
- Each .go file contains a separate use case.
- Interfaces abstract away repository dependencies (repository_interface.go).
- Unit tests (*_test.go) and mocks for isolated testing.

**4.4. transport/rest/**
- REST API layer for handling HTTP requests and responses.

Responsibilities:
* rest_handler.go: Route registration and handler mapping
* rest.go: Handler implementations
* middleware.go: Auth, logging, or request validation
* response.go: Response formatting or struct wrapping

**4.4. Testing**
- Repository and usecase layers are covered with unit tests.
- mocks/ helps mock external dependencies for test isolation.


# Architecture Flow

```
Transport (REST/HTTP)
   ↓
Usecase (Application Logic)
   ↓
Repository (Database Access)
   ↓
PostgreSQL Database
```

Each layer communicates through interfaces, allowing dependency inversion and easier mocking/testing.

# Tools & Tech

Component | Technology
-- | --
Language | Go (Golang)
Architecture | Clean Architecture
ORM/DB | GORM + PostgreSQL
Testing | Go’s testing pkg + mocks
Transport | REST API (echo)

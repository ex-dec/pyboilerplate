# Architecture Overview

## Introduction

This document provides a comprehensive overview of the **pyboilerplate** Python backend boilerplate. The boilerplate is designed as a standardized foundation for all Python backend projects, implementing **Clean Architecture** principles with a layered separation of concerns. It leverages a suite of internal Python packages that provide authentication, authorization, validation, exception handling, dynamic query building, request/response standardization, and external connection management.

---

## Architecture Pattern

The boilerplate follows **Clean Architecture** (also known as Onion Architecture), where dependencies flow inward—outer layers depend on inner layers, never the reverse.

```
┌──────────────────────────────────────────────────┐
│                   API Layer                      │
│  Routers, Middlewares, Request Models             │
├──────────────────────────────────────────────────┤
│              Application Layer                   │
│  Services, Interfaces, DTOs, Seeders             │
├──────────────────────────────────────────────────┤
│               Domain Layer                       │
│  Entities (business models)                      │
├──────────────────────────────────────────────────┤
│            Infrastructure Layer                  │
│  Database (SQLAlchemy), Repositories             │
├──────────────────────────────────────────────────┤
│        Cross-Cutting Concerns                    │
│  Shared, Common, Configuration                   │
└──────────────────────────────────────────────────┘
```

---

## Technology Stack

| Package                     | Version | Purpose                                |
| --------------------------- | ------- | -------------------------------------- |
| `fastapi`                   | 0.115+  | Async web framework                    |
| `pydantic`                  | 2.x     | Data validation and DTOs               |
| `pydantic-settings`         | 2.x     | Configuration management               |
| `sqlalchemy[asyncio]`       | 2.x     | ORM and query builder                  |
| `alembic`                   | 1.13+   | Database migrations                    |
| `asyncpg`                   | 0.29+   | Async PostgreSQL driver                |
| `redis[hiredis]`            | 5.x     | Redis client (async)                   |
| `python-jose[cryptography]` | 3.3+    | JWT token generation/validation        |
| `passlib[bcrypt]`           | 1.7+    | Password hashing                       |
| `httpx`                     | 0.27+   | Async HTTP client (for Keycloak)       |
| `uuid-utils`                | 0.9+    | UUIDv7 generation                      |
| `loguru`                    | 0.7+    | Structured logging                     |
| `openpyxl`                  | 3.1+    | Excel file handling                    |
| `dependency-injector`       | 4.x     | Dependency injection container         |
| `uvicorn[standard]`         | 0.30+   | ASGI server                            |

---

## Detailed Architecture

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           Router Layer                                        │
│                  (Your API Routers)                                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                           Service Layer                                       │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │ GenericService / BaseCrudService / BaseCrudTransactionService          │ │
│  │   └── implements IGenericService / IBaseCrudService                   │ │
│  │   └── uses QueryBuilder for dynamic filtering                         │ │
│  │   └── uses UserContext for user information                           │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│                         Repository Layer                                      │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │ GenericRepository / BaseRepository                                     │ │
│  │   └── implements IGenericRepository / IBaseRepository                 │ │
│  │   └── uses QueryBuilder for expression building                       │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│                      Infrastructure Layer                                     │
│  ┌────────────────┐ ┌────────────────┐ ┌─────────────────┐ ┌──────────────┐ │
│  │  UnitOfWork    │ │  CacheService  │ │ UserContext     │ │ Workflow     │ │
│  │  (Transactions)│ │  (Redis)       │ │ (DI Provider)   │ │ (Execution)  │ │
│  └────────────────┘ └────────────────┘ └─────────────────┘ └──────────────┘ │
├──────────────────────────────────────────────────────────────────────────────┤
│                         Data Layer                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │ SQLAlchemy 2.0 + asyncpg + PostgreSQL                                  │ │
│  │ Pre-built Entities: User, Role, Organization, Menu, etc.               │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Internal Packages (`pyboilerplate.shared`)

The boilerplate ships with a set of internal sub-packages that provide cross-cutting concerns. These are designed to be lifted into a separate distributable package later as the codebase matures.

| Sub-package                              | Purpose                                                                          |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| `pyboilerplate.shared.common`            | `BaseEntity`, `BaseRepository`, `BaseCrudService`, `UnitOfWork`, `UserContext`   |
| `pyboilerplate.shared.auth`              | JWT service, Keycloak SSO client, authentication/authorization middleware        |
| `pyboilerplate.shared.exceptions`        | `BaseAppException` hierarchy and global exception handler                        |
| `pyboilerplate.shared.query_builder`     | Dynamic filter/sort/pagination expression builder                                |
| `pyboilerplate.shared.connections`       | Connection managers for PostgreSQL and Redis                                     |
| `pyboilerplate.shared.request_response`  | Standard `BaseRequest`, `BaseResponse`, `PaginationQuery`, `ResponseHelper`      |
| `pyboilerplate.shared.validation`        | Custom Pydantic validators (XSS, SQL injection, location, phone, etc.)           |
| `pyboilerplate.shared.config`            | Pydantic-based settings loader with environment variable support                 |

---

## Project Structure

```
pyboilerplate-{appcode}/
├── pyproject.toml                 # uv project file
├── alembic.ini                    # Alembic migration config
├── .env.example                   # Environment variable template
├── .env                           # Local environment (gitignored)
├── Dockerfile                     # Multi-stage Docker build
├── .gitlab-ci.yml                 # CI/CD pipeline definition
│
├── src/pyboilerplate/{appcode}/
│   ├── __init__.py
│   ├── main.py                    # FastAPI app entrypoint
│   ├── bootstrap.py               # DI container & lifespan setup
│   │
│   ├── api/                       # Presentation Layer
│   │   ├── __init__.py
│   │   ├── routers/               # FastAPI routers (= Controllers)
│   │   │   ├── __init__.py
│   │   │   ├── base_router.py     # Common helpers
│   │   │   ├── auth_router.py     # SSO authentication endpoints
│   │   │   ├── example_router.py  # CRUD example reference
│   │   │   └── {feature}_router.py
│   │   ├── middlewares/           # Custom middleware
│   │   │   ├── __init__.py
│   │   │   ├── exception_middleware.py
│   │   │   ├── authentication_middleware.py
│   │   │   ├── authorization_middleware.py
│   │   │   └── transaction_middleware.py
│   │   └── models/                # Request models (with Pydantic validation)
│   │       ├── example/
│   │       │   └── example_request.py
│   │       └── {feature}/
│   │           └── {action}_request.py
│   │
│   ├── application/               # Business Logic Layer
│   │   ├── dtos/                  # Data Transfer Objects
│   │   │   ├── example/
│   │   │   │   ├── example_dto.py             # Detail response DTO
│   │   │   │   ├── example_pagination_dto.py  # Pagination item DTO
│   │   │   │   └── example_param.py           # Create/update parameter DTO
│   │   │   └── {feature}/
│   │   ├── interfaces/            # Abstraction contracts
│   │   │   ├── repositories/
│   │   │   │   └── i_example_repository.py
│   │   │   └── services/
│   │   │       └── i_example_service.py
│   │   ├── services/              # Service implementations
│   │   │   ├── example_service.py
│   │   │   ├── auth_service.py
│   │   │   └── {feature}_service.py
│   │   └── seeders/               # Database seeding
│   │       ├── app_seeder_service.py  # Main seeder orchestrator
│   │       └── example_seeder.py      # Entity-specific seed data
│   │
│   ├── domain/                    # Core Business Entities
│   │   └── entities/
│   │       ├── base_entity.py     # SQLAlchemy declarative base + audit mixin
│   │       └── example.py
│   │
│   ├── infrastructure/            # Data Access Layer
│   │   ├── data_context/
│   │   │   └── context.py         # SQLAlchemy session/engine factory
│   │   ├── repositories/
│   │   │   ├── example_repository.py
│   │   │   └── {feature}_repository.py
│   │   └── unit_of_work.py
│   │
│   └── shared/                    # Cross-cutting concerns (internal libs)
│       ├── auth/
│       ├── common/
│       ├── config/
│       ├── connections/
│       ├── exceptions/
│       ├── query_builder/
│       ├── request_response/
│       └── validation/
│
├── migrations/                    # Alembic migration scripts
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
└── tests/
    ├── conftest.py
    └── ...
```

---

## Naming Convention Summary

Python uses `snake_case` for files, modules, and variables, and `PascalCase` for classes. The high-level convention follows:

```
pyboilerplate.{appcode}.{layer}.{feature}
```

### Examples

| Module Path                                                | Description                |
| ---------------------------------------------------------- | -------------------------- |
| `pyboilerplate.app015.domain.entities`                     | Domain entity classes      |
| `pyboilerplate.app015.infrastructure.data_context`         | Database context           |
| `pyboilerplate.app015.infrastructure.repositories`         | Repository implementations |
| `pyboilerplate.app015.application.interfaces.services`     | Service interfaces         |
| `pyboilerplate.app015.application.interfaces.repositories` | Repository interfaces      |
| `pyboilerplate.app015.application.services`                | Service implementations    |
| `pyboilerplate.app015.application.dtos.{feature}`          | DTOs grouped by feature    |
| `pyboilerplate.app015.application.seeders`                 | Database seeders           |
| `pyboilerplate.app015.api.routers`                         | API routers                |
| `pyboilerplate.app015.api.middlewares`                     | Custom middlewares         |
| `pyboilerplate.app015.api.models.{feature}`                | Request models             |

See [18-naming-conventions.md](./18-naming-conventions.md) for full naming rules.

---

## Documentation Index

| Document                                                                   | Description                            |
| -------------------------------------------------------------------------- | -------------------------------------- |
| [02-project-setup.md](./02-project-setup.md)                               | Project setup and bootstrap            |
| [03-domain-layer.md](./03-domain-layer.md)                                 | Domain entities and audit fields       |
| [04-infrastructure-layer.md](./04-infrastructure-layer.md)                 | DbContext and repositories             |
| [05-application-layer.md](./05-application-layer.md)                       | Services, DTOs, and seeders            |
| [06-api-layer.md](./06-api-layer.md)                                       | Routers, request models, and routing   |
| [07-dependency-injection.md](./07-dependency-injection.md)                 | DI container and registration          |
| [08-authentication-authorization.md](./08-authentication-authorization.md) | JWT, Keycloak, and RBAC                |
| [09-middleware-pipeline.md](./09-middleware-pipeline.md)                   | Middleware order and behavior          |
| [10-configuration.md](./10-configuration.md)                               | Configuration with pydantic-settings   |
| [11-database-seeding.md](./11-database-seeding.md)                         | Database seeders pattern               |
| [12-external-connections.md](./12-external-connections.md)                 | PostgreSQL and Redis connection mgrs   |
| [13-request-response-patterns.md](./13-request-response-patterns.md)       | API request/response standards         |
| [14-validation.md](./14-validation.md)                                     | Pydantic validators and custom rules   |
| [15-error-handling.md](./15-error-handling.md)                             | Exception hierarchy and global handler |
| [16-query-builder.md](./16-query-builder.md)                               | Dynamic filter, sort, and pagination   |
| [17-step-by-step-guide.md](./17-step-by-step-guide.md)                     | Adding a new CRUD feature step-by-step |
| [18-naming-conventions.md](./18-naming-conventions.md)                     | Complete naming convention reference   |

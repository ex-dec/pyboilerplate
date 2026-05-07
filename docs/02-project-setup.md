# Project Setup

## Introduction

This document describes how to set up a new project from the **pyboilerplate** template, install dependencies, configure environment variables, and bootstrap the application. The boilerplate uses [`uv`](https://docs.astral.sh/uv/) as the package and project manager (`pyproject.toml`-driven).

---

## Prerequisites

| Tool       | Minimum Version | Purpose                          |
| ---------- | --------------- | -------------------------------- |
| Python     | 3.12            | Runtime                          |
| uv         | 0.5+            | Dependency / virtualenv manager  |
| PostgreSQL | 15              | Primary database                 |
| Redis      | 7               | Caching & permission lookup      |
| Docker     | 24+ (optional)  | Containerized local services     |

---

## Step 1: Clone the Boilerplate

```bash
git clone https://gitlab.com/your-org/pyboilerplate.git pyboilerplate-app015
cd pyboilerplate-app015
```

> Replace `app015` with the **AppCode** assigned to your project. AppCodes are 3–4 character identifiers (e.g., `001`, `015`, `app015`).

---

## Step 2: Install Dependencies

```bash
uv sync
```

This creates a `.venv/` directory with all dependencies declared in `pyproject.toml`. To activate the virtualenv:

```bash
source .venv/bin/activate           # macOS/Linux
.venv\Scripts\activate              # Windows
```

---

## Step 3: Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and set:

```ini
# Application
APP_CODE=app015
APP_ENV=development
APP_HOST=0.0.0.0
APP_PORT=5009

# Database
DATABASE__POSTGRES__HOST=localhost
DATABASE__POSTGRES__PORT=5432
DATABASE__POSTGRES__DATABASE=app015_dev
DATABASE__POSTGRES__USERNAME=postgres
DATABASE__POSTGRES__PASSWORD=postgres
DATABASE__POSTGRES__MIN_POOL_SIZE=5
DATABASE__POSTGRES__MAX_POOL_SIZE=50

# Redis
DATABASE__REDIS__HOST=localhost
DATABASE__REDIS__PORT=6379
DATABASE__REDIS__PASSWORD=
DATABASE__REDIS__DATABASE=0

# JWT
JWT__SECRET_KEY=change-me-to-a-long-random-string
JWT__AUDIENCE=pyboilerplate-app015
JWT__ISSUER=pyboilerplate
JWT__EXPIRY_HOURS=8

# Keycloak (SSO)
SSO__BASE_URL=http://localhost:8080
SSO__REALM=master
SSO__CLIENT_ID=app015
SSO__CLIENT_SECRET=

# Storage (MinIO/S3)
STORAGE__PROVIDER=minio
STORAGE__ENDPOINT=http://localhost:9000
STORAGE__ACCESS_KEY=minioadmin
STORAGE__SECRET_KEY=minioadmin
STORAGE__BUCKET=app015
```

The double-underscore (`__`) is the nested-key delimiter used by `pydantic-settings`. See [10-configuration.md](./10-configuration.md) for the full configuration reference.

---

## Step 4: Set Up the Database

### Create the database

```bash
createdb -U postgres app015_dev
```

### Create the initial migration

```bash
uv run alembic revision --autogenerate -m "initial_create"
```

### Apply migrations

```bash
uv run alembic upgrade head
```

---

## Step 5: Run the Application

```bash
uv run uvicorn pyboilerplate.app015.main:app --host 0.0.0.0 --port 5009 --reload
```

The OpenAPI documentation will be available at:

- Swagger UI: `http://localhost:5009/docs`
- ReDoc: `http://localhost:5009/redoc`

---

## main.py Bootstrap Flow

The `main.py` file is the application entry point and follows a specific initialization order. Understanding this flow is critical for extending the boilerplate.

### Builder Phase (Service Registration)

```
1. Configure Loguru logging
2. Load Pydantic settings (.env + environment)
3. Build the dependency-injector container
4. Register infrastructure providers (Postgres, Redis, JWT, Storage)
5. Register repositories
6. Register application services
7. Register seeders
8. Create the FastAPI app instance
9. Register exception handlers (BaseAppException → JSON response)
10. Register middlewares (in reverse-execution order)
11. Mount API routers
12. Configure OpenAPI metadata
```

### Application Phase (Middleware Pipeline)

FastAPI middleware executes in **LIFO** order (the last `add_middleware()` call runs first on the request, last on the response). The boilerplate registers them in this logical order:

```
1. CORSMiddleware                  — Cross-origin handling
2. ExceptionMiddleware             — Catch and format all exceptions
3. AuthenticationMiddleware        — JWT token validation
4. AuthorizationMiddleware         — RBAC enforcement
5. TransactionOptionMiddleware     — Parse rollback options from request
6. InputValidationMiddleware       — Body/header validation
```

### Startup Phase (Lifespan)

```
1. Fetch secrets from Vault (if configured)
2. Run health checks (Postgres, Redis, JWT, SSO)
3. Run database seeders (idempotent)
4. Generate role-permission cache in Redis
5. Log application ready state
6. Yield (application runs)
7. On shutdown: close DB pool, Redis connection, etc.
```

> **Important:** The middleware order matters significantly. `ExceptionMiddleware` must wrap everything (added last, runs first). `AuthenticationMiddleware` must precede `AuthorizationMiddleware`.

---

## main.py Skeleton

```python
# src/pyboilerplate/app015/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from loguru import logger

from pyboilerplate.app015.bootstrap import build_container
from pyboilerplate.app015.api.middlewares.exception_middleware import ExceptionMiddleware
from pyboilerplate.app015.api.middlewares.authentication_middleware import AuthenticationMiddleware
from pyboilerplate.app015.api.middlewares.authorization_middleware import AuthorizationMiddleware
from pyboilerplate.app015.api.middlewares.transaction_middleware import TransactionOptionMiddleware
from pyboilerplate.app015.api.routers import auth_router, example_router
from pyboilerplate.shared.exceptions import BaseAppException, exception_handler


@asynccontextmanager
async def lifespan(app: FastAPI):
    container = app.state.container
    # Startup
    await container.health_checks()()
    await container.seeder()()
    logger.info("Application ready")
    yield
    # Shutdown
    await container.shutdown_resources()


def create_app() -> FastAPI:
    container = build_container()

    app = FastAPI(
        title="pyboilerplate-app015",
        version="0.1.0",
        lifespan=lifespan,
    )
    app.state.container = container

    # Exception handlers
    app.add_exception_handler(BaseAppException, exception_handler)

    # Middlewares (LIFO: registered last runs first)
    app.add_middleware(TransactionOptionMiddleware)
    app.add_middleware(AuthorizationMiddleware)
    app.add_middleware(AuthenticationMiddleware)
    app.add_middleware(ExceptionMiddleware)
    app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

    # Routers
    app.include_router(auth_router.router, prefix="/api/v1/auth", tags=["auth"])
    app.include_router(example_router.router, prefix="/api/v1/example", tags=["example"])

    return app


app = create_app()
```

---

## Project Settings (`pyproject.toml`)

```toml
[project]
name = "pyboilerplate-app015"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "pydantic>=2.9.0",
    "pydantic-settings>=2.6.0",
    "sqlalchemy[asyncio]>=2.0.36",
    "asyncpg>=0.29.0",
    "alembic>=1.13.0",
    "redis[hiredis]>=5.2.0",
    "python-jose[cryptography]>=3.3.0",
    "passlib[bcrypt]>=1.7.4",
    "httpx>=0.27.0",
    "uuid-utils>=0.9.0",
    "loguru>=0.7.2",
    "openpyxl>=3.1.0",
    "dependency-injector>=4.42.0",
    "python-multipart>=0.0.12",
]

[dependency-groups]
dev = [
    "pytest>=8.3.0",
    "pytest-asyncio>=0.24.0",
    "httpx>=0.27.0",
    "mypy>=1.13.0",
    "ruff>=0.7.0",
]

[tool.ruff]
target-version = "py312"
line-length = 120

[tool.mypy]
python_version = "3.12"
strict = true

[tool.pytest.ini_options]
asyncio_mode = "auto"
```

### Key Configuration Notes

- **Type hints**: Enabled project-wide. All function signatures should be fully annotated; `mypy --strict` is run in CI.
- **Async-first**: All I/O is async. Use `async def` for routes, services, and repositories.
- **Python version**: 3.12+ for native generic syntax (`class Foo[T]:`) and improved error messages.

# Dependency Injection

## Introduction

The boilerplate uses two complementary DI mechanisms:

1. **FastAPI `Depends`** — Per-request injection for routers, services, repositories, and `UserContext`.
2. **`dependency-injector` Container** — Application-scoped singletons (engine, connection managers, JWT service, settings).

The dotnet equivalent is the `IServiceCollection` (Singleton/Scoped/Transient) plus controller constructor injection. In Python, `dependency-injector` covers the singleton/transient roles, and FastAPI's request-scoped `Depends` covers the scoped role.

---

## Container Setup

```python
# bootstrap.py
from dependency_injector import containers, providers
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine

from pyboilerplate.shared.config import Settings
from pyboilerplate.shared.connections.postgres import PostgresqlConnectionManager
from pyboilerplate.shared.connections.redis import RedisConnectionManager
from pyboilerplate.shared.auth import JwtService
from pyboilerplate.shared.query_builder import ExpressionBuilder
from pyboilerplate.app015.infrastructure.data_context.context import DataContext
from pyboilerplate.app015.application.seeders.app_seeder_service import AppSeederService


class Container(containers.DeclarativeContainer):
    config = providers.Configuration()

    # ---------- Connection managers (singletons) ----------
    postgres_manager = providers.Singleton(
        PostgresqlConnectionManager,
        settings=config.database.postgresql,
    )

    redis_manager = providers.Singleton(
        RedisConnectionManager,
        settings=config.database.redis,
    )

    # ---------- Data context (singleton; lazy connection string) ----------
    data_context = providers.Singleton(
        DataContext,
        connection_string=config.database.postgresql.connection_string,
        echo=config.database.postgresql.echo,
    )

    # ---------- Cross-cutting (singletons) ----------
    jwt_service = providers.Singleton(
        JwtService,
        secret_key=config.jwt.secret_key,
        issuer=config.jwt.issuer,
        audience=config.jwt.audience,
    )

    expression_builder = providers.Factory(ExpressionBuilder)

    # ---------- Seeders (transient; uses session injected at call time) ----------
    app_seeder_service = providers.Factory(AppSeederService)
```

> **Lifetimes:**
> - `Singleton` — Created once per container (= application).
> - `Factory` — Created on every call (= transient).
> - For per-request scoping, use FastAPI `Depends`.

---

## Mapping to dotnet Lifetimes

| dotnet                  | Python Equivalent                               |
| ----------------------- | ----------------------------------------------- |
| `services.AddSingleton` | `providers.Singleton(...)` in Container         |
| `services.AddScoped`    | FastAPI `Depends(...)` (per-request)            |
| `services.AddTransient` | `providers.Factory(...)` or fresh `Depends`     |

---

## Wiring the Container into FastAPI

The container is created in the `lifespan` and stored on `app.state`:

```python
# main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI

from pyboilerplate.app015.bootstrap import Container
from pyboilerplate.shared.config import get_settings


@asynccontextmanager
async def lifespan(app: FastAPI):
    settings = get_settings()
    container = Container()
    container.config.from_pydantic(settings)
    app.state.container = container

    await container.postgres_manager().fetch_secret()
    await container.redis_manager().fetch_secret()
    # ... seeders, cache warm-up

    yield

    await container.data_context().dispose()
    await container.redis_manager().close()


app = FastAPI(lifespan=lifespan)
```

---

## Access the Container in Dependencies

```python
# api/dependencies/database.py
from typing import AsyncIterator

from fastapi import Request
from sqlalchemy.ext.asyncio import AsyncSession


async def get_db_session(request: Request) -> AsyncIterator[AsyncSession]:
    container = request.app.state.container
    data_context = container.data_context()
    async with data_context.session() as session:
        yield session
```

---

## Service Resolution Pattern

Services depend on:
1. A repository (per-request, sharing the same session)
2. The current `UserContext` (per-request, derived from JWT)
3. Cross-cutting helpers like `ExpressionBuilder` (singleton/factory from Container)

The pattern composes naturally with FastAPI dependencies:

```python
# api/dependencies/services.py
from typing import Annotated
from fastapi import Depends, Request

from pyboilerplate.app015.api.dependencies.auth import get_current_user
from pyboilerplate.app015.api.dependencies.database import get_unit_of_work
from pyboilerplate.app015.application.interfaces.services.i_example_service import (
    IExampleService,
)
from pyboilerplate.app015.application.services.example_service import ExampleService
from pyboilerplate.app015.infrastructure.repositories.example_repository import (
    ExampleRepository,
)
from pyboilerplate.shared.common.unit_of_work import UnitOfWork
from pyboilerplate.shared.common.user_context import UserContext


async def get_example_service(
    request: Request,
    uow: Annotated[UnitOfWork, Depends(get_unit_of_work)],
    user: Annotated[UserContext, Depends(get_current_user)],
) -> IExampleService:
    container = request.app.state.container
    expression_builder = container.expression_builder()  # transient

    repo = ExampleRepository(uow)
    return ExampleService(repo, user, expression_builder)
```

---

## Why Two Mechanisms?

- **Container singletons** are created lazily but exist for the application's lifetime — appropriate for engines, connection pools, JWT signing keys, settings.
- **`Depends` factories** are evaluated per HTTP request — appropriate for sessions, transactions, services that hold per-request state (like `UserContext`).

Mixing them is intentional: it keeps engine/pool initialization at startup while ensuring services do not accidentally outlive a session.

---

## Testing & Overrides

### FastAPI override

For dependency overrides in tests:

```python
# tests/conftest.py
import pytest
from httpx import AsyncClient, ASGITransport

from pyboilerplate.app015.main import app
from pyboilerplate.app015.api.dependencies.auth import get_current_user
from pyboilerplate.shared.common.user_context import UserContext


@pytest.fixture
async def authed_client():
    fake_user = UserContext(
        user_id="00000000-0000-0000-0000-000000000001",
        name="test.user",
        email="test@example.com",
        role_code="admin",
        is_super=True,
    )
    app.dependency_overrides[get_current_user] = lambda: fake_user
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac
    app.dependency_overrides.clear()
```

### Container override

```python
container.postgres_manager.override(MockPostgresqlConnectionManager())
```

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [API Layer](06-api-layer.md)
- [Configuration](10-configuration.md)
- [External Connections](12-external-connections.md)

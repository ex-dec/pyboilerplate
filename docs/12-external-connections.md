# External Connections

## Introduction

The boilerplate provides a unified pattern for managing external connections (PostgreSQL and Redis) through **connection managers**. Each manager encapsulates connection lifecycle, secret resolution, health checks, and exposes async clients to the rest of the application via the DI container.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                Connection Manager                        │
│  ┌────────────────────────────────────────────────────┐ │
│  │  fetch_secret() — resolve from Vault if configured │ │
│  │  initialize()   — create engine/pool/client        │ │
│  │  health_check() — verify connectivity              │ │
│  │  shutdown()     — close pool                       │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼
   ┌─────────┐      ┌─────────┐        ┌──────────┐
   │ Postgres│      │  Redis  │        │   …      │
   │ Manager │      │ Manager │        │  Future  │
   └─────────┘      └─────────┘        └──────────┘
```

The boilerplate ships managers for **PostgreSQL** and **Redis**. Managers for additional systems (RabbitMQ, MQTT, Kafka, MongoDB) follow the same shape and can be added later without disturbing the core.

---

## Directory Structure

```
shared/
└── connections/
    ├── __init__.py
    ├── i_connection_manager.py     # Protocol
    ├── postgres_manager.py
    ├── redis_manager.py
    └── secret_resolver.py          # Optional Vault/AWS provider
```

**Module:** `pyboilerplate.shared.connections`

---

## IConnectionManager Protocol

```python
# shared/connections/i_connection_manager.py
from typing import Protocol


class IConnectionManager(Protocol):
    async def fetch_secret(self) -> None: ...
    async def initialize(self) -> None: ...
    async def health_check(self) -> bool: ...
    async def shutdown(self) -> None: ...
```

All managers conform to this protocol. The startup sequence calls them in order:

1. `fetch_secret()` — pull credentials from Vault (no-op if no resolver)
2. `initialize()` — create the underlying engine/pool/client
3. `health_check()` — fail-fast if connectivity is broken

---

## PostgreSQL Manager

```python
# shared/connections/postgres_manager.py
from sqlalchemy.ext.asyncio import AsyncEngine, async_sessionmaker, create_async_engine, AsyncSession
from loguru import logger

from pyboilerplate.shared.config import PostgresSettings


class PostgresManager:
    def __init__(self, settings: PostgresSettings) -> None:
        self._settings = settings
        self._engine: AsyncEngine | None = None
        self._session_factory: async_sessionmaker[AsyncSession] | None = None

    async def fetch_secret(self) -> None:
        # Hook for Vault/AWS Secrets Manager
        return None

    async def initialize(self) -> None:
        self._engine = create_async_engine(
            self._settings.connection_string,
            pool_size=self._settings.min_pool_size,
            max_overflow=self._settings.max_pool_size - self._settings.min_pool_size,
            pool_pre_ping=True,
            pool_timeout=self._settings.connection_timeout,
            echo=self._settings.echo,
        )
        self._session_factory = async_sessionmaker(
            self._engine,
            class_=AsyncSession,
            expire_on_commit=False,
        )
        logger.info(f"Postgres engine initialized → {self._settings.host}:{self._settings.port}")

    async def health_check(self) -> bool:
        if self._engine is None:
            return False
        async with self._engine.connect() as conn:
            await conn.exec_driver_sql("SELECT 1")
        return True

    async def shutdown(self) -> None:
        if self._engine is not None:
            await self._engine.dispose()

    @property
    def session_factory(self) -> async_sessionmaker[AsyncSession]:
        if self._session_factory is None:
            raise RuntimeError("PostgresManager not initialized")
        return self._session_factory

    @property
    def engine(self) -> AsyncEngine:
        if self._engine is None:
            raise RuntimeError("PostgresManager not initialized")
        return self._engine
```

---

## Redis Manager

```python
# shared/connections/redis_manager.py
import redis.asyncio as redis
from loguru import logger

from pyboilerplate.shared.config import RedisSettings


class RedisManager:
    def __init__(self, settings: RedisSettings) -> None:
        self._settings = settings
        self._client: redis.Redis | None = None

    async def fetch_secret(self) -> None:
        return None

    async def initialize(self) -> None:
        self._client = redis.from_url(
            self._settings.connection_string,
            encoding="utf-8",
            decode_responses=True,
            health_check_interval=30,
        )
        logger.info(f"Redis client initialized → {self._settings.host}:{self._settings.port}")

    async def health_check(self) -> bool:
        if self._client is None:
            return False
        return bool(await self._client.ping())

    async def shutdown(self) -> None:
        if self._client is not None:
            await self._client.aclose()

    @property
    def client(self) -> redis.Redis:
        if self._client is None:
            raise RuntimeError("RedisManager not initialized")
        return self._client
```

---

## Wiring into the DI Container

```python
# bootstrap.py
from dependency_injector import containers, providers

from pyboilerplate.shared.config import Settings
from pyboilerplate.shared.connections import PostgresManager, RedisManager


class Container(containers.DeclarativeContainer):
    config = providers.Configuration()

    postgres_manager = providers.Singleton(
        PostgresManager,
        settings=config.database.postgres,
    )

    redis_manager = providers.Singleton(
        RedisManager,
        settings=config.database.redis,
    )

    # Per-request session
    session_factory = providers.Callable(
        lambda mgr: mgr.session_factory,
        mgr=postgres_manager,
    )

    redis_client = providers.Callable(
        lambda mgr: mgr.client,
        mgr=redis_manager,
    )
```

---

## Startup Sequence

In `lifespan`:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    container = app.state.container

    # 1. Resolve secrets
    await container.postgres_manager().fetch_secret()
    await container.redis_manager().fetch_secret()

    # 2. Initialize connections
    await container.postgres_manager().initialize()
    await container.redis_manager().initialize()

    # 3. Health checks
    assert await container.postgres_manager().health_check()
    assert await container.redis_manager().health_check()

    # 4. Run seeders, etc.
    ...

    yield

    # Shutdown
    await container.postgres_manager().shutdown()
    await container.redis_manager().shutdown()
```

---

## Health Check Endpoint

Expose connection health as a public endpoint for orchestrators (Kubernetes liveness/readiness):

```python
# api/routers/health_router.py
from fastapi import APIRouter, Depends
from dependency_injector.wiring import inject, Provide

from pyboilerplate.app015.bootstrap import Container
from pyboilerplate.shared.connections import PostgresManager, RedisManager


router = APIRouter(prefix="/health", tags=["health"])


@router.get("/live")
async def live() -> dict:
    return {"status": "live"}


@router.get("/ready")
@inject
async def ready(
    pg: PostgresManager = Depends(Provide[Container.postgres_manager]),
    redis: RedisManager = Depends(Provide[Container.redis_manager]),
) -> dict:
    return {
        "postgres": await pg.health_check(),
        "redis": await redis.health_check(),
    }
```

---

## Adding a New Connection Type

The same pattern extends to RabbitMQ, MQTT, Kafka, MongoDB, etc. Each new manager:

1. Implements `IConnectionManager`
2. Owns its own settings model in `shared/config/settings.py`
3. Is registered as a `Singleton` in the DI container
4. Hooks into the `lifespan` startup/shutdown sequence

---

## Related Documentation

- [Configuration](10-configuration.md)
- [Infrastructure Layer](04-infrastructure-layer.md) — DbContext usage
- [Authentication and Authorization](08-authentication-authorization.md) — Redis permission cache

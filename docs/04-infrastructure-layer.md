# Infrastructure Layer

## Introduction

The Infrastructure layer handles all data access concerns. It contains the SQLAlchemy async session/engine setup, repository implementations, and the Unit of Work abstraction. The boilerplate uses the **Repository Pattern** with async SQLAlchemy 2.0.

---

## Directory Structure

```
infrastructure/
├── data_context/
│   └── context.py                # Engine, session factory
├── repositories/
│   ├── base_repository.py        # Generic base (or imported from shared)
│   ├── example_repository.py     # Standard CRUD repository
│   ├── developer_repository.py
│   └── {feature}_repository.py
└── unit_of_work.py
```

**Module path:**

- `pyboilerplate.{appcode}.infrastructure.data_context`
- `pyboilerplate.{appcode}.infrastructure.repositories`

---

## Data Context — `context.py`

The data context wraps SQLAlchemy's async engine and session factory. It is initialized in the application lifespan and exposed via DI.

### Structure

```python
# infrastructure/data_context/context.py
from contextlib import asynccontextmanager
from typing import AsyncIterator

from sqlalchemy.ext.asyncio import (
    AsyncEngine,
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)


class DataContext:
    """Async SQLAlchemy engine + session factory.

    Equivalent of EF Core DbContext, but session lifecycle is per-request,
    not per-context-instance.
    """

    def __init__(self, connection_string: str, *, echo: bool = False) -> None:
        self.engine: AsyncEngine = create_async_engine(
            connection_string,
            echo=echo,
            pool_size=5,
            max_overflow=10,
            pool_pre_ping=True,
        )
        self.session_factory = async_sessionmaker(
            self.engine,
            expire_on_commit=False,
            class_=AsyncSession,
        )

    @asynccontextmanager
    async def session(self) -> AsyncIterator[AsyncSession]:
        async with self.session_factory() as session:
            yield session

    async def dispose(self) -> None:
        await self.engine.dispose()
```

### Key Points

1. **`expire_on_commit=False`** — Prevents detached-instance errors after commit, which is the common pain point in async SQLAlchemy.
2. **`pool_pre_ping=True`** — Validates connections before checkout, protecting against stale connections.
3. **Connection string from secret manager** — In production, the connection string is resolved at startup from Vault or environment variables.

---

## Unit of Work

The `UnitOfWork` abstraction wraps an `AsyncSession` and provides transaction control. It is the pyboilerplate equivalent of `IUnitOfWork<TContext>`.

```python
# infrastructure/unit_of_work.py
from contextlib import asynccontextmanager
from typing import AsyncIterator, Self

from sqlalchemy.ext.asyncio import AsyncSession


class UnitOfWork:
    """Wraps an AsyncSession with explicit transaction control.

    Usage:
        async with uow.begin():
            await repo.create_async(entity)
            # auto-commits on exit, rolls back on exception
    """

    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    @asynccontextmanager
    async def begin(self) -> AsyncIterator[Self]:
        async with self.session.begin():
            yield self

    async def commit(self) -> None:
        await self.session.commit()

    async def rollback(self) -> None:
        await self.session.rollback()

    async def flush(self) -> None:
        await self.session.flush()
```

### Per-Request Session Pattern

A single `AsyncSession` (and therefore a single `UnitOfWork`) is created per HTTP request via FastAPI's dependency system:

```python
# api/dependencies/database.py
from typing import AsyncIterator
from fastapi import Depends, Request
from sqlalchemy.ext.asyncio import AsyncSession


async def get_db_session(request: Request) -> AsyncIterator[AsyncSession]:
    container = request.app.state.container
    data_context = container.data_context()
    async with data_context.session() as session:
        yield session


async def get_unit_of_work(
    session: AsyncSession = Depends(get_db_session),
) -> UnitOfWork:
    return UnitOfWork(session)
```

---

## Repository Pattern

### Repository Interface (Protocol)

Repository interfaces are declared in the Application layer using `typing.Protocol`. They extend a `IBaseRepository[ModelT]` Protocol from `pyboilerplate-common`:

```python
# application/interfaces/repositories/i_example_repository.py
from typing import Protocol

from pyboilerplate.shared.common.interfaces import IBaseRepository
from pyboilerplate.app015.domain.entities.example import Example


class IExampleRepository(IBaseRepository[Example], Protocol):
    """Repository contract for Example. Inherits standard CRUD operations."""
    pass
```

The `IBaseRepository[ModelT]` Protocol provides the following operations:

- `create_async(entity: ModelT) -> ModelT` — Insert a new entity
- `create_range_async(entities: list[ModelT]) -> list[ModelT]` — Bulk insert
- `update_async(entity: ModelT) -> ModelT` — Update an existing entity
- `update_range_async(entities: list[ModelT]) -> list[ModelT]` — Bulk update
- `delete_async(entity: ModelT) -> None` — Soft delete (sets `is_active = False`)
- `get_async(id: UUID) -> ModelT | None` — Get by primary key
- `gets_async(query_modifier: Callable | None = None) -> list[ModelT]` — Custom query
- `get_by_code_async(code: str) -> ModelT | None` — Get by code field
- `gets_by_code_async(codes: list[str]) -> list[ModelT]` — Get multiple by codes
- `get_by_identifiers_async(identifiers: dict[str, Any]) -> ModelT | None` — Get by composite identifiers

---

### BaseRepository Implementation

`BaseRepository[ModelT]` is a generic class that provides standard implementations using SQLAlchemy:

```python
# pyboilerplate/shared/common/base_repository.py
from datetime import datetime, timezone
from typing import Any, Callable, Generic, TypeVar
from uuid import UUID

from sqlalchemy import Select, select
from sqlalchemy.ext.asyncio import AsyncSession

from .base_entity import BaseEntity
from .unit_of_work import UnitOfWork

ModelT = TypeVar("ModelT", bound=BaseEntity)


class BaseRepository(Generic[ModelT]):
    """Generic repository providing standard CRUD operations.

    Concrete subclasses must set `model: type[ModelT]`.
    """
    model: type[ModelT]

    def __init__(self, uow: UnitOfWork) -> None:
        self.uow = uow
        self.session: AsyncSession = uow.session

    # ---------- Read ----------

    def queryable(self) -> Select[tuple[ModelT]]:
        """Returns a base Select that filters out soft-deleted rows."""
        return select(self.model).where(self.model.is_active.is_(True))

    async def get_async(self, id: UUID) -> ModelT | None:
        result = await self.session.execute(
            self.queryable().where(self.model.id == id)
        )
        return result.scalar_one_or_none()

    async def get_by_code_async(self, code: str) -> ModelT | None:
        result = await self.session.execute(
            self.queryable().where(self.model.code == code)
        )
        return result.scalar_one_or_none()

    async def gets_by_code_async(self, codes: list[str]) -> list[ModelT]:
        result = await self.session.execute(
            self.queryable().where(self.model.code.in_(codes))
        )
        return list(result.scalars().all())

    async def get_by_identifiers_async(
        self, identifiers: dict[str, Any]
    ) -> ModelT | None:
        stmt = self.queryable()
        for field, value in identifiers.items():
            stmt = stmt.where(getattr(self.model, field) == value)
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()

    async def gets_async(
        self,
        query_modifier: Callable[[Select[tuple[ModelT]]], Select[tuple[ModelT]]] | None = None,
    ) -> list[ModelT]:
        stmt = self.queryable()
        if query_modifier is not None:
            stmt = query_modifier(stmt)
        result = await self.session.execute(stmt)
        return list(result.scalars().all())

    # ---------- Write ----------

    async def create_async(self, entity: ModelT) -> ModelT:
        self.session.add(entity)
        await self.session.flush()
        return entity

    async def create_range_async(self, entities: list[ModelT]) -> list[ModelT]:
        self.session.add_all(entities)
        await self.session.flush()
        return entities

    async def update_async(self, entity: ModelT) -> ModelT:
        entity.updated_date = datetime.now(timezone.utc)
        await self.session.flush()
        return entity

    async def update_range_async(self, entities: list[ModelT]) -> list[ModelT]:
        now = datetime.now(timezone.utc)
        for e in entities:
            e.updated_date = now
        await self.session.flush()
        return entities

    async def delete_async(self, entity: ModelT) -> None:
        """Soft-delete: sets is_active=False and stamps deleted_date."""
        entity.is_active = False
        entity.deleted_date = datetime.now(timezone.utc)
        await self.session.flush()
```

---

### Concrete Repository Implementation

Concrete repositories live in the Infrastructure layer. They typically only declare the `model` attribute:

```python
# infrastructure/repositories/example_repository.py
from pyboilerplate.shared.common.base_repository import BaseRepository
from pyboilerplate.app015.application.interfaces.repositories.i_example_repository import (
    IExampleRepository,
)
from pyboilerplate.app015.domain.entities.example import Example


class ExampleRepository(BaseRepository[Example], IExampleRepository):
    model = Example
```

### Key Points

1. **Minimal boilerplate** — Standard repositories require only class declaration, inheritance, and the `model` attribute. All CRUD and query operations are provided by `BaseRepository`.

2. **`UnitOfWork` dependency** — Repositories receive the `UnitOfWork` via constructor injection, which provides access to the `AsyncSession` and transaction management.

3. **Custom repository methods** — Add custom methods to the Protocol (`IExampleRepository`) and implement them in the concrete class when the standard `IBaseRepository` operations are insufficient:

```python
# application/interfaces/repositories/i_example_repository.py
class IExampleRepository(IBaseRepository[Example], Protocol):
    async def get_top_orders_async(self, limit: int = 10) -> list[Example]: ...

# infrastructure/repositories/example_repository.py
class ExampleRepository(BaseRepository[Example], IExampleRepository):
    model = Example

    async def get_top_orders_async(self, limit: int = 10) -> list[Example]:
        result = await self.session.execute(
            self.queryable().order_by(Example.order.desc()).limit(limit)
        )
        return list(result.scalars().all())
```

---

## Secret Resolution

Connection strings are not hardcoded in `appsettings`. They are resolved at startup through the `PostgresqlConnectionManager` (from `pyboilerplate-connection`), which can pull credentials from environment variables, HashiCorp Vault, or other secret managers.

```python
# bootstrap.py
async def init_database(container: Container) -> None:
    pg_manager = container.postgres_manager()
    await pg_manager.fetch_secret()
    connection_string = pg_manager.get_connection_string()
    # data_context is built using this connection_string
```

This allows for runtime secret rotation and provider-agnostic credentials.

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Domain Layer](03-domain-layer.md)
- [Application Layer](05-application-layer.md)
- [External Connections](12-external-connections.md)
- [Configuration](10-configuration.md)

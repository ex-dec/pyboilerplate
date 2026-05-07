# Database Seeding

## Introduction

The boilerplate uses a structured **seeder pattern** to populate the database with initial reference data, default roles, permissions, and example records. Seeders are idempotent — they can run multiple times without producing duplicate data — and execute on every application startup via the FastAPI `lifespan` hook.

---

## Seeder Pattern Overview

```
┌──────────────────────────────────────────────────┐
│             AppSeederService                      │
│  (Orchestrates all seeders in dependency order)   │
└──────────────────┬───────────────────────────────┘
                   │
        ┌──────────┼──────────┬──────────────┐
        ▼          ▼          ▼              ▼
┌────────────┐ ┌────────┐ ┌─────────┐ ┌─────────────┐
│ MenuSeeder │ │ Role   │ │ Example │ │ Application │
│            │ │ Seeder │ │ Seeder  │ │ Seeder      │
└────────────┘ └────────┘ └─────────┘ └─────────────┘
```

Each seeder is a class that:

1. Receives `AsyncSession` (and optionally a `UserContext`) via DI
2. Implements an async `seed()` method
3. Uses `MERGE`-like upsert logic (insert or update by primary key) — **never** plain insert
4. Logs each operation via Loguru

---

## Directory Structure

```
application/
└── seeders/
    ├── __init__.py
    ├── i_seeder.py               # ISeeder protocol/interface
    ├── app_seeder_service.py     # Main orchestrator
    ├── menu_seeder.py
    ├── role_seeder.py
    ├── example_seeder.py
    └── application_seeder.py
```

**Module:** `pyboilerplate.{appcode}.application.seeders`

---

## ISeeder Protocol

```python
# application/seeders/i_seeder.py
from typing import Protocol


class ISeeder(Protocol):
    """All seeders must implement this protocol."""

    async def seed(self) -> None: ...
```

Using a `Protocol` (from `typing`) gives you structural typing — any class with an `async def seed(self) -> None` matches without explicit inheritance.

---

## Seeder Template

```python
# application/seeders/{entity}_seeder.py
from uuid import UUID
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from loguru import logger

from pyboilerplate.app015.domain.entities.example import Example


class ExampleSeeder:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def seed(self) -> None:
        await self._upsert(
            id=Example.EXAMPLE_DATA_GUID,
            name="Example Data",
            code=Example.EXAMPLE_DATA,
            description="Default seeded example",
            order=1,
        )
        await self._session.commit()

    async def _upsert(
        self,
        id: UUID,
        name: str,
        code: str,
        description: str = "",
        order: int = 0,
    ) -> None:
        existing = await self._session.get(Example, id)
        if existing is None:
            self._session.add(Example(
                id=id,
                name=name,
                code=code,
                description=description,
                order=order,
                created_by="seeder",
            ))
            logger.info(f"Seeded Example: {code}")
        else:
            existing.name = name
            existing.description = description
            existing.order = order
            existing.updated_by = "seeder"
            logger.debug(f"Updated Example: {code}")
```

---

## AppSeederService (Orchestrator)

The main orchestrator runs all seeders in the correct dependency order. Seeders that produce data referenced by other seeders must run first.

```python
# application/seeders/app_seeder_service.py
from sqlalchemy.ext.asyncio import AsyncSession
from loguru import logger

from pyboilerplate.app015.application.seeders.menu_seeder import MenuSeeder
from pyboilerplate.app015.application.seeders.role_seeder import RoleSeeder
from pyboilerplate.app015.application.seeders.example_seeder import ExampleSeeder
from pyboilerplate.app015.application.seeders.application_seeder import ApplicationSeeder
from pyboilerplate.shared.auth import ISynchronizeCache


class AppSeederService:
    def __init__(
        self,
        session: AsyncSession,
        sync_cache: ISynchronizeCache,
    ) -> None:
        self._session = session
        self._sync_cache = sync_cache

    async def seed(self) -> None:
        logger.info("Starting database seeding…")

        # Order matters: menus and roles first, then dependent data
        await MenuSeeder(self._session).seed()
        await RoleSeeder(self._session).seed()
        await ApplicationSeeder(self._session).seed()
        await ExampleSeeder(self._session).seed()

        # Refresh permission cache after seeding roles/permissions
        await self._sync_cache.clear_keys()
        await self._sync_cache.generate_role_keys()

        logger.info("Database seeding completed.")
```

---

## Wiring into Lifespan

Seeders run on application startup via the FastAPI `lifespan` context manager:

```python
# main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    container = app.state.container
    async with container.session_factory()() as session:
        seeder = container.app_seeder_service(session=session)
        await seeder.seed()
    yield
    await container.shutdown_resources()
```

> **Important:** Run seeders inside a fresh session, not the request-scoped one. Use a separate transaction for seeding to avoid leaking startup state into the first request.

---

## Idempotency Rules

1. **Always upsert by primary key** — never plain insert. Use the entity's hard-coded `EXAMPLE_DATA_GUID`-style constants from [03-domain-layer.md](./03-domain-layer.md).
2. **Update only mutable fields** — never overwrite `created_date` or `created_by` on an existing record.
3. **Log every operation** — use `logger.info` for new records, `logger.debug` for updates.
4. **Wrap in a single transaction** — call `session.commit()` once at the end of each seeder's `seed()` method.

---

## Disabling Seeders

For environments where seeding should not run (e.g., production with managed migration data), gate the seeder call:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    container = app.state.container
    settings = container.config()
    if settings.app_env != "production":
        async with container.session_factory()() as session:
            await container.app_seeder_service(session=session).seed()
    yield
```

---

## Related Documentation

- [Domain Layer](03-domain-layer.md) — Seed UUID constants
- [Application Layer](05-application-layer.md) — Service patterns
- [Authentication and Authorization](08-authentication-authorization.md) — Cache synchronization

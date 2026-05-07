---
name: pyboilerplate
description: Use when the user is building a Python backend on the pyboilerplate framework — a FastAPI + SQLAlchemy 2.0 + Pydantic v2 + Clean Architecture boilerplate (Domain / Infrastructure / Application / API layers, generic CRUD service & repository, dynamic query builder, JWT + Keycloak auth with RBAC, BaseAppException hierarchy, BaseRequest/BaseResponse envelopes, dependency-injector, Alembic, Postgres + Redis). Trigger when the user asks to add a new entity / CRUD feature / endpoint, scaffold a service or repository, generate DTOs (Dto / Param / Request), wire dependency injection, write a seeder, raise framework exceptions, build pagination with the dynamic filter/sort operators, set up RBAC permissions (page+event), or refactor existing code to follow the framework's naming conventions and layered architecture. Also trigger for any mention of `pyboilerplate`, `BaseEntity`, `BaseCrudService`, `BaseRepository`, `UnitOfWork`, `IExampleService`, `ExampleParam`, `ExampleDto`, `ItemCountResponse`, `PaginationQuery`, `BaseAppException`, `dbs015_*` table names, or the `pyboilerplate.{appcode}.{layer}.{feature}` module path.
---

# pyboilerplate

A Python backend framework built on **FastAPI + SQLAlchemy 2.0 (async) + Pydantic v2** that enforces **Clean Architecture** (Domain / Infrastructure / Application / API), generic CRUD via a typed `BaseRepository` / `BaseCrudService`, a dynamic filter/sort/pagination query builder, JWT + Keycloak authentication with role-based access control, and a standardized request/response envelope.

This skill lets you scaffold features for a `pyboilerplate` project that match its conventions exactly — file names, folder structure, class hierarchy, naming patterns, exception types, and DI wiring.

---

## When to use this skill

Use this skill whenever the user is working inside (or scaffolding) a `pyboilerplate` project. Concretely:

- "Add a new entity" / "create CRUD for X" / "scaffold a {Feature} module"
- "Build a service / repository / router for X"
- "Write DTOs for X" (Dto, Param, Request, PaginationDto)
- "Add an endpoint" or "wire up RBAC" with page+event permissions
- "Write a seeder for X"
- "Raise a NotFound / Conflict / Forbidden in the right place"
- "Add a paginated list with filters and sorts"
- "Wire X into the DI container" (dependency-injector)
- "Generate an Alembic migration for X"
- The user mentions any of: `BaseEntity`, `BaseRepository`, `BaseCrudService`, `UnitOfWork`, `BaseAppException`, `BaseRequest`, `BaseResponse`, `PaginationQuery`, `ItemCountResponse`, `pyboilerplate.shared.*`, `dbs{appcode}_*` tables, the `pyboilerplate.{appcode}.{layer}.{feature}` module path.

If a request is generic Python/FastAPI/SQLAlchemy work that isn't using these patterns, this skill doesn't apply.

---

## Architecture in one screen

```
api/                     ← FastAPI routers, middlewares, request models
  ↓ depends on
application/             ← services, interfaces, DTOs, seeders
  ↓ depends on
infrastructure/          ← SQLAlchemy session, repositories, UnitOfWork
  ↓ depends on
domain/                  ← entities (SQLAlchemy 2.0 declarative)
shared/                  ← cross-cutting: auth, exceptions, query_builder,
                            connections, request_response, validation, config
```

**Dependency direction is always inward.** Domain knows nothing about Infrastructure. Application knows nothing about API.

---

## Project layout (memorize this)

```
src/pyboilerplate/{appcode}/
├── main.py                    # FastAPI app + lifespan
├── bootstrap.py               # dependency-injector Container
├── api/
│   ├── routers/               # *_router.py — FastAPI APIRouter modules
│   ├── middlewares/
│   ├── dependencies/          # auth.py (require_permission, set_page, etc.)
│   └── models/{feature}/      # *_request.py — Pydantic request models
├── application/
│   ├── interfaces/
│   │   ├── repositories/      # i_*_repository.py — Protocol classes
│   │   └── services/          # i_*_service.py
│   ├── services/              # *_service.py
│   ├── dtos/{feature}/        # *_dto.py, *_pagination_dto.py, *_param.py
│   └── seeders/               # *_seeder.py + app_seeder_service.py
├── domain/
│   └── entities/              # *.py — SQLAlchemy declarative models
├── infrastructure/
│   ├── data_context/context.py
│   ├── repositories/          # *_repository.py
│   └── unit_of_work.py
└── shared/                    # framework internals — usually don't edit
    ├── auth/ common/ config/ connections/ exceptions/
    ├── query_builder/ request_response/ validation/
```

---

## Naming rules — apply without exception

| Element            | Convention             | Example                           |
| ------------------ | ---------------------- | --------------------------------- |
| Module / file      | `snake_case`           | `example_service.py`              |
| Class              | `PascalCase`           | `ExampleService`                  |
| Function / method  | `snake_case`           | `get_pagination_async`            |
| Constant           | `UPPER_SNAKE_CASE`     | `EXAMPLE_DATA_GUID`               |
| Protocol/Interface | `IPascalCase`          | `IExampleService` (uses `Protocol`) |
| Domain entity      | `PascalCase`           | `Example`                         |
| Pydantic detail DTO| `PascalCaseDto`        | `ExampleDto`                      |
| Pydantic list DTO  | `PascalCasePaginationDto` | `ExamplePaginationDto`         |
| Service input DTO  | `PascalCaseParam`      | `ExampleParam`                    |
| API request model  | `PascalCaseRequest`    | `ExampleRequest`                  |
| Repository class   | `PascalCaseRepository` | `ExampleRepository`               |
| Service class      | `PascalCaseService`    | `ExampleService`                  |
| Seeder class       | `PascalCaseSeeder`     | `ExampleSeeder`                   |
| DB table           | `dbs{appcode}_{name}`  | `dbs015_example`                  |
| DB column          | `{entity}_{property}`  | `example_name`, `example_isactive`|
| FK column          | `{entity}_{rel}id`     | `orderline_productid`             |
| Index name         | `ix_{entity}_{cols}`   | `ix_example_active_code`          |
| Module path        | `pyboilerplate.{appcode}.{layer}.{feature}` | `pyboilerplate.app015.application.services` |
| Async method       | suffix `_async`        | `get_async`, `create_async`       |

**The `_async` suffix is mandatory** on all I/O methods, even though Python doesn't require it. It mirrors the .NET sibling framework's convention and makes call sites self-documenting.

---

## Entity template (Domain layer)

Every entity inherits from `BaseEntity` (in `pyboilerplate.shared.common.entities`) and **must override the audit columns with explicit DB column names** to follow the `{entity}_{property}` convention:

```python
# domain/entities/{entity}.py
from datetime import datetime, timezone
from uuid import UUID
from uuid_utils.compat import uuid7
from sqlalchemy import String, Boolean, DateTime, Index
from sqlalchemy.orm import Mapped, mapped_column

from pyboilerplate.shared.common.entities import BaseEntity


class Example(BaseEntity):
    __tablename__ = "dbs{appcode}_example"
    __table_args__ = (
        Index("ix_example_active_code", "is_active", "code"),
    )

    id: Mapped[UUID] = mapped_column("example_id", primary_key=True, default=uuid7)
    name: Mapped[str] = mapped_column("example_name", String(255), default="")
    code: Mapped[str] = mapped_column("example_code", String(255), default="")
    is_active: Mapped[bool] = mapped_column("example_isactive", Boolean, default=True)

    created_date: Mapped[datetime] = mapped_column(
        "example_createddate", DateTime(timezone=True),
        default=lambda: datetime.now(timezone.utc),
    )
    updated_date: Mapped[datetime | None] = mapped_column(
        "example_updateddate", DateTime(timezone=True), nullable=True,
    )
    deleted_date: Mapped[datetime | None] = mapped_column(
        "example_deleteddate", DateTime(timezone=True), nullable=True,
    )
    created_by: Mapped[str | None] = mapped_column("example_createdby", String(255), nullable=True)
    updated_by: Mapped[str | None] = mapped_column("example_updatedby", String(255), nullable=True)
    deleted_by: Mapped[str | None] = mapped_column("example_deletedby", String(255), nullable=True)

    # Project-specific fields below — same naming pattern
    description: Mapped[str] = mapped_column("example_description", String, default="")
```

**Use `uuid7`** (from `uuid_utils.compat`), never `uuid4`. UUIDv7 is time-ordered and dramatically better for B-tree index locality.

For seed data, declare class-level constants:

```python
class Example(BaseEntity):
    ...
    EXAMPLE_DATA: str = "example_data"
    EXAMPLE_DATA_GUID: UUID = UUID("019c198e-b59a-77dd-bb80-8cd6a3a6958e")
```

---

## DTO trio (Application layer)

Every feature gets three DTOs, one file each, under `application/dtos/{feature}/`:

| File                          | Purpose                                | Audience           |
| ----------------------------- | -------------------------------------- | ------------------ |
| `{feature}_dto.py`            | Detail response (full object)          | API → client       |
| `{feature}_pagination_dto.py` | Lightweight list-row representation    | API → client (list)|
| `{feature}_param.py`          | Service input (carries audit fields)   | Router → service   |

Use `model_validate(entity, from_attributes=True)` to convert from a SQLAlchemy entity.

**Param DTOs always carry `created_by` / `updated_by`** so the router can stamp them from the JWT before calling the service.

---

## Service template (Application layer)

```python
# application/services/example_service.py
from datetime import datetime, timezone
from uuid import UUID
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from pyboilerplate.app015.application.dtos.example.example_dto import ExampleDto
from pyboilerplate.app015.application.dtos.example.example_pagination_dto import ExamplePaginationDto
from pyboilerplate.app015.application.dtos.example.example_param import ExampleParam
from pyboilerplate.app015.application.interfaces.repositories.i_example_repository import IExampleRepository
from pyboilerplate.app015.application.interfaces.services.i_example_service import IExampleService
from pyboilerplate.app015.domain.entities.example import Example
from pyboilerplate.shared.common.services import BaseCrudService
from pyboilerplate.shared.exceptions import NotFoundException, ConflictException
from pyboilerplate.shared.query_builder import QueryBuilder
from pyboilerplate.shared.request_response import PaginationQuery, ItemCountResponse


class ExampleService(BaseCrudService[Example], IExampleService):
    def __init__(
        self,
        session: AsyncSession,
        repo: IExampleRepository,
        query_builder: QueryBuilder,
    ) -> None:
        super().__init__(session=session, repo=repo, query_builder=query_builder)
        self._repo = repo

    async def get_pagination_async(
        self, query: PaginationQuery,
    ) -> ItemCountResponse[ExamplePaginationDto]:
        stmt = select(Example).where(Example.is_active.is_(True))
        return await self._query_builder.build_pagination(
            query, stmt, model=Example, dto=ExamplePaginationDto, session=self._session,
        )

    async def get_async(self, id: UUID) -> ExampleDto:
        entity = await self._repo.get_async(id)
        if entity is None or not entity.is_active:
            raise NotFoundException(f"Example with id={id} not found")
        return ExampleDto.model_validate(entity, from_attributes=True)

    # create_async / update_async / delete_async follow the same shape
```

Service rules:

- Soft delete only: set `is_active = False` and stamp `deleted_date`/`deleted_by`. Never use `session.delete()`.
- Always check existence + raise `NotFoundException` before mutating.
- Validate uniqueness/business rules, then raise `ConflictException` (or a `BadRequestException` subclass).
- Stamp `updated_date = datetime.now(timezone.utc)` on every update.

---

## Repository template (Infrastructure layer)

```python
# infrastructure/repositories/example_repository.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from pyboilerplate.app015.application.interfaces.repositories.i_example_repository import IExampleRepository
from pyboilerplate.app015.domain.entities.example import Example
from pyboilerplate.shared.common.repositories import BaseRepository


class ExampleRepository(BaseRepository[Example], IExampleRepository):
    model = Example

    def __init__(self, session: AsyncSession) -> None:
        super().__init__(session)

    async def get_by_code_async(self, code: str) -> Example | None:
        stmt = select(Example).where(Example.code == code, Example.is_active.is_(True))
        return await self._session.scalar(stmt)
```

Repositories should expose **typed query methods**, not raw `Select` objects. Keep SQL details inside the repo.

---

## Router template (API layer)

```python
# api/routers/example_router.py
from uuid import UUID
from fastapi import APIRouter, Depends
from dependency_injector.wiring import inject, Provide

from pyboilerplate.app015.api.models.example.example_request import ExampleRequest
from pyboilerplate.app015.application.dtos.example.example_param import ExampleParam
from pyboilerplate.app015.application.interfaces.services.i_example_service import IExampleService
from pyboilerplate.app015.bootstrap import Container
from pyboilerplate.shared.auth.dependencies import (
    private_scope, set_page, require_permission, current_user_name,
)
from pyboilerplate.shared.request_response import BaseRequest, PaginationQuery, response_helper


PAGE = "example"

router = APIRouter(
    prefix="/api/v1/example",
    tags=["example"],
    dependencies=[Depends(private_scope), Depends(set_page(PAGE, "Example Management"))],
)


@router.post("/pagination", dependencies=[Depends(require_permission(PAGE, "view"))])
@inject
async def get_pagination(
    request: BaseRequest[PaginationQuery],
    service: IExampleService = Depends(Provide[Container.example_service]),
):
    response = await service.get_pagination_async(request.data)
    return response_helper.success(response, "Get paginated successfully")


@router.post("", dependencies=[Depends(require_permission(PAGE, "upsert"))])
@inject
async def create(
    request: BaseRequest[ExampleRequest],
    name: str = Depends(current_user_name),
    service: IExampleService = Depends(Provide[Container.example_service]),
):
    param = ExampleParam.model_validate(request.data.model_dump())
    param.created_by = name
    response = await service.create_async(param)
    return response_helper.success(response, "Create data successfully")
```

Routing rules:

- Resource paths are **singular**, lowercase: `/api/v1/example`, not `/examples`.
- Pagination uses **POST** (body carries filter/sort/page spec): `/api/v1/{resource}/pagination`.
- RBAC is wired via two dependencies:
  - **Router-level** `set_page(page_code, display_name)` declares which page this router represents.
  - **Endpoint-level** `require_permission(page_code, event_code)` declares which event is required.
- Standard event codes: `view`, `upsert`, `delete`. Add custom ones (`approve`, `export`) per feature.

---

## Request/Response envelope

Every request body is `BaseRequest[T]`:

```json
{
  "data": { /* the typed payload */ },
  "options": { "rollback_on_failure": true }
}
```

Every successful response is shaped by `response_helper.success(...)`:

```json
{
  "success": true,
  "code": "200",
  "message": "...",
  "data": { /* DTO or ItemCountResponse */ },
  "info": { "request_id": "...", "server_time_ms": 18 },
  "error": null
}
```

Pagination responses wrap `ItemCountResponse[DtoT]` inside `data`. Don't invent custom envelopes.

---

## Exception hierarchy — raise the right one

All custom exceptions inherit from `BaseAppException` (in `pyboilerplate.shared.exceptions`). The global handler converts them to `BaseResponse` with the right HTTP status. **Never raise `HTTPException`** — always raise a domain exception so the error code is consistent.

| Raise this                            | When                                | HTTP | Code                  |
| ------------------------------------- | ----------------------------------- | ---- | --------------------- |
| `BadRequestException`                 | Bad input not covered by Pydantic   | 400  | `ERR-400-BADREQ`      |
| `ValidationException`                 | Manual validation failure           | 400  | `ERR-400-VALIDATION`  |
| `UnauthorizedException`               | No / invalid token                  | 401  | `ERR-401-UNAUTHZ`     |
| `ForbiddenException`                  | Authenticated but lacks permission  | 403  | `ERR-403-FORBID`      |
| `NotFoundException`                   | Entity doesn't exist or is soft-deleted | 404 | `ERR-404-NOTFOUND`   |
| `ConflictException`                   | Unique violation, FK violation, business conflict | 409 | `ERR-409-CONFLICT` |
| `PostgresUniqueViolationException`    | Translated from `IntegrityError`    | 409  | `ERR-409-PG-UNIQUE`   |
| `PostgresForeignKeyViolationException`| Translated from `IntegrityError`    | 409  | `ERR-409-PG-FK`       |
| `TooManyRequestsException`            | Rate limit                          | 429  | `ERR-429-RATELIMIT`   |
| `InternalServerErrorException`        | Last resort                         | 500  | `ERR-500-INTERNAL`    |

For project-specific cases, **subclass the closest base** and pin a custom `code`:

```python
class InsufficientStockException(BadRequestException):
    code = "ERR-400-STOCK"
    description = "Insufficient stock to fulfill request"
```

---

## Pagination filter operators

The query builder accepts these operators inside `PaginationQuery.filters[].operator`. Don't invent new ones — the boilerplate maps each to a SQLAlchemy expression internally.

```
eq, neq, gt, gte, lt, lte,
cn (contains, ILIKE), nc, bw (begins with), ew (ends with),
in, ni,
isnull, notnull,
between, nbetween
```

`cn`/`bw`/`ew` are case-insensitive (`ILIKE`). For `in`/`ni`/`between`, `value` must be a list.

Dot-notation (`category.name`) works for related columns **only if** the underlying `Select` joins that relationship.

---

## Adding a feature — the canonical sequence

When the user asks "add a new entity / CRUD for {Feature}", produce files in this order, mirroring the dependency direction:

1. `domain/entities/{feature}.py` — entity
2. Generate Alembic migration: `uv run alembic revision --autogenerate -m "create_{feature}_table"`
3. `application/interfaces/repositories/i_{feature}_repository.py`
4. `infrastructure/repositories/{feature}_repository.py`
5. `application/dtos/{feature}/{feature}_dto.py`
6. `application/dtos/{feature}/{feature}_pagination_dto.py`
7. `application/dtos/{feature}/{feature}_param.py`
8. `application/interfaces/services/i_{feature}_service.py`
9. `application/services/{feature}_service.py`
10. `api/models/{feature}/{feature}_request.py`
11. `api/routers/{feature}_router.py`
12. (optional) `application/seeders/{feature}_seeder.py`
13. Register repo + service in `bootstrap.py`'s `Container`
14. `app.include_router(...)` and `container.wire(...)` in `main.py`

When generating, **don't ask which steps to do** — produce all files unless the user explicitly scopes the task ("just the entity", "skip the seeder"). For step 2 (migration), generate the Alembic command, don't fabricate the migration file.

See `docs/17-step-by-step-guide.md` in the project for a fully worked `Product` example.

---

## DI wiring

The project uses `dependency-injector`. Add new components to the `Container` in `bootstrap.py`:

```python
class Container(containers.DeclarativeContainer):
    config = providers.Configuration()

    # Per-request session (resolved via context)
    session_provider = providers.Dependency()

    # Repositories — Factory (per-request)
    example_repository = providers.Factory(
        ExampleRepository, session=session_provider,
    )

    # Services — Factory (per-request)
    example_service = providers.Factory(
        ExampleService,
        session=session_provider,
        repo=example_repository,
        query_builder=query_builder,
    )
```

Then in `main.py` after creating the app:

```python
container.wire(modules=[
    "pyboilerplate.app015.api.routers.example_router",
    "pyboilerplate.app015.api.routers.product_router",
])
```

`Singleton` for connection managers and stateless services. `Factory` for anything that needs the request-scoped session or carries per-request state.

---

## Common mistakes to actively avoid

These are the failure modes most likely to slip through. Reject them in your own output and call them out if the user's existing code has them.

- **Hard delete.** Never `session.delete(entity)`. Always soft delete via `is_active = False`.
- **`uuid4` for IDs.** Use `uuid_utils.compat.uuid7`. UUIDv7 is the project standard.
- **`HTTPException` in endpoints.** Raise a `BaseAppException` subclass instead.
- **Pluralized resource paths.** It's `/api/v1/example`, not `/examples`.
- **GET for pagination.** Always POST `/{resource}/pagination` because the body carries filter/sort.
- **Skipping `_async` suffix.** Every I/O method ends with `_async`.
- **Snake-case columns without entity prefix.** `example_isactive`, not `is_active`, in the DB.
- **DTOs without `from_attributes=True`.** When converting from a SQLAlchemy entity, always pass `from_attributes=True` to `model_validate`.
- **Re-raising `IntegrityError` as 500.** Translate to `PostgresUniqueViolationException` / `PostgresForeignKeyViolationException` in `UnitOfWork.commit()`.
- **Forgetting to stamp audit fields.** `created_by` on create, `updated_by` + `updated_date` on update, `deleted_by` + `deleted_date` on soft delete.
- **Forgetting `container.wire(...)`.** `@inject` does nothing without the wire call referencing the router module.

---

## Reference

The skill ships alongside detailed framework documentation under `docs/`. Read these when an answer requires more detail than this file provides:

- `docs/01-overview.md` — full architecture and tech stack
- `docs/02-project-setup.md` — environment, `pyproject.toml`, lifespan flow
- `docs/03-domain-layer.md` — entity rules + `BaseEntity`
- `docs/04-infrastructure-layer.md` — DbContext, `BaseRepository`, `UnitOfWork`
- `docs/05-application-layer.md` — services, DTOs, seeders
- `docs/06-api-layer.md` — routers, dependencies
- `docs/07-dependency-injection.md` — Container patterns
- `docs/08-authentication-authorization.md` — JWT, Keycloak, RBAC
- `docs/09-middleware-pipeline.md` — middleware order
- `docs/10-configuration.md` — `pydantic-settings` + nested env vars
- `docs/11-database-seeding.md` — idempotent seeders
- `docs/12-external-connections.md` — Postgres + Redis managers
- `docs/13-request-response-patterns.md` — `BaseRequest` / `BaseResponse`
- `docs/14-validation.md` — Pydantic + custom validators
- `docs/15-error-handling.md` — exception hierarchy + handlers
- `docs/16-query-builder.md` — operators, dot-notation
- `docs/17-step-by-step-guide.md` — fully worked `Product` example
- `docs/18-naming-conventions.md` — naming source of truth

# Application Layer

## Introduction

The Application layer contains all business logic, service interfaces (Protocols), service implementations, and Data Transfer Objects (DTOs). It acts as the intermediary between the API layer (routers) and the Infrastructure layer (repositories/database). The boilerplate provides powerful generic base classes from `pyboilerplate-common` that automate standard CRUD operations.

---

## Directory Structure

```
application/
├── dtos/                              # Data Transfer Objects (Pydantic)
│   ├── example/
│   │   ├── example_dto.py             # Detail response DTO
│   │   ├── example_pagination_dto.py  # Pagination item DTO
│   │   └── example_param.py           # Create/update parameter DTO
│   └── {feature}/
│       ├── {feature}_dto.py
│       ├── {feature}_pagination_dto.py
│       └── {feature}_param.py
├── interfaces/
│   ├── repositories/
│   │   └── i_example_repository.py
│   └── services/
│       └── i_example_service.py
├── services/
│   ├── example_service.py             # Standard CRUD service
│   ├── auth_service.py                # Non-CRUD service
│   ├── file_service.py                # Non-CRUD service
│   └── {feature}_service.py
└── seeders/
    ├── app_seeder_service.py          # Main seeder orchestrator
    └── example_seeder.py              # Entity-specific seed data
```

**Module path:**

- `pyboilerplate.{appcode}.application.dtos.{feature}`
- `pyboilerplate.{appcode}.application.interfaces.services`
- `pyboilerplate.{appcode}.application.interfaces.repositories`
- `pyboilerplate.{appcode}.application.services`
- `pyboilerplate.{appcode}.application.seeders`

---

## Service Patterns

The boilerplate offers two base service classes from `pyboilerplate-common`:

### 1. `BaseCrudService` — For Standard CRUD Entities

Used when the entity needs standard Create, Read, Update, Delete, and Pagination operations.

```python
# pyboilerplate/shared/common/base_crud_service.py
from datetime import datetime, timezone
from typing import Generic, TypeVar
from uuid import UUID

from pydantic import BaseModel

from .base_entity import BaseEntity
from .base_repository import BaseRepository
from .user_context import UserContext
from ..exceptions import NotFoundException
from ..query_builder import (
    ExpressionBuilder,
    PaginationQuery,
    ItemCountResponse,
)

ModelT = TypeVar("ModelT", bound=BaseEntity)
ReadDtoT = TypeVar("ReadDtoT", bound=BaseModel)
ParamDtoT = TypeVar("ParamDtoT", bound=BaseModel)
PageDtoT = TypeVar("PageDtoT", bound=BaseModel)


class BaseCrudService(Generic[ModelT, ReadDtoT, ParamDtoT, PageDtoT]):
    """Generic CRUD service. Concrete services declare four type args:

    - ModelT:    the SQLAlchemy entity
    - ReadDtoT:  detail response DTO
    - ParamDtoT: create/update parameter DTO
    - PageDtoT:  pagination row DTO
    """
    model: type[ModelT]
    read_dto: type[ReadDtoT]
    param_dto: type[ParamDtoT]
    page_dto: type[PageDtoT]

    def __init__(
        self,
        repo: BaseRepository[ModelT],
        user_context: UserContext,
        query_builder: ExpressionBuilder,
    ) -> None:
        self.repo = repo
        self.user_context = user_context
        self.query_builder = query_builder

    async def get_async(self, id: UUID) -> ReadDtoT:
        entity = await self.repo.get_async(id)
        if entity is None:
            raise NotFoundException(f"{self.model.__name__} not found.")
        return self.read_dto.model_validate(entity, from_attributes=True)

    async def get_paginated_async(
        self, query: PaginationQuery
    ) -> ItemCountResponse[PageDtoT]:
        result = await self.query_builder.build_pagination_query(
            query, self.repo.queryable(), self.model, self.repo.session
        )
        items = [
            self.page_dto.model_validate(e, from_attributes=True)
            for e in result.items
        ]
        return ItemCountResponse(items=items, count=result.count)

    async def create_async(self, param: ParamDtoT) -> ReadDtoT:
        entity = self.model(**param.model_dump())
        entity.created_by = self.user_context.name
        entity = await self.repo.create_async(entity)
        return self.read_dto.model_validate(entity, from_attributes=True)

    async def update_async(self, id: UUID, param: ParamDtoT) -> ReadDtoT:
        entity = await self.repo.get_async(id)
        if entity is None:
            raise NotFoundException(f"{self.model.__name__} not found.")
        for field, value in param.model_dump(exclude_unset=True).items():
            setattr(entity, field, value)
        entity.updated_by = self.user_context.name
        entity = await self.repo.update_async(entity)
        return self.read_dto.model_validate(entity, from_attributes=True)

    async def delete_async(self, id: UUID) -> None:
        entity = await self.repo.get_async(id)
        if entity is None:
            raise NotFoundException(f"{self.model.__name__} not found.")
        entity.deleted_by = self.user_context.name
        await self.repo.delete_async(entity)
```

### 2. `BaseCrudTransactionService` — For Multi-Entity Transactions

Used when an operation spans multiple repositories that must commit/rollback together. It accepts a `UnitOfWork` and exposes `transaction()` context manager.

---

## Service Interfaces (Protocols)

```python
# application/interfaces/services/i_example_service.py
from typing import Protocol
from uuid import UUID

from pyboilerplate.shared.common.interfaces import IBaseCrudService
from pyboilerplate.app015.application.dtos.example.example_dto import ExampleDTO
from pyboilerplate.app015.application.dtos.example.example_pagination_dto import (
    ExamplePaginationDTO,
)
from pyboilerplate.app015.application.dtos.example.example_param import ExampleParam


class IExampleService(
    IBaseCrudService[ExampleDTO, ExampleParam, ExamplePaginationDTO],
    Protocol,
):
    """Service contract for Example. Inherits standard CRUD."""
    pass
```

---

## Service Implementation

```python
# application/services/example_service.py
from pyboilerplate.shared.common.base_crud_service import BaseCrudService
from pyboilerplate.app015.application.dtos.example.example_dto import ExampleDTO
from pyboilerplate.app015.application.dtos.example.example_pagination_dto import (
    ExamplePaginationDTO,
)
from pyboilerplate.app015.application.dtos.example.example_param import ExampleParam
from pyboilerplate.app015.application.interfaces.services.i_example_service import (
    IExampleService,
)
from pyboilerplate.app015.domain.entities.example import Example


class ExampleService(
    BaseCrudService[Example, ExampleDTO, ExampleParam, ExamplePaginationDTO],
    IExampleService,
):
    model = Example
    read_dto = ExampleDTO
    param_dto = ExampleParam
    page_dto = ExamplePaginationDTO
```

> **Just six lines for a complete CRUD service.** Generic typing handles the rest.

---

## DTOs (Data Transfer Objects)

DTOs are Pydantic models. They serve three purposes per feature:

### 1. Read DTO — Detail Response

```python
# application/dtos/example/example_dto.py
from datetime import datetime
from uuid import UUID

from pydantic import BaseModel, ConfigDict


class ExampleDTO(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    name: str
    code: str
    description: str
    order: int
    is_active: bool
    created_date: datetime
    updated_date: datetime | None = None
    created_by: str | None = None
    updated_by: str | None = None
```

### 2. Pagination DTO — List Row

A leaner version for list endpoints, omitting heavy fields:

```python
# application/dtos/example/example_pagination_dto.py
from datetime import datetime
from uuid import UUID

from pydantic import BaseModel, ConfigDict


class ExamplePaginationDTO(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    name: str
    code: str
    order: int
    is_active: bool
    created_date: datetime
```

### 3. Param DTO — Create / Update Input

The same model is reused for both create and update; PATCH-style updates work via `model_dump(exclude_unset=True)`:

```python
# application/dtos/example/example_param.py
from pydantic import BaseModel, Field


class ExampleParam(BaseModel):
    name: str = Field(min_length=1, max_length=255)
    code: str = Field(min_length=1, max_length=255)
    description: str = ""
    order: int = 0
```

---

## Non-CRUD Services

Services that don't fit the CRUD pattern (e.g., `AuthService`, `FileService`) are written from scratch. They still use the `UserContext` and the relevant repositories.

```python
# application/services/auth_service.py
from typing import Protocol

from pyboilerplate.shared.auth import IJwtService, KeycloakClient


class IAuthService(Protocol):
    async def exchange_code_async(self, code: str, platform: str) -> dict: ...


class AuthService(IAuthService):
    def __init__(
        self,
        jwt_service: IJwtService,
        keycloak: KeycloakClient,
        user_repo: IUserRepository,
    ) -> None:
        self.jwt = jwt_service
        self.keycloak = keycloak
        self.user_repo = user_repo

    async def exchange_code_async(self, code: str, platform: str) -> dict:
        kc_token = await self.keycloak.exchange_code(code, platform)
        user_info = await self.keycloak.get_user_info(kc_token.access_token)
        user = await self.user_repo.upsert_from_keycloak_async(user_info)
        token = await self.jwt.generate_token({...})
        return {"access_token": token, "roles": [r.code for r in user.roles]}
```

---

## Seeders

Seeders are idempotent functions that ensure required reference data exists in the database. They run during application startup.

### Per-Entity Seeder

```python
# application/seeders/example_seeder.py
from sqlalchemy.ext.asyncio import AsyncSession

from pyboilerplate.app015.domain.entities.example import Example


async def seed_examples(session: AsyncSession) -> None:
    existing = await session.get(Example, Example.EXAMPLE_DATA_ID)
    if existing is not None:
        return

    session.add(Example(
        id=Example.EXAMPLE_DATA_ID,
        name="Example Data",
        code=Example.EXAMPLE_DATA,
        description="Reference seed data",
        order=0,
    ))
    await session.flush()
```

### Orchestrator

```python
# application/seeders/app_seeder_service.py
from sqlalchemy.ext.asyncio import AsyncSession

from .example_seeder import seed_examples


class AppSeederService:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def seed_all(self) -> None:
        async with self.session.begin():
            await seed_examples(self.session)
            # await seed_other(self.session)
```

The orchestrator is invoked from the FastAPI `lifespan` startup phase.

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Domain Layer](03-domain-layer.md)
- [Infrastructure Layer](04-infrastructure-layer.md)
- [API Layer](06-api-layer.md)
- [Database Seeding](11-database-seeding.md)
- [Request/Response Patterns](13-request-response-patterns.md)

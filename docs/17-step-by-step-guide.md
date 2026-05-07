# Step-by-Step Guide: Adding a New CRUD Feature

## Introduction

This guide walks through every file you need to create (or touch) when adding a new CRUD feature to a `pyboilerplate` project, in the exact order that satisfies the dependency direction of Clean Architecture: **Domain → Infrastructure → Application → API**.

We'll use a worked example — adding a `Product` entity with all five standard CRUD endpoints — to make every step concrete.

---

## Checklist

| # | File                                                                            | Layer          |
| - | ------------------------------------------------------------------------------- | -------------- |
| 1 | `domain/entities/product.py`                                                    | Domain         |
| 2 | Alembic migration                                                               | Infrastructure |
| 3 | `application/interfaces/repositories/i_product_repository.py`                   | Application    |
| 4 | `infrastructure/repositories/product_repository.py`                             | Infrastructure |
| 5 | `application/dtos/product/product_dto.py`                                       | Application    |
| 6 | `application/dtos/product/product_pagination_dto.py`                            | Application    |
| 7 | `application/dtos/product/product_param.py`                                     | Application    |
| 8 | `application/interfaces/services/i_product_service.py`                          | Application    |
| 9 | `application/services/product_service.py`                                       | Application    |
| 10| `api/models/product/product_request.py`                                         | API            |
| 11| `api/routers/product_router.py`                                                 | API            |
| 12| `application/seeders/product_seeder.py` (optional)                              | Application    |
| 13| Register everything in `bootstrap.py` and `main.py`                             | Bootstrap      |

---

## Step 1 — Domain Entity

```python
# domain/entities/product.py
from datetime import datetime, timezone
from uuid import UUID
from uuid_utils.compat import uuid7
from sqlalchemy import String, Boolean, DateTime, Numeric, Index
from sqlalchemy.orm import Mapped, mapped_column

from pyboilerplate.shared.common.entities import BaseEntity


class Product(BaseEntity):
    __tablename__ = "dbs015_product"
    __table_args__ = (
        Index("ix_product_active_code", "is_active", "code"),
    )

    id: Mapped[UUID] = mapped_column("product_id", primary_key=True, default=uuid7)
    name: Mapped[str] = mapped_column("product_name", String(255), default="")
    code: Mapped[str] = mapped_column("product_code", String(255), default="")
    description: Mapped[str] = mapped_column("product_description", String, default="")
    price: Mapped[float] = mapped_column("product_price", Numeric(18, 2), default=0)
    stock: Mapped[int] = mapped_column("product_stock", default=0)

    is_active: Mapped[bool] = mapped_column("product_isactive", Boolean, default=True)
    created_date: Mapped[datetime] = mapped_column(
        "product_createddate", DateTime(timezone=True), default=lambda: datetime.now(timezone.utc),
    )
    updated_date: Mapped[datetime | None] = mapped_column(
        "product_updateddate", DateTime(timezone=True), nullable=True,
    )
    deleted_date: Mapped[datetime | None] = mapped_column(
        "product_deleteddate", DateTime(timezone=True), nullable=True,
    )
    created_by: Mapped[str | None] = mapped_column("product_createdby", String(255), nullable=True)
    updated_by: Mapped[str | None] = mapped_column("product_updatedby", String(255), nullable=True)
    deleted_by: Mapped[str | None] = mapped_column("product_deletedby", String(255), nullable=True)
```

---

## Step 2 — Alembic Migration

```bash
uv run alembic revision --autogenerate -m "create_product_table"
uv run alembic upgrade head
```

Inspect the generated migration before running. Adjust column types (especially `Numeric` precision) if needed.

---

## Step 3 — Repository Interface

```python
# application/interfaces/repositories/i_product_repository.py
from typing import Protocol
from uuid import UUID

from pyboilerplate.app015.domain.entities.product import Product
from pyboilerplate.shared.common.repositories import IBaseRepository


class IProductRepository(IBaseRepository[Product], Protocol):
    async def get_by_code_async(self, code: str) -> Product | None: ...
    async def exists_by_code_async(self, code: str) -> bool: ...
```

> The interface inherits the standard CRUD methods from `IBaseRepository[Product]` and adds `Product`-specific lookups.

---

## Step 4 — Repository Implementation

```python
# infrastructure/repositories/product_repository.py
from uuid import UUID
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from pyboilerplate.app015.application.interfaces.repositories.i_product_repository import IProductRepository
from pyboilerplate.app015.domain.entities.product import Product
from pyboilerplate.shared.common.repositories import BaseRepository


class ProductRepository(BaseRepository[Product], IProductRepository):
    model = Product

    def __init__(self, session: AsyncSession) -> None:
        super().__init__(session)

    async def get_by_code_async(self, code: str) -> Product | None:
        stmt = select(Product).where(Product.code == code, Product.is_active.is_(True))
        return await self._session.scalar(stmt)

    async def exists_by_code_async(self, code: str) -> bool:
        return (await self.get_by_code_async(code)) is not None
```

---

## Steps 5–7 — DTOs

### Detail DTO

```python
# application/dtos/product/product_dto.py
from datetime import datetime
from uuid import UUID
from pydantic import BaseModel


class ProductDto(BaseModel):
    id: UUID
    name: str
    code: str
    description: str
    price: float
    stock: int
    is_active: bool
    created_date: datetime
    updated_date: datetime | None = None
```

### Pagination Item DTO

```python
# application/dtos/product/product_pagination_dto.py
from uuid import UUID
from pydantic import BaseModel


class ProductPaginationDto(BaseModel):
    id: UUID
    name: str
    code: str
    price: float
    stock: int
    is_active: bool
```

### Param DTO

```python
# application/dtos/product/product_param.py
from pydantic import BaseModel


class ProductParam(BaseModel):
    name: str
    code: str
    description: str = ""
    price: float = 0.0
    stock: int = 0
    is_active: bool = True
    created_by: str | None = None
    updated_by: str | None = None
```

---

## Step 8 — Service Interface

```python
# application/interfaces/services/i_product_service.py
from typing import Protocol
from uuid import UUID

from pyboilerplate.app015.application.dtos.product.product_dto import ProductDto
from pyboilerplate.app015.application.dtos.product.product_pagination_dto import ProductPaginationDto
from pyboilerplate.app015.application.dtos.product.product_param import ProductParam
from pyboilerplate.shared.request_response import PaginationQuery, ItemCountResponse


class IProductService(Protocol):
    async def get_pagination_async(
        self, query: PaginationQuery,
    ) -> ItemCountResponse[ProductPaginationDto]: ...
    async def get_async(self, id: UUID) -> ProductDto: ...
    async def create_async(self, param: ProductParam) -> ProductDto: ...
    async def update_async(self, param: ProductParam, id: UUID) -> ProductDto: ...
    async def delete_async(self, id: UUID) -> bool: ...
```

---

## Step 9 — Service Implementation

```python
# application/services/product_service.py
from datetime import datetime, timezone
from uuid import UUID
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from pyboilerplate.app015.application.dtos.product.product_dto import ProductDto
from pyboilerplate.app015.application.dtos.product.product_pagination_dto import ProductPaginationDto
from pyboilerplate.app015.application.dtos.product.product_param import ProductParam
from pyboilerplate.app015.application.interfaces.repositories.i_product_repository import IProductRepository
from pyboilerplate.app015.application.interfaces.services.i_product_service import IProductService
from pyboilerplate.app015.domain.entities.product import Product
from pyboilerplate.shared.common.services import BaseCrudService
from pyboilerplate.shared.exceptions import NotFoundException, ConflictException
from pyboilerplate.shared.query_builder import QueryBuilder
from pyboilerplate.shared.request_response import PaginationQuery, ItemCountResponse


class ProductService(BaseCrudService[Product], IProductService):
    def __init__(
        self,
        session: AsyncSession,
        repo: IProductRepository,
        query_builder: QueryBuilder,
    ) -> None:
        super().__init__(session=session, repo=repo, query_builder=query_builder)
        self._repo = repo

    async def get_pagination_async(
        self, query: PaginationQuery,
    ) -> ItemCountResponse[ProductPaginationDto]:
        stmt = select(Product).where(Product.is_active.is_(True))
        return await self._query_builder.build_pagination(
            query, stmt, model=Product, dto=ProductPaginationDto, session=self._session,
        )

    async def get_async(self, id: UUID) -> ProductDto:
        entity = await self._repo.get_async(id)
        if entity is None or not entity.is_active:
            raise NotFoundException(f"Product with id={id} not found")
        return ProductDto.model_validate(entity, from_attributes=True)

    async def create_async(self, param: ProductParam) -> ProductDto:
        if await self._repo.exists_by_code_async(param.code):
            raise ConflictException(f"Product with code '{param.code}' already exists")
        entity = Product(
            name=param.name,
            code=param.code,
            description=param.description,
            price=param.price,
            stock=param.stock,
            is_active=param.is_active,
            created_by=param.created_by,
        )
        await self._repo.create_async(entity)
        await self._session.commit()
        return ProductDto.model_validate(entity, from_attributes=True)

    async def update_async(self, param: ProductParam, id: UUID) -> ProductDto:
        entity = await self._repo.get_async(id)
        if entity is None or not entity.is_active:
            raise NotFoundException(f"Product with id={id} not found")

        entity.name = param.name
        entity.description = param.description
        entity.price = param.price
        entity.stock = param.stock
        entity.is_active = param.is_active
        entity.updated_by = param.updated_by
        entity.updated_date = datetime.now(timezone.utc)

        await self._session.commit()
        return ProductDto.model_validate(entity, from_attributes=True)

    async def delete_async(self, id: UUID) -> bool:
        entity = await self._repo.get_async(id)
        if entity is None or not entity.is_active:
            raise NotFoundException(f"Product with id={id} not found")
        entity.is_active = False
        entity.deleted_date = datetime.now(timezone.utc)
        await self._session.commit()
        return True
```

---

## Step 10 — Request Model

```python
# api/models/product/product_request.py
from pydantic import BaseModel, Field


class ProductRequest(BaseModel):
    name: str = Field(min_length=1, max_length=255)
    code: str = Field(min_length=1, max_length=255, pattern=r"^[a-z0-9_]+$")
    description: str = Field(default="", max_length=2000)
    price: float = Field(ge=0)
    stock: int = Field(ge=0)
    is_active: bool = True
```

---

## Step 11 — Router

```python
# api/routers/product_router.py
from uuid import UUID
from fastapi import APIRouter, Depends
from dependency_injector.wiring import inject, Provide

from pyboilerplate.app015.api.models.product.product_request import ProductRequest
from pyboilerplate.app015.application.dtos.product.product_param import ProductParam
from pyboilerplate.app015.application.interfaces.services.i_product_service import IProductService
from pyboilerplate.app015.bootstrap import Container
from pyboilerplate.shared.auth.dependencies import (
    private_scope, set_page, require_permission, current_user_name,
)
from pyboilerplate.shared.request_response import BaseRequest, PaginationQuery, response_helper


PAGE = "product"

router = APIRouter(
    prefix="/api/v1/product",
    tags=["product"],
    dependencies=[Depends(private_scope), Depends(set_page(PAGE, "Product Management"))],
)


@router.post("/pagination", dependencies=[Depends(require_permission(PAGE, "view"))])
@inject
async def get_pagination(
    request: BaseRequest[PaginationQuery],
    service: IProductService = Depends(Provide[Container.product_service]),
):
    response = await service.get_pagination_async(request.data)
    return response_helper.success(response, "Get paginated successfully")


@router.get("/{id}", dependencies=[Depends(require_permission(PAGE, "view"))])
@inject
async def get_by_id(
    id: UUID,
    service: IProductService = Depends(Provide[Container.product_service]),
):
    response = await service.get_async(id)
    return response_helper.success(response, "Get data successfully")


@router.post("", dependencies=[Depends(require_permission(PAGE, "upsert"))])
@inject
async def create(
    request: BaseRequest[ProductRequest],
    name: str = Depends(current_user_name),
    service: IProductService = Depends(Provide[Container.product_service]),
):
    param = ProductParam.model_validate(request.data.model_dump())
    param.created_by = name
    response = await service.create_async(param)
    return response_helper.success(response, "Create data successfully")


@router.put("/{id}", dependencies=[Depends(require_permission(PAGE, "upsert"))])
@inject
async def update(
    id: UUID,
    request: BaseRequest[ProductRequest],
    name: str = Depends(current_user_name),
    service: IProductService = Depends(Provide[Container.product_service]),
):
    param = ProductParam.model_validate(request.data.model_dump())
    param.updated_by = name
    response = await service.update_async(param, id)
    return response_helper.success(response, "Update data successfully")


@router.delete("/{id}", dependencies=[Depends(require_permission(PAGE, "delete"))])
@inject
async def delete(
    id: UUID,
    service: IProductService = Depends(Provide[Container.product_service]),
):
    response = await service.delete_async(id)
    return response_helper.success(response, "Delete data successfully")
```

---

## Step 12 — Seeder (Optional)

```python
# application/seeders/product_seeder.py
from uuid import UUID
from sqlalchemy.ext.asyncio import AsyncSession
from loguru import logger

from pyboilerplate.app015.domain.entities.product import Product


_SEED_ID = UUID("019c198e-c001-77dd-bb80-8cd6a3a6958e")


class ProductSeeder:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def seed(self) -> None:
        existing = await self._session.get(Product, _SEED_ID)
        if existing is None:
            self._session.add(Product(
                id=_SEED_ID,
                name="Demo Product",
                code="demo_product",
                description="Default seeded product",
                price=99.99,
                stock=100,
                created_by="seeder",
            ))
            logger.info("Seeded Product: demo_product")
        await self._session.commit()
```

Then register it in `AppSeederService`:

```python
async def seed(self) -> None:
    ...
    await ProductSeeder(self._session).seed()
```

---

## Step 13 — Register in DI Container & Main

### `bootstrap.py`

```python
class Container(containers.DeclarativeContainer):
    ...
    # Repositories
    product_repository = providers.Factory(
        ProductRepository,
        session=session_provider,
    )

    # Services
    product_service = providers.Factory(
        ProductService,
        session=session_provider,
        repo=product_repository,
        query_builder=query_builder,
    )
```

### `main.py`

```python
from pyboilerplate.app015.api.routers import product_router

app.include_router(product_router.router)
```

Don't forget to wire DI:

```python
container.wire(modules=[
    "pyboilerplate.app015.api.routers.product_router",
])
```

---

## Step 14 — Run and Test

```bash
uv run uvicorn pyboilerplate.app015.main:app --reload
```

Open `http://localhost:5009/docs` and test the new `Product` endpoints.

### Smoke test with `httpie`

```bash
# Login first to get a JWT (omitted)

# Create
http POST :5009/api/v1/product \
  Authorization:"Bearer $TOKEN" \
  X-Role-Active:"admin" \
  data:='{"name":"Widget","code":"widget_001","price":9.99,"stock":100}'

# Paginate
http POST :5009/api/v1/product/pagination \
  Authorization:"Bearer $TOKEN" \
  X-Role-Active:"admin" \
  data:='{"pagination":{"page":1,"page_size":20}}'
```

---

## Final File Tree

```
src/pyboilerplate/app015/
├── api/
│   ├── models/product/product_request.py        ← new
│   └── routers/product_router.py                ← new
├── application/
│   ├── dtos/product/
│   │   ├── product_dto.py                       ← new
│   │   ├── product_pagination_dto.py            ← new
│   │   └── product_param.py                     ← new
│   ├── interfaces/
│   │   ├── repositories/i_product_repository.py ← new
│   │   └── services/i_product_service.py        ← new
│   ├── seeders/product_seeder.py                ← new (optional)
│   └── services/product_service.py              ← new
├── domain/entities/product.py                   ← new
└── infrastructure/repositories/product_repository.py ← new

migrations/versions/{stamp}_create_product_table.py   ← generated
```

---

## Related Documentation

- [Domain Layer](03-domain-layer.md)
- [Infrastructure Layer](04-infrastructure-layer.md)
- [Application Layer](05-application-layer.md)
- [API Layer](06-api-layer.md)
- [Dependency Injection](07-dependency-injection.md)
- [Database Seeding](11-database-seeding.md)
- [Naming Conventions](18-naming-conventions.md)

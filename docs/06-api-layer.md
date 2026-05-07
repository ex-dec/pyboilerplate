# API Layer

## Introduction

The API layer is the entry point for HTTP requests. It contains FastAPI **routers** (called Controllers in the dotnet equivalent), middlewares, request models, and reusable dependency functions. Routers are kept thin — they delegate business logic to the service layer and return DTOs.

---

## Directory Structure

```
api/
├── routers/
│   ├── base_router.py             # Shared helpers (response wrapping, etc.)
│   ├── auth_router.py             # SSO endpoints
│   ├── example_router.py          # CRUD reference router
│   └── {feature}_router.py
├── middlewares/
│   ├── exception_middleware.py
│   ├── transaction_middleware.py
│   └── request_logging_middleware.py
├── dependencies/
│   ├── auth.py                    # require_user, require_permission
│   ├── database.py                # get_db_session, get_unit_of_work
│   ├── services.py                # service factories
│   └── pagination.py              # parse_pagination_query
└── models/
    └── example/
        ├── create_example_request.py
        └── update_example_request.py
```

**Module path:** `pyboilerplate.{appcode}.api.*`

---

## Routers (Controllers)

Each feature has its own router module. Routers are constructed at module level and registered in `bootstrap.register_routers()`.

### Reference Router

```python
# api/routers/example_router.py
from typing import Annotated
from uuid import UUID

from fastapi import APIRouter, Depends

from pyboilerplate.app015.api.dependencies.auth import require_permission
from pyboilerplate.app015.api.dependencies.services import get_example_service
from pyboilerplate.app015.api.dependencies.pagination import parse_pagination_query
from pyboilerplate.app015.application.dtos.example.example_dto import ExampleDTO
from pyboilerplate.app015.application.dtos.example.example_param import ExampleParam
from pyboilerplate.app015.application.interfaces.services.i_example_service import (
    IExampleService,
)
from pyboilerplate.shared.common.user_context import UserContext
from pyboilerplate.shared.query_builder.models import (
    PaginationQuery,
    PaginationResponse,
)
from pyboilerplate.shared.request_response import success_response


router = APIRouter(prefix="/api/v1/examples", tags=["Example"])


@router.get("/{id}", response_model=ExampleDTO)
async def get_example(
    id: UUID,
    user: Annotated[UserContext, Depends(require_permission("example", "view"))],
    service: Annotated[IExampleService, Depends(get_example_service)],
) -> ExampleDTO:
    return await service.get_async(id)


@router.post("/query", response_model=PaginationResponse[ExampleDTO])
async def query_examples(
    query: Annotated[PaginationQuery, Depends(parse_pagination_query)],
    user: Annotated[UserContext, Depends(require_permission("example", "view"))],
    service: Annotated[IExampleService, Depends(get_example_service)],
) -> PaginationResponse[ExampleDTO]:
    result = await service.get_paginated_async(query)
    return PaginationResponse.from_item_count(result, query.pagination)


@router.post("", response_model=ExampleDTO, status_code=201)
async def create_example(
    param: ExampleParam,
    user: Annotated[UserContext, Depends(require_permission("example", "upsert"))],
    service: Annotated[IExampleService, Depends(get_example_service)],
) -> ExampleDTO:
    return await service.create_async(param)


@router.put("/{id}", response_model=ExampleDTO)
async def update_example(
    id: UUID,
    param: ExampleParam,
    user: Annotated[UserContext, Depends(require_permission("example", "upsert"))],
    service: Annotated[IExampleService, Depends(get_example_service)],
) -> ExampleDTO:
    return await service.update_async(id, param)


@router.delete("/{id}", status_code=204)
async def delete_example(
    id: UUID,
    user: Annotated[UserContext, Depends(require_permission("example", "delete"))],
    service: Annotated[IExampleService, Depends(get_example_service)],
) -> None:
    await service.delete_async(id)
```

### Key Patterns

1. **`Annotated[..., Depends(...)]`** — Modern FastAPI dependency syntax.
2. **`require_permission(page, event)`** — Equivalent of `[PrivateScope][Page("example")][Event("view")]` attributes.
3. **Routers are thin** — No business logic. They unpack the request, delegate to the service, and return the DTO.
4. **Status codes** — Set explicitly via `status_code=` for non-200 success codes (`201 Created`, `204 No Content`).

---

## Request Models

Pydantic v2 makes separate request models often unnecessary — DTOs (`ExampleParam`) double as request bodies. Use a separate model only when the wire format genuinely differs from the service param.

```python
# api/models/example/create_example_request.py
from pydantic import BaseModel, Field


class CreateExampleRequest(BaseModel):
    """Wire format for POST /examples. Differs from ExampleParam by exposing
    a 'tags' string field that gets parsed into list before reaching the service.
    """
    name: str = Field(min_length=1, max_length=255)
    code: str = Field(min_length=1, max_length=255)
    description: str = ""
    tags: str = ""  # CSV; parsed in router
```

---

## Pagination Query

`PaginationQuery` is the standard pagination/filter/sort/search payload, accepted by all `*_paginated` endpoints.

### Wire Format

```json
{
  "filter": [
    { "field": "code", "operator": "eq", "value": "example_data" },
    { "field": "order", "operator": "gte", "value": "10" }
  ],
  "sort": [
    { "field": "createdDate", "direction": "desc" }
  ],
  "search": "test",
  "pagination": { "page": 1, "pageSize": 20 }
}
```

### Parser Dependency

```python
# api/dependencies/pagination.py
from fastapi import Body
from pyboilerplate.shared.query_builder.models import PaginationQuery


async def parse_pagination_query(
    payload: PaginationQuery = Body(...),
) -> PaginationQuery:
    payload.add_default_sort("created_date", "desc")
    return payload
```

See [Query Builder](#) docs for the complete operator catalog.

---

## Standard Response Wrapper

All responses follow a uniform envelope:

```json
{
  "success": true,
  "code": "OK",
  "message": "Success",
  "data": { ... },
  "error": null
}
```

For pagination responses:

```json
{
  "success": true,
  "code": "OK",
  "message": "Success",
  "data": {
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 153,
      "totalPages": 8
    },
    "items": [ ... ]
  },
  "error": null
}
```

Implemented via FastAPI middleware that wraps `JSONResponse` content, or via explicit helpers in routers when granular control is needed.

---

## Middlewares

### Order

In FastAPI, middlewares added **last** run **first** for incoming requests. Register them in this order at the end of `bootstrap`:

```python
# bootstrap.py — middleware section
app.add_middleware(InputValidationMiddleware)
app.add_middleware(TransactionOptionMiddleware)
app.add_middleware(AuthorizationMiddleware)
app.add_middleware(AuthenticationMiddleware)
app.add_middleware(GlobalExceptionMiddleware)
app.add_middleware(RequestBodyBufferingMiddleware)
app.add_middleware(CORSMiddleware, ...)
```

This produces the request flow:

```
CORS → Buffering → GlobalException → Authentication → Authorization →
TransactionOption → InputValidation → Router → Service → Repository
```

### Custom Middlewares

| Middleware                       | Purpose                                                       |
| -------------------------------- | ------------------------------------------------------------- |
| `RequestBodyBufferingMiddleware` | Caches the request body so downstream middleware can re-read |
| `GlobalExceptionMiddleware`      | Converts `BaseAppException` to standard JSON error response   |
| `AuthenticationMiddleware`       | Validates JWT, populates `request.state.user`                 |
| `AuthorizationMiddleware`        | Enforces RBAC based on route metadata + Redis permission cache |
| `TransactionOptionMiddleware`    | Reads `X-Transaction-Mode` header (commit/rollback) for testing |
| `InputValidationMiddleware`      | Security validation (XSS, SQLi pattern detection)             |

See [Middleware Pipeline](09-middleware-pipeline.md) for full implementations.

---

## Reusable Dependencies

### Authentication

```python
# api/dependencies/auth.py
from typing import Callable, Awaitable
from fastapi import Depends, Request

from pyboilerplate.shared.auth import authz_service
from pyboilerplate.shared.common.user_context import UserContext
from pyboilerplate.shared.exceptions import (
    UnauthorizedAccessAttemptException,
    ForbiddenAccessException,
)


async def get_current_user(request: Request) -> UserContext:
    user = getattr(request.state, "user", None)
    if user is None:
        raise UnauthorizedAccessAttemptException()
    return user


def require_permission(page: str, event: str) -> Callable[..., Awaitable[UserContext]]:
    async def _checker(
        user: UserContext = Depends(get_current_user),
    ) -> UserContext:
        if not await authz_service.is_allowed(user, page, event):
            raise ForbiddenAccessException(f"Insufficient permission for {page}.{event}")
        return user
    return _checker
```

### Service Factories

Service factories wire repositories + dependencies into a service instance per request:

```python
# api/dependencies/services.py
from typing import Annotated
from fastapi import Depends, Request

from pyboilerplate.app015.application.interfaces.services.i_example_service import (
    IExampleService,
)
from pyboilerplate.app015.application.services.example_service import ExampleService
from pyboilerplate.app015.infrastructure.repositories.example_repository import (
    ExampleRepository,
)
from pyboilerplate.app015.api.dependencies.database import get_unit_of_work
from pyboilerplate.app015.api.dependencies.auth import get_current_user
from pyboilerplate.shared.common.unit_of_work import UnitOfWork
from pyboilerplate.shared.common.user_context import UserContext
from pyboilerplate.shared.query_builder import ExpressionBuilder


async def get_example_service(
    uow: Annotated[UnitOfWork, Depends(get_unit_of_work)],
    user: Annotated[UserContext, Depends(get_current_user)],
) -> IExampleService:
    repo = ExampleRepository(uow)
    return ExampleService(repo, user, ExpressionBuilder())
```

For richer DI scoping, `dependency-injector` Container can be used. See [Dependency Injection](07-dependency-injection.md).

---

## Router Registration

```python
# bootstrap.py
from fastapi import FastAPI

from pyboilerplate.app015.api.routers import (
    auth_router,
    example_router,
    # ... add all routers here
)


def register_routers(app: FastAPI) -> None:
    app.include_router(auth_router.router)
    app.include_router(example_router.router)
```

---

## OpenAPI / Swagger

FastAPI auto-generates OpenAPI schema from type hints + Pydantic models. No manual configuration is needed beyond optional metadata:

```python
# main.py
app = FastAPI(
    title="pyboilerplate.app015",
    version="0.1.0",
    description="App015 backend service",
    contact={"name": "Backend Team", "email": "team@example.com"},
    docs_url="/docs",          # Swagger UI
    redoc_url="/redoc",        # ReDoc
    openapi_url="/openapi.json",
)
```

To require JWT in Swagger, configure security:

```python
from fastapi.security import HTTPBearer
bearer = HTTPBearer()

@router.get("/me", dependencies=[Depends(bearer)])
async def me(...):
    ...
```

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Application Layer](05-application-layer.md)
- [Authentication & Authorization](08-authentication-authorization.md)
- [Middleware Pipeline](09-middleware-pipeline.md)
- [Request/Response Patterns](13-request-response-patterns.md)
- [Validation](14-validation.md)
- [Error Handling](15-error-handling.md)

# Error Handling

## Introduction

The boilerplate enforces a consistent error model across the entire application. All custom exceptions inherit from `BaseAppException`, carry a stable error code (`ERR-XXX-NNNN`), map to a specific HTTP status, and are translated into the standard `BaseResponse` envelope by a global handler. Exception types live in `pyboilerplate.shared.exceptions`.

---

## Error Code Format

```
ERR-XXX-NNNN
```

| Segment | Meaning                                        |
| ------- | ---------------------------------------------- |
| `XXX`   | HTTP status (e.g. `400`, `401`, `403`, `404`, `409`, `422`, `500`) |
| `NNNN` | Short slug identifying the cause (`VALIDATION`, `NOTFOUND`, `CONFLICT`, etc.) |

### Examples

| Code                | HTTP | Meaning                           |
| ------------------- | ---- | --------------------------------- |
| `ERR-400-VALIDATION`| 400  | Validation failed                 |
| `ERR-400-BADREQ`    | 400  | Generic bad request               |
| `ERR-401-UNAUTHZ`   | 401  | Missing or invalid token          |
| `ERR-403-FORBID`    | 403  | Insufficient permission           |
| `ERR-404-NOTFOUND`  | 404  | Resource not found                |
| `ERR-405-NOMETHOD`  | 405  | HTTP method not allowed           |
| `ERR-409-CONFLICT`  | 409  | Conflict (unique violation, FK)   |
| `ERR-409-PG-FK`     | 409  | Postgres foreign-key violation    |
| `ERR-409-PG-UNIQUE` | 409  | Postgres unique violation         |
| `ERR-429-RATELIMIT` | 429  | Too many requests                 |
| `ERR-500-INTERNAL`  | 500  | Unhandled internal error          |

---

## BaseAppException

```python
# shared/exceptions/base_app_exception.py
class BaseAppException(Exception):
    """Base class for all application exceptions."""

    status_code: int = 500
    code: str = "ERR-500-INTERNAL"
    description: str = "An internal error occurred"

    def __init__(
        self,
        message: str = "",
        *,
        code: str | None = None,
        detail: str | None = None,
    ) -> None:
        self.custom_message = message or self.description
        self.detail = detail
        if code:
            self.code = code
        super().__init__(self.custom_message)
```

---

## Exception Hierarchy

```
BaseAppException                                # 500 — fallback
├── BadRequestException                         # 400 — generic
│   └── ValidationException                     # 400 — validation failure
├── UnauthorizedException                       # 401
├── ForbiddenException                          # 403
├── NotFoundException                           # 404
├── MethodNotAllowedException                   # 405
├── ConflictException                           # 409
│   ├── PostgresUniqueViolationException        # 409
│   └── PostgresForeignKeyViolationException    # 409
├── TooManyRequestsException                    # 429
└── InternalServerErrorException                # 500
```

### Concrete Definitions

```python
# shared/exceptions/bad_request.py
class BadRequestException(BaseAppException):
    status_code = 400
    code = "ERR-400-BADREQ"
    description = "Bad request"


class ValidationException(BadRequestException):
    code = "ERR-400-VALIDATION"
    description = "Validation failed"


# shared/exceptions/unauthorized.py
class UnauthorizedException(BaseAppException):
    status_code = 401
    code = "ERR-401-UNAUTHZ"
    description = "Unauthorized"


# shared/exceptions/forbidden.py
class ForbiddenException(BaseAppException):
    status_code = 403
    code = "ERR-403-FORBID"
    description = "Forbidden"


# shared/exceptions/not_found.py
class NotFoundException(BaseAppException):
    status_code = 404
    code = "ERR-404-NOTFOUND"
    description = "Resource not found"


# shared/exceptions/method_not_allowed.py
class MethodNotAllowedException(BaseAppException):
    status_code = 405
    code = "ERR-405-NOMETHOD"
    description = "Method not allowed"


# shared/exceptions/conflict.py
class ConflictException(BaseAppException):
    status_code = 409
    code = "ERR-409-CONFLICT"
    description = "Conflict"


class PostgresUniqueViolationException(ConflictException):
    code = "ERR-409-PG-UNIQUE"
    description = "Unique constraint violation"


class PostgresForeignKeyViolationException(ConflictException):
    code = "ERR-409-PG-FK"
    description = "Foreign key violation"


# shared/exceptions/too_many_requests.py
class TooManyRequestsException(BaseAppException):
    status_code = 429
    code = "ERR-429-RATELIMIT"
    description = "Too many requests"


# shared/exceptions/internal_server_error.py
class InternalServerErrorException(BaseAppException):
    status_code = 500
    code = "ERR-500-INTERNAL"
    description = "Internal server error"
```

---

## Global Exception Handlers

```python
# shared/exceptions/handlers.py
from fastapi import Request
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from loguru import logger

from pyboilerplate.shared.exceptions.base_app_exception import BaseAppException
from pyboilerplate.shared.exceptions.bad_request import ValidationException


async def app_exception_handler(request: Request, exc: BaseAppException) -> JSONResponse:
    if exc.status_code >= 500:
        logger.exception(f"Unhandled exception: {exc.custom_message}")
    else:
        logger.warning(f"{exc.code}: {exc.custom_message}")

    return JSONResponse(
        status_code=exc.status_code,
        content={
            "success": False,
            "code": exc.code,
            "message": exc.custom_message,
            "data": None,
            "info": None,
            "error": {
                "code": exc.code,
                "description": exc.description,
                "detail": exc.detail,
            },
        },
    )


async def validation_exception_handler(request: Request, exc: RequestValidationError) -> JSONResponse:
    detail = "; ".join(
        f"{'.'.join(str(p) for p in err['loc'][1:])}: {err['msg']}"
        for err in exc.errors()
    )
    wrapped = ValidationException("Validation failed", detail=detail)
    return await app_exception_handler(request, wrapped)


async def unhandled_exception_handler(request: Request, exc: Exception) -> JSONResponse:
    logger.exception(f"Unexpected error: {exc}")
    wrapped = BaseAppException("An unexpected error occurred", detail=str(exc))
    return await app_exception_handler(request, wrapped)
```

### Registration

```python
# main.py
from fastapi.exceptions import RequestValidationError
from pyboilerplate.shared.exceptions import (
    BaseAppException,
    app_exception_handler,
    validation_exception_handler,
    unhandled_exception_handler,
)


app.add_exception_handler(BaseAppException, app_exception_handler)
app.add_exception_handler(RequestValidationError, validation_exception_handler)
app.add_exception_handler(Exception, unhandled_exception_handler)
```

---

## Database Error Translation

`UnitOfWork` (or a SQLAlchemy event hook) catches `IntegrityError` and converts it into the appropriate domain exception:

```python
from sqlalchemy.exc import IntegrityError
from asyncpg.exceptions import UniqueViolationError, ForeignKeyViolationError

from pyboilerplate.shared.exceptions import (
    PostgresUniqueViolationException,
    PostgresForeignKeyViolationException,
)


async def commit(self) -> None:
    try:
        await self._session.commit()
    except IntegrityError as exc:
        await self._session.rollback()
        orig = exc.orig
        if isinstance(orig, UniqueViolationError):
            raise PostgresUniqueViolationException(
                "A record with the same unique key already exists",
                detail=str(orig),
            ) from exc
        if isinstance(orig, ForeignKeyViolationError):
            raise PostgresForeignKeyViolationException(
                "Operation violates a foreign key constraint",
                detail=str(orig),
            ) from exc
        raise
```

---

## Raising Exceptions

### From a Service

```python
from pyboilerplate.shared.exceptions import NotFoundException, ConflictException


async def get_async(self, id: UUID) -> ExampleDto:
    entity = await self._repo.get_async(id)
    if entity is None:
        raise NotFoundException(f"Example with id={id} not found")
    return ExampleDto.model_validate(entity, from_attributes=True)


async def create_async(self, param: ExampleParam) -> ExampleDto:
    if await self._repo.exists_by_code_async(param.code):
        raise ConflictException(f"Example with code '{param.code}' already exists")
    ...
```

### From a Middleware / Dependency

```python
from pyboilerplate.shared.exceptions import UnauthorizedException, ForbiddenException


def require_permission(page: str, event: str):
    async def _checker(request: Request) -> None:
        user = getattr(request.state, "user", None)
        if user is None:
            raise UnauthorizedException("Authentication required")
        if not await has_permission(user, page, event):
            raise ForbiddenException(f"Missing permission: {page}:{event}")
    return _checker
```

---

## Logging Strategy

| Severity Range | Log Level     | Behavior                              |
| -------------- | ------------- | ------------------------------------- |
| 4xx            | `WARNING`     | Single line: `code: message`          |
| 5xx            | `ERROR` + traceback | Full stack trace via `logger.exception` |

Use [Loguru](https://loguru.readthedocs.io/) for structured JSON logging:

```python
from loguru import logger

logger.add(
    "logs/app.log",
    format="{time} | {level} | {extra[request_id]} | {message}",
    serialize=True,        # JSON output
    rotation="100 MB",
    retention="30 days",
)
```

---

## Custom Domain Exceptions

For application-specific cases, subclass the closest base type:

```python
# application/exceptions/insufficient_balance.py
from pyboilerplate.shared.exceptions import BadRequestException


class InsufficientBalanceException(BadRequestException):
    code = "ERR-400-BALANCE"
    description = "Insufficient account balance"
```

These propagate through the same global handler — no extra wiring needed.

---

## Related Documentation

- [API Layer](06-api-layer.md)
- [Application Layer](05-application-layer.md)
- [Validation](14-validation.md)
- [Request/Response Patterns](13-request-response-patterns.md)

# Request and Response Patterns

## Introduction

The boilerplate enforces a consistent envelope for all API requests and responses. This standardization makes API consumption predictable, simplifies error handling on the client side, and provides hooks for transaction management and pagination metadata. The patterns are implemented in `pyboilerplate.shared.request_response`.

---

## Request Envelope

Every request body conforms to `BaseRequest[T]`:

```python
# shared/request_response/base_request.py
from typing import Generic, TypeVar
from pydantic import BaseModel, Field

T = TypeVar("T")


class TransactionOptions(BaseModel):
    rollback_on_failure: bool = True
    """If True, all DB writes in the request roll back on any unhandled exception."""


class BaseRequest(BaseModel, Generic[T]):
    data: T
    options: TransactionOptions = Field(default_factory=TransactionOptions)
```

### Example payload

```json
{
  "data": {
    "name": "Sample",
    "code": "sample_001",
    "description": "A sample example."
  },
  "options": {
    "rollback_on_failure": true
  }
}
```

### Endpoint usage

```python
@router.post("")
async def create(request: BaseRequest[ExampleRequest]):
    payload = request.data       # Typed ExampleRequest
    rollback = request.options.rollback_on_failure
    ...
```

---

## Response Envelope

All responses conform to `BaseResponse`:

```python
# shared/request_response/base_response.py
from typing import Any
from pydantic import BaseModel


class ErrorDetail(BaseModel):
    code: str
    description: str
    detail: str | None = None


class ResponseInfo(BaseModel):
    """Optional metadata: pagination, request ID, server timing, etc."""
    request_id: str | None = None
    server_time_ms: int | None = None
    pagination: dict | None = None


class BaseResponse(BaseModel):
    success: bool
    code: str = "200"
    message: str = ""
    data: Any | None = None
    info: ResponseInfo | None = None
    error: ErrorDetail | None = None
```

### Success example

```json
{
  "success": true,
  "code": "200",
  "message": "Get data successfully",
  "data": {
    "id": "019c198e-b59a-77dd-bb80-8cd6a3a6958e",
    "name": "Sample",
    "code": "sample_001"
  },
  "info": {
    "request_id": "req_abc123",
    "server_time_ms": 18
  },
  "error": null
}
```

### Error example

```json
{
  "success": false,
  "code": "ERR-003-NOTFOUND",
  "message": "Example with ID 'xyz' not found",
  "data": null,
  "info": null,
  "error": {
    "code": "ERR-003-NOTFOUND",
    "description": "Resource not found",
    "detail": "Entity 'Example' with id='xyz' does not exist"
  }
}
```

---

## ResponseHelper

`response_helper` centralizes response construction:

```python
# shared/request_response/response_helper.py
from fastapi.responses import JSONResponse

from pyboilerplate.shared.request_response.base_response import BaseResponse, ResponseInfo, ErrorDetail


def success(
    data: Any = None,
    message: str = "Success",
    *,
    code: str = "200",
    info: dict | ResponseInfo | None = None,
    status_code: int = 200,
) -> JSONResponse:
    response_info = info if isinstance(info, ResponseInfo) else (ResponseInfo(**info) if info else None)
    body = BaseResponse(success=True, code=code, message=message, data=data, info=response_info)
    return JSONResponse(content=body.model_dump(mode="json"), status_code=status_code)


def error(
    code: str,
    message: str,
    *,
    description: str = "",
    detail: str | None = None,
    status_code: int = 400,
) -> JSONResponse:
    body = BaseResponse(
        success=False,
        code=code,
        message=message,
        error=ErrorDetail(code=code, description=description or message, detail=detail),
    )
    return JSONResponse(content=body.model_dump(mode="json"), status_code=status_code)
```

### Router usage

```python
from pyboilerplate.shared.request_response import response_helper

@router.get("/{id}")
async def get_by_id(id: UUID, service: IExampleService = Depends(...)):
    item = await service.get_async(id)
    return response_helper.success(item, "Get data successfully", info=service.get_info())
```

---

## Pagination Query

`PaginationQuery` is the standard input shape for paginated endpoints:

```python
# shared/request_response/pagination_query.py
from typing import Literal
from pydantic import BaseModel, Field


class FilterCondition(BaseModel):
    field: str
    operator: Literal[
        "eq", "neq", "gt", "gte", "lt", "lte",
        "cn", "nc", "bw", "ew",
        "in", "ni", "isnull", "notnull",
    ]
    value: Any = None


class SortCondition(BaseModel):
    field: str
    direction: Literal["asc", "desc"] = "asc"


class Pagination(BaseModel):
    page: int = Field(default=1, ge=1)
    page_size: int = Field(default=10, ge=1, le=200)


class PaginationQuery(BaseModel):
    pagination: Pagination = Field(default_factory=Pagination)
    filters: list[FilterCondition] = Field(default_factory=list)
    sorts: list[SortCondition] = Field(default_factory=list)
    search: str | None = None
```

### Example payload

```json
{
  "data": {
    "pagination": { "page": 1, "page_size": 20 },
    "filters": [
      { "field": "is_active", "operator": "eq", "value": true },
      { "field": "code", "operator": "cn", "value": "sample" }
    ],
    "sorts": [
      { "field": "created_date", "direction": "desc" }
    ],
    "search": null
  }
}
```

See [16-query-builder.md](./16-query-builder.md) for the full operator reference.

---

## Pagination Response

The pagination endpoint returns an `ItemCountResponse[T]`:

```python
# shared/request_response/item_count_response.py
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")


class ItemCountResponse(BaseModel, Generic[T]):
    items: list[T]
    count: int
    page: int
    page_size: int
    total_pages: int
```

### Wrapped in BaseResponse

```json
{
  "success": true,
  "code": "200",
  "message": "Get paginated successfully",
  "data": {
    "items": [
      { "id": "...", "name": "Sample 1", "code": "sample_001" },
      { "id": "...", "name": "Sample 2", "code": "sample_002" }
    ],
    "count": 145,
    "page": 1,
    "page_size": 20,
    "total_pages": 8
  },
  "info": {
    "request_id": "req_abc123",
    "server_time_ms": 24
  }
}
```

---

## Transaction Options Middleware

`TransactionOptionMiddleware` reads `request.body().options.rollback_on_failure` and stores it on `request.state.rollback_on_failure`. The `UnitOfWork` consults this flag when handling exceptions.

```python
# api/middlewares/transaction_middleware.py
import json
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request


class TransactionOptionMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request.state.rollback_on_failure = True  # default

        if request.method in ("POST", "PUT", "PATCH"):
            body = await request.body()
            if body:
                try:
                    payload = json.loads(body)
                    options = payload.get("options") or {}
                    request.state.rollback_on_failure = options.get("rollback_on_failure", True)
                except json.JSONDecodeError:
                    pass
                # Re-inject the body so downstream handlers can read it
                async def receive() -> dict:
                    return {"type": "http.request", "body": body}
                request._receive = receive  # noqa: SLF001

        return await call_next(request)
```

---

## HTTP Status Code Conventions

| Status | Usage                            |
| ------ | -------------------------------- |
| 200    | Successful GET / POST query      |
| 201    | Successful POST create           |
| 204    | Successful DELETE (no body)      |
| 400    | Bad request / validation failure |
| 401    | Unauthorized (no token)          |
| 403    | Forbidden (insufficient role)    |
| 404    | Not found                        |
| 405    | Method not allowed               |
| 409    | Conflict (unique violation, FK)  |
| 429    | Too many requests                |
| 500    | Internal server error            |

---

## Related Documentation

- [API Layer](06-api-layer.md)
- [Validation](14-validation.md)
- [Error Handling](15-error-handling.md)
- [Query Builder](16-query-builder.md)

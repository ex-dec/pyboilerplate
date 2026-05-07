# Middleware Pipeline

## Introduction

The middleware pipeline processes every HTTP request before it reaches the router and processes every response after the router returns. The pipeline order is significant — each middleware depends on what comes before it.

---

## Middleware Order

> **FastAPI gotcha:** Middleware added **last** runs **first** for incoming requests (and last for outgoing responses).

Register middlewares in this order:

```python
# bootstrap.py
app.add_middleware(InputValidationMiddleware)
app.add_middleware(TransactionOptionMiddleware)
app.add_middleware(AuthorizationMiddleware)
app.add_middleware(AuthenticationMiddleware)
app.add_middleware(GlobalExceptionMiddleware)
app.add_middleware(RequestBodyBufferingMiddleware)
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])
```

This produces the request flow:

```
Request → CORS → BodyBuffering → GlobalException → Authentication
       → Authorization → TransactionOption → InputValidation → Router
                                                        ↓
Response ← CORS ← BodyBuffering ← GlobalException ← Authentication
       ← Authorization ← TransactionOption ← InputValidation ← Router
```

---

## CORS Middleware

Standard `fastapi.middleware.cors.CORSMiddleware`:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors.origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"],
    allow_headers=["*"],
    expose_headers=["X-Total-Count"],
)
```

---

## RequestBodyBufferingMiddleware

Caches the request body so downstream middlewares (validation, logging) can read it without consuming the underlying stream.

```python
# api/middlewares/request_body_buffering_middleware.py
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class RequestBodyBufferingMiddleware(BaseHTTPMiddleware):
    """Reads & caches the request body so subsequent middleware can re-read it."""

    async def dispatch(self, request: Request, call_next) -> Response:
        body = await request.body()
        request.state.cached_body = body

        async def receive():
            return {"type": "http.request", "body": body, "more_body": False}

        request._receive = receive  # type: ignore[attr-defined]
        return await call_next(request)
```

---

## GlobalExceptionMiddleware

Catches every exception raised by inner middleware and routes them through the standard error envelope.

```python
# api/middlewares/global_exception_middleware.py
from datetime import datetime, timezone
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import JSONResponse, Response
from loguru import logger

from pyboilerplate.shared.exceptions import BaseAppException


class GlobalExceptionMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        try:
            return await call_next(request)
        except BaseAppException as exc:
            logger.warning(
                "Handled: {} {} - {}",
                exc.status_code,
                exc.code,
                exc.description,
            )
            return JSONResponse(
                status_code=exc.status_code,
                content={
                    "success": False,
                    "code": exc.code,
                    "message": exc.user_message(),
                    "data": None,
                    "error": None,
                    "timestamp": datetime.now(timezone.utc).isoformat(),
                },
            )
        except Exception as exc:  # noqa: BLE001
            logger.exception("Unhandled exception")
            return JSONResponse(
                status_code=500,
                content={
                    "success": False,
                    "code": "ERR-999-UNHANDLED",
                    "message": "Internal server error",
                    "data": None,
                    "error": None,
                    "timestamp": datetime.now(timezone.utc).isoformat(),
                },
            )
```

> **Why a middleware and not just `app.exception_handler()`?** The middleware approach catches exceptions thrown by other middlewares too (e.g., the auth middleware), not just those thrown inside endpoints. FastAPI's `exception_handler` decorator only catches endpoint-level exceptions.

---

## AuthenticationMiddleware

Validates JWT and populates `request.state.user`. See [Authentication & Authorization](08-authentication-authorization.md) for the full implementation.

Skips:
- `OPTIONS` requests
- Endpoints decorated with `@public_scope`

---

## AuthorizationMiddleware

Enforces RBAC for endpoints decorated with `@private_scope(page, event)`. See [Authentication & Authorization](08-authentication-authorization.md).

---

## TransactionOptionMiddleware

Reads an optional header `X-Transaction-Mode` to control commit behavior — useful for integration testing where you want to roll back side effects:

```python
# api/middlewares/transaction_option_middleware.py
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class TransactionOptionMiddleware(BaseHTTPMiddleware):
    """Reads X-Transaction-Mode header.

    Values:
      - "commit"   (default): normal behavior
      - "rollback":           force rollback at end of request
    """

    async def dispatch(self, request: Request, call_next) -> Response:
        mode = request.headers.get("X-Transaction-Mode", "commit").lower()
        request.state.transaction_mode = mode
        return await call_next(request)
```

The `get_db_session` dependency reads `request.state.transaction_mode` and decides whether to commit or roll back at request end.

---

## InputValidationMiddleware

Performs security validation on request bodies (XSS, SQLi pattern detection, path traversal, etc.). It does **not** replace Pydantic field validation — that runs inside the router. This middleware is a defense-in-depth layer.

```python
# api/middlewares/input_validation_middleware.py
import re
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response

from pyboilerplate.shared.exceptions import BadRequestException


SQLI_PATTERN = re.compile(
    r"(\bUNION\b.*\bSELECT\b|--|;\s*DROP\s+TABLE)", re.IGNORECASE
)
XSS_PATTERN = re.compile(r"<script.*?>", re.IGNORECASE)
PATH_TRAVERSAL_PATTERN = re.compile(r"\.\./|\.\.\\")


class InputValidationMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        body_bytes = getattr(request.state, "cached_body", b"")
        body_text = body_bytes.decode("utf-8", errors="ignore")

        for name, pattern in (
            ("SQL injection", SQLI_PATTERN),
            ("XSS", XSS_PATTERN),
            ("Path traversal", PATH_TRAVERSAL_PATTERN),
        ):
            if pattern.search(body_text) or pattern.search(request.url.query):
                raise BadRequestException(
                    f"{name} pattern detected in request",
                    code="ERR-VAL-SECURITY",
                )

        return await call_next(request)
```

---

## Adding a Custom Middleware

Two patterns are supported:

### 1. `BaseHTTPMiddleware` Subclass

The simplest pattern, demonstrated above. Best for synchronous-style logic that wraps the request/response.

### 2. ASGI Middleware (lower-level)

For high-throughput pipelines or when you need to mutate ASGI scope/messages:

```python
from starlette.types import ASGIApp, Receive, Scope, Send


class MyAsgiMiddleware:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return
        # ... pre-processing ...
        await self.app(scope, receive, send)
        # ... post-processing ...
```

---

## Logging Examples

```
2026-05-06 09:14:32 | INFO  | Accessing public endpoint: GET /api/health
2026-05-06 09:14:33 | INFO  | Accessing protected endpoint: GET /api/v1/auth/me, user=john.doe
2026-05-06 09:14:34 | INFO  | Accessing private endpoint: GET /api/v1/examples, user=john.doe role=admin page=example event=view
2026-05-06 09:14:35 | WARN  | RoleBasedAccessDenied: role=viewer, page=example, event=delete
```

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [API Layer](06-api-layer.md)
- [Authentication & Authorization](08-authentication-authorization.md)
- [Error Handling](15-error-handling.md)
- [Validation](14-validation.md)

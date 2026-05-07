# Authentication and Authorization

## Introduction

The boilerplate implements a comprehensive authentication and authorization system using **Keycloak** as the SSO (Single Sign-On) identity provider and **JWT** for API authentication. The `pyboilerplate-authentication` package provides middleware for token validation and role-based access control (RBAC) backed by a Redis permission cache.

---

## Authentication Flow

```
┌──────────┐     1. Generate Auth URL     ┌──────────────┐
│  Client  │ ──────────────────────────► │  API Server  │
│  (SPA)   │ ◄──────────────────────────  │  /auth/generate │
│          │     Return Keycloak URL      └──────────────┘
│          │
│          │     2. User authenticates    ┌──────────────┐
│          │ ──────────────────────────► │   Keycloak   │
│          │ ◄──────────────────────────  │   (SSO)      │
│          │     Return auth code         └──────────────┘
│          │
│          │     3. Exchange code for JWT ┌──────────────┐
│          │ ──────────────────────────► │  API Server  │
│          │ ◄──────────────────────────  │  /auth/token │
│          │     Return JWT + roles       └──────────────┘
│          │
│          │     4. Call API with JWT     ┌──────────────┐
│          │ ──────────────────────────► │  API Server  │
│          │   Authorization: Bearer JWT  │  /api/v1/... │
│          │   X-Role-Active: role_code   │              │
│          │   X-Application-Active: id   └──────────────┘
└──────────┘
```

### Step-by-Step

1. **Generate Auth URL** — Client calls `GET /api/v1/auth/generate?platform={platform}` to get the Keycloak login URL.

2. **User Authentication** — Client redirects to Keycloak. After login, Keycloak redirects back with an authorization code.

3. **Token Exchange** — Client sends the code to `POST /api/v1/auth/token`. The server:
   - Exchanges the code with Keycloak for a Keycloak access token
   - Extracts user info and roles from the Keycloak token
   - Synchronizes the user in the local database (creates if new)
   - Generates a new internal JWT with custom claims
   - Returns the JWT, active role, and available roles

4. **Authenticated API Calls** — Client includes three headers:
   - `Authorization: Bearer {jwt_token}`
   - `X-Role-Active: {role_code}`
   - `X-Application-Active: {application_id}`

---

## JWT Claims

The internal JWT contains:

| Claim                | Type      | Description                            |
| -------------------- | --------- | -------------------------------------- |
| `name`               | `str`     | User's full display name               |
| `email`              | `str`     | User's email address                   |
| `family_name`        | `str`     | User's last name                       |
| `given_name`         | `str`     | User's first name                      |
| `preferred_username` | `str`     | User's username                        |
| `user_id`            | `str`     | Internal user ID (UUID)                |
| `user_type_id`       | `str`     | Active user type ID (UUID)             |
| `role_id`            | `str`     | Active role ID (UUID)                  |
| `is_super`           | `bool`    | Super admin flag                       |
| `roles`              | `list[str]` | All valid role codes                 |

---

## JWT Service

```python
# pyboilerplate/shared/auth/jwt_service.py
from datetime import datetime, timedelta, timezone
from typing import Any, Protocol
from jose import jwt, JWTError

from ..exceptions import (
    AccessTokenExpiredException,
    AccessTokenInvalidException,
    TokenNotProvidedException,
)


class IJwtService(Protocol):
    def generate_token(self, claims: dict[str, Any], expires_at: datetime) -> str: ...
    def validate_token(self, token: str) -> dict[str, Any]: ...


class JwtService(IJwtService):
    def __init__(self, secret_key: str, issuer: str, audience: str) -> None:
        self.secret_key = secret_key
        self.issuer = issuer
        self.audience = audience
        self.algorithm = "HS256"

    def generate_token(self, claims: dict[str, Any], expires_at: datetime) -> str:
        payload = {
            **claims,
            "iss": self.issuer,
            "aud": self.audience,
            "exp": int(expires_at.timestamp()),
            "iat": int(datetime.now(timezone.utc).timestamp()),
        }
        return jwt.encode(payload, self.secret_key, algorithm=self.algorithm)

    def validate_token(self, token: str) -> dict[str, Any]:
        if not token:
            raise TokenNotProvidedException()
        try:
            return jwt.decode(
                token,
                self.secret_key,
                algorithms=[self.algorithm],
                issuer=self.issuer,
                audience=self.audience,
            )
        except jwt.ExpiredSignatureError as exc:
            raise AccessTokenExpiredException() from exc
        except JWTError as exc:
            raise AccessTokenInvalidException(str(exc)) from exc
```

---

## Authentication Middleware

Validates JWT tokens and populates `request.state.user` with the `UserContext`.

```python
# pyboilerplate/shared/auth/middleware/authentication_middleware.py
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response
from starlette.types import ASGIApp

from ..jwt_service import IJwtService
from ...common.user_context import UserContext
from ...exceptions import TokenNotProvidedException


class AuthenticationMiddleware(BaseHTTPMiddleware):
    """Validates JWT and populates request.state.user.

    Skips PublicScope endpoints and OPTIONS requests.
    """

    def __init__(self, app: ASGIApp, jwt_service: IJwtService) -> None:
        super().__init__(app)
        self.jwt_service = jwt_service

    async def dispatch(self, request: Request, call_next) -> Response:
        if request.method == "OPTIONS":
            return await call_next(request)

        scope = self._resolve_scope(request)
        if scope == "public":
            return await call_next(request)

        auth = request.headers.get("Authorization", "")
        if not auth.startswith("Bearer "):
            raise TokenNotProvidedException()
        token = auth.removeprefix("Bearer ").strip()

        claims = self.jwt_service.validate_token(token)
        request.state.user = UserContext(
            user_id=claims["user_id"],
            name=claims["name"],
            email=claims.get("email", ""),
            role_code=request.headers.get("X-Role-Active", ""),
            is_super=claims.get("is_super", False),
            roles=claims.get("roles", []),
            jwt_claims=claims,
        )
        return await call_next(request)

    @staticmethod
    def _resolve_scope(request: Request) -> str:
        """Read scope from endpoint metadata. Default = 'protected'."""
        endpoint = request.scope.get("endpoint")
        if endpoint is None:
            return "public"
        return getattr(endpoint, "__scope__", "protected")
```

### Scope Marking

Endpoints declare their scope via a decorator:

```python
# pyboilerplate/shared/auth/decorators.py
from typing import Callable, TypeVar

F = TypeVar("F", bound=Callable)


def public_scope(func: F) -> F:
    func.__scope__ = "public"  # type: ignore[attr-defined]
    return func


def protected_scope(func: F) -> F:
    func.__scope__ = "protected"  # type: ignore[attr-defined]
    return func


def private_scope(page: str, event: str) -> Callable[[F], F]:
    def decorator(func: F) -> F:
        func.__scope__ = "private"          # type: ignore[attr-defined]
        func.__page__ = page                # type: ignore[attr-defined]
        func.__event__ = event              # type: ignore[attr-defined]
        return func
    return decorator
```

| Scope            | Authentication  | Authorization   | Use Case                         |
| ---------------- | --------------- | --------------- | -------------------------------- |
| `public_scope`   | ❌ Not required | ❌ Not required | Health checks, public APIs       |
| `protected_scope`| ✅ Required     | ❌ Not required | User-specific data (e.g., `/me`) |
| `private_scope`  | ✅ Required     | ✅ Required     | All CRUD / admin endpoints       |

---

## Authorization Middleware

Enforces role-based permissions by consulting Redis cache keys produced from the database `Role → Profile → Permission` graph.

```python
# pyboilerplate/shared/auth/middleware/authorization_middleware.py
import re
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response

from ..authorization_service import IAuthorizationService
from ...exceptions import (
    UnauthorizedAccessAttemptException,
    RoleBasedAccessDeniedException,
)


class AuthorizationMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, authz_service: IAuthorizationService) -> None:
        super().__init__(app)
        self.authz = authz_service

    async def dispatch(self, request: Request, call_next) -> Response:
        endpoint = request.scope.get("endpoint")
        scope = getattr(endpoint, "__scope__", "public") if endpoint else "public"

        if scope != "private":
            return await call_next(request)

        user = getattr(request.state, "user", None)
        if user is None:
            raise UnauthorizedAccessAttemptException()

        role_code = request.headers.get("X-Role-Active")
        if not role_code:
            raise UnauthorizedAccessAttemptException("X-Role-Active header missing")

        page = self._normalize(getattr(endpoint, "__page__", ""))
        event = self._normalize(getattr(endpoint, "__event__", ""))

        if not await self.authz.is_allowed(role_code, page, event):
            raise RoleBasedAccessDeniedException(
                f"Role '{role_code}' lacks permission for {page}.{event}"
            )

        return await call_next(request)

    @staticmethod
    def _normalize(value: str) -> str:
        return re.sub(r"[-_:;]", "", value)
```

### Permission Cache Format

Redis keys follow the pattern:

```
permission:{role_code}:{page}:{event} → "1"
```

These are populated by `CacheSynchronizationService` after seeding or whenever roles/profiles change.

---

## Per-Endpoint Permission Dependency

For projects that prefer dependency-style authorization over middleware-style metadata, a `require_permission` factory works just as well and integrates cleanly with FastAPI:

```python
# api/dependencies/auth.py
def require_permission(page: str, event: str):
    async def _checker(
        request: Request,
        user: UserContext = Depends(get_current_user),
    ) -> UserContext:
        authz = request.app.state.container.authz_service()
        if not await authz.is_allowed(user.role_code, page, event):
            raise ForbiddenAccessException()
        return user
    return _checker
```

Both approaches can coexist; the middleware approach matches the dotnet `[Page]/[Event]` attribute pattern exactly, while `require_permission(...)` is more idiomatic Python.

---

## Auth Router

```python
# api/routers/auth_router.py
from fastapi import APIRouter, Body, Depends, Query
from typing import Annotated

from pyboilerplate.app015.application.interfaces.services.i_auth_service import (
    IAuthService,
)
from pyboilerplate.app015.api.dependencies.services import get_auth_service
from pyboilerplate.shared.auth.decorators import public_scope, protected_scope


router = APIRouter(prefix="/api/v1/auth", tags=["Auth"])


@router.get("/generate")
@public_scope
async def generate_auth_url(
    platform: str = Query(...),
    service: IAuthService = Depends(get_auth_service),
):
    return {"url": await service.generate_auth_url(platform)}


@router.post("/token")
@public_scope
async def exchange_token(
    code: Annotated[str, Body(embed=True)],
    platform: Annotated[str, Body(embed=True)],
    service: Annotated[IAuthService, Depends(get_auth_service)],
):
    return await service.exchange_code_async(code, platform)


@router.get("/me")
@protected_scope
async def me(user=Depends(get_current_user)):
    return user.model_dump(exclude={"jwt_claims"})
```

---

## Exception Catalog

| Exception                           | HTTP | Code               |
| ----------------------------------- | ---- | ------------------ |
| `TokenNotProvidedException`         | 401  | ERR-AUTH-001       |
| `AccessTokenInvalidException`       | 401  | ERR-AUTH-002       |
| `AccessTokenExpiredException`       | 401  | ERR-AUTH-003       |
| `UnauthorizedAccessAttemptException`| 401  | ERR-AUTH-004       |
| `RoleBasedAccessDeniedException`    | 403  | ERR-AUTH-005       |
| `ForbiddenAccessException`          | 403  | ERR-AUTH-006       |

All caught and formatted by `GlobalExceptionMiddleware`. See [Error Handling](15-error-handling.md).

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [API Layer](06-api-layer.md)
- [Middleware Pipeline](09-middleware-pipeline.md)
- [Error Handling](15-error-handling.md)
- [Configuration](10-configuration.md)

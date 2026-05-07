# Validation

## Introduction

The boilerplate uses **Pydantic v2** as its primary validation engine. Pydantic provides type coercion, constraint validation, and clean error reporting out of the box. The `pyboilerplate.shared.validation` package extends Pydantic with project-specific validators for security (XSS, SQL injection), formats (phone, location, IP, URL), and business rules.

---

## Built-in Pydantic Validation

Most validation needs are covered by `pydantic.Field()` constraints. The boilerplate **does not reinvent** what Pydantic already provides. Use built-in features first:

### String constraints

```python
from pydantic import BaseModel, Field, EmailStr, AnyUrl


class ExampleRequest(BaseModel):
    name: str = Field(min_length=1, max_length=255)
    code: str = Field(pattern=r"^[a-z0-9_]+$", max_length=50)
    description: str = Field(default="", max_length=2000)
    email: EmailStr
    website: AnyUrl
```

### Numeric constraints

```python
class ExampleRequest(BaseModel):
    order: int = Field(default=0, ge=0, le=999)
    price: float = Field(gt=0, lt=1_000_000)
```

### Collections

```python
class ExampleRequest(BaseModel):
    tags: list[str] = Field(default_factory=list, min_length=1, max_length=10)
```

---

## Custom Field Validators

Use `field_validator` for single-field rules and `model_validator` for cross-field rules:

```python
from pydantic import BaseModel, field_validator, model_validator


class ExampleRequest(BaseModel):
    code: str
    code_confirm: str

    @field_validator("code")
    @classmethod
    def code_lowercase(cls, v: str) -> str:
        return v.lower().strip()

    @model_validator(mode="after")
    def codes_must_match(self) -> "ExampleRequest":
        if self.code != self.code_confirm:
            raise ValueError("code and code_confirm must match")
        return self
```

---

## Project-Specific Validators

The `pyboilerplate.shared.validation` package contains validators for common security and format concerns. They are exposed as Pydantic `Annotated` types or reusable validator functions.

### Directory Structure

```
shared/validation/
├── __init__.py
├── security.py       # XSS, SQL injection, path traversal
├── phone.py          # Phone number formats
├── location.py       # Latitude/longitude, country codes
├── network.py        # IP, MAC, URL extras
└── datetime.py       # Custom datetime ranges, business days
```

---

## Security Validators

### `SafeStr` — XSS / Script Injection

```python
# shared/validation/security.py
import re
from typing import Annotated
from pydantic import AfterValidator

_SCRIPT_PATTERN = re.compile(r"<\s*script\b|javascript:|on\w+\s*=", re.IGNORECASE)


def reject_script_tags(value: str) -> str:
    if _SCRIPT_PATTERN.search(value):
        raise ValueError("Input contains potentially unsafe content")
    return value


SafeStr = Annotated[str, AfterValidator(reject_script_tags)]
```

#### Usage

```python
from pyboilerplate.shared.validation import SafeStr


class CommentRequest(BaseModel):
    content: SafeStr = Field(max_length=2000)
```

### `NoSqlMetaChar` — SQL Injection

```python
_SQL_META = re.compile(r"[';]|--|/\*|\*/", re.IGNORECASE)


def reject_sql_meta(value: str) -> str:
    if _SQL_META.search(value):
        raise ValueError("Input contains SQL meta-characters")
    return value


NoSqlMetaChar = Annotated[str, AfterValidator(reject_sql_meta)]
```

> **Note:** Parameterized queries (which SQLAlchemy uses by default) are the **primary** defense against SQL injection. `NoSqlMetaChar` is a defense-in-depth filter for fields that will be used in raw SQL or LIKE patterns.

---

## Phone Number Validator

```python
# shared/validation/phone.py
import re
from typing import Annotated
from pydantic import AfterValidator

_PHONE_PATTERN = re.compile(r"^\+?[1-9]\d{6,14}$")  # E.164-ish


def validate_phone(value: str) -> str:
    cleaned = re.sub(r"[\s\-()]", "", value)
    if not _PHONE_PATTERN.match(cleaned):
        raise ValueError("Invalid phone number format (use E.164)")
    return cleaned


PhoneNumber = Annotated[str, AfterValidator(validate_phone)]
```

---

## Location Validators

```python
# shared/validation/location.py
from typing import Annotated
from pydantic import AfterValidator


def validate_latitude(value: float) -> float:
    if not -90.0 <= value <= 90.0:
        raise ValueError("Latitude must be between -90 and 90")
    return value


def validate_longitude(value: float) -> float:
    if not -180.0 <= value <= 180.0:
        raise ValueError("Longitude must be between -180 and 180")
    return value


Latitude = Annotated[float, AfterValidator(validate_latitude)]
Longitude = Annotated[float, AfterValidator(validate_longitude)]
```

---

## Network Validators

```python
# shared/validation/network.py
import ipaddress
from typing import Annotated
from pydantic import AfterValidator


def validate_ip(value: str) -> str:
    try:
        ipaddress.ip_address(value)
    except ValueError as exc:
        raise ValueError("Invalid IP address") from exc
    return value


IpAddress = Annotated[str, AfterValidator(validate_ip)]
```

For URL validation, prefer Pydantic's built-in `AnyUrl`, `HttpUrl`, or `AnyHttpUrl`.

---

## Validation Error Format

When Pydantic validation fails, FastAPI returns a `422 Unprocessable Entity` with a structured error body. The `ExceptionMiddleware` translates this into the boilerplate's standard envelope:

```json
{
  "success": false,
  "code": "ERR-001-VALIDATION",
  "message": "Validation failed",
  "data": null,
  "error": {
    "code": "ERR-001-VALIDATION",
    "description": "One or more fields failed validation",
    "detail": "name: Field required; order: Input should be greater than or equal to 0"
  }
}
```

---

## Validation Layer Mapping

| Layer       | Validation Type                     | Example                              |
| ----------- | ----------------------------------- | ------------------------------------ |
| **API**     | Request format / structure          | `ExampleRequest` shape, field types  |
| **API**     | Security                            | `SafeStr`, `NoSqlMetaChar`           |
| **API**     | Format                              | `PhoneNumber`, `IpAddress`, `EmailStr` |
| **Service** | Business rules                      | "Code must be unique"                |
| **Service** | Cross-entity invariants             | "Cannot delete role with users"      |
| **DB**      | Constraints (NOT NULL, UNIQUE, FK)  | Last line of defense                 |

> **Rule of thumb:** validate at the **earliest** layer where the rule is enforceable. Format validation belongs in API request models, business rules in services.

---

## Service-Layer Validation

For business rules that can't be expressed as field constraints, throw exceptions from the service layer:

```python
from pyboilerplate.shared.exceptions import ConflictException


async def create_async(self, param: ExampleParam) -> ExampleDto:
    existing = await self._repo.get_by_code_async(param.code)
    if existing is not None:
        raise ConflictException(f"Example with code '{param.code}' already exists")
    ...
```

See [15-error-handling.md](./15-error-handling.md) for the exception hierarchy.

---

## Related Documentation

- [API Layer](06-api-layer.md)
- [Application Layer](05-application-layer.md)
- [Error Handling](15-error-handling.md)
- [Request/Response Patterns](13-request-response-patterns.md)

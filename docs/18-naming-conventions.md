# Naming Conventions

## Introduction

This document is the **single source of truth** for naming conventions across `pyboilerplate` projects. Consistency is non-negotiable — it makes navigation, refactoring, and onboarding dramatically faster. The conventions follow standard Python idioms (PEP 8) with project-specific extensions.

---

## Quick Reference

| Element            | Convention             | Example                              |
| ------------------ | ---------------------- | ------------------------------------ |
| Module / file      | `snake_case`           | `example_service.py`                 |
| Package / folder   | `snake_case`           | `application/services/`              |
| Class              | `PascalCase`           | `ExampleService`                     |
| Function / method  | `snake_case`           | `get_pagination_async`               |
| Variable           | `snake_case`           | `example_service`                    |
| Constant           | `UPPER_SNAKE_CASE`     | `EXAMPLE_DATA_GUID`                  |
| Protocol/Interface | `IPascalCase`          | `IExampleService`                    |
| Pydantic DTO       | `PascalCaseDto`        | `ExampleDto`                         |
| Pydantic param     | `PascalCaseParam`      | `ExampleParam`                       |
| Pydantic request   | `PascalCaseRequest`    | `ExampleRequest`                     |
| Domain entity      | `PascalCase`           | `Example`                            |
| Repository class   | `PascalCaseRepository` | `ExampleRepository`                  |
| Service class      | `PascalCaseService`    | `ExampleService`                     |
| Seeder class       | `PascalCaseSeeder`     | `ExampleSeeder`                      |
| DB table           | `dbs{appcode}_{name}`  | `dbs015_example`                     |
| DB column          | `{entity}_{property}`  | `example_name`                       |

---

## Module Path Convention

```
pyboilerplate.{appcode}.{layer}.{feature}
```

- `appcode` — 3–4 character project identifier (e.g., `app015`)
- `layer` — `domain` / `infrastructure` / `application` / `api`
- `feature` — kebab-friendly snake_case feature name

### Concrete Examples

| Path                                                       | Description                |
| ---------------------------------------------------------- | -------------------------- |
| `pyboilerplate.app015.domain.entities`                     | Domain entity classes      |
| `pyboilerplate.app015.infrastructure.data_context`         | Database context           |
| `pyboilerplate.app015.infrastructure.repositories`         | Repository implementations |
| `pyboilerplate.app015.application.interfaces.services`     | Service interfaces         |
| `pyboilerplate.app015.application.interfaces.repositories` | Repository interfaces      |
| `pyboilerplate.app015.application.services`                | Service implementations    |
| `pyboilerplate.app015.application.dtos.example`            | Example feature DTOs       |
| `pyboilerplate.app015.application.seeders`                 | Database seeders           |
| `pyboilerplate.app015.api.routers`                         | API routers                |
| `pyboilerplate.app015.api.middlewares`                     | Custom middlewares         |
| `pyboilerplate.app015.api.models.example`                  | Example feature requests   |

---

## File Naming

### Python Files

Use `snake_case`. The filename matches the **primary** class it exports.

| Class               | File                  |
| ------------------- | --------------------- |
| `Example`           | `example.py`          |
| `ExampleService`    | `example_service.py`  |
| `IExampleService`   | `i_example_service.py`|
| `ExampleRepository` | `example_repository.py` |
| `ExampleDto`        | `example_dto.py`      |
| `ExampleParam`      | `example_param.py`    |
| `ExampleRequest`    | `example_request.py`  |
| `ExampleSeeder`     | `example_seeder.py`   |
| `ExampleRouter`     | `example_router.py`   |

### Folder Structure

Organize by **feature**, not by **type**, when feasible:

```
application/dtos/
├── example/
│   ├── example_dto.py
│   ├── example_param.py
│   └── example_pagination_dto.py
└── product/
    ├── product_dto.py
    └── product_param.py
```

---

## Class Naming

### Domain Entities

Singular, `PascalCase`, no prefix or suffix:

```python
class Example: ...
class Product: ...
class OrderLine: ...
```

### Interfaces (Protocols)

Use `Protocol` from `typing`, prefix with `I`:

```python
class IExampleService(Protocol): ...
class IExampleRepository(Protocol): ...
```

### Services

```python
class ExampleService(IExampleService): ...
class AuthService(IAuthService): ...
```

### Repositories

```python
class ExampleRepository(BaseRepository[Example], IExampleRepository): ...
```

### Pydantic Models

| Purpose            | Suffix       | Example            |
| ------------------ | ------------ | ------------------ |
| Detail response    | `Dto`        | `ExampleDto`       |
| Pagination item    | `PaginationDto` | `ExamplePaginationDto` |
| Service input      | `Param`      | `ExampleParam`     |
| API input          | `Request`    | `ExampleRequest`   |
| API output (rare; usually use `Dto`) | `Response` | `ExampleResponse` |

---

## Database Naming

### Tables

```
dbs{appcode}_{entityname}
```

- All lowercase
- Singular entity name
- No underscore between `{entityname}` parts (concatenated)

| Entity      | Table                |
| ----------- | -------------------- |
| `Example`   | `dbs015_example`     |
| `Product`   | `dbs015_product`     |
| `OrderLine` | `dbs015_orderline`   |

### Columns

```
{entityname}_{propertyname}
```

- All lowercase
- No underscore between multi-word property names within a column
- Foreign keys: `{entityname}_{relatedentity}id`

| Entity Property      | Column                  |
| -------------------- | ----------------------- |
| `Example.id`         | `example_id`            |
| `Example.name`       | `example_name`          |
| `Example.is_active`  | `example_isactive`      |
| `Example.created_date` | `example_createddate` |
| `OrderLine.product_id` | `orderline_productid` |

### Indexes

```
ix_{entityname}_{column1}[_{column2}]
```

```python
__table_args__ = (
    Index("ix_example_active_code", "is_active", "code"),
    Index("ix_product_code", "code"),
)
```

### Foreign Keys

```
fk_{entityname}_{relatedentity}
```

```python
order_id: Mapped[UUID] = mapped_column(
    "orderline_orderid",
    ForeignKey("dbs015_order.order_id", name="fk_orderline_order"),
)
```

---

## Variable Naming

### Local Variables

```python
example_service = container.example_service()
example_dto = ExampleDto.model_validate(entity, from_attributes=True)
existing_user = await self._repo.get_by_code_async(code)
```

### Private Attributes

Prefix with single underscore:

```python
class ExampleService:
    def __init__(self, repo: IExampleRepository) -> None:
        self._repo = repo
        self._cache: dict[UUID, Example] = {}
```

### Constants

`UPPER_SNAKE_CASE`, declared at module or class level:

```python
# Module-level
DEFAULT_PAGE_SIZE = 20
MAX_PAGE_SIZE = 200

# Class-level (entity seed references)
class Example(BaseEntity):
    EXAMPLE_DATA: str = "example_data"
    EXAMPLE_DATA_GUID: UUID = UUID("019c198e-b59a-77dd-bb80-8cd6a3a6958e")
```

---

## Function Naming

### Async Methods

The `_async` suffix is **kept** for clarity and consistency with the `.NET` boilerplate. Even though all I/O methods in this project are async, the suffix makes the calling convention obvious:

```python
async def get_async(self, id: UUID) -> ExampleDto: ...
async def create_async(self, param: ExampleParam) -> ExampleDto: ...
async def get_pagination_async(self, query: PaginationQuery) -> ItemCountResponse[ExampleDto]: ...
```

### Booleans

Use a question-form name:

```python
def is_active(self) -> bool: ...
def has_permission(user: UserContext, page: str, event: str) -> bool: ...
async def exists_by_code_async(self, code: str) -> bool: ...
```

### Predicate Helpers

```python
def can_delete(...) -> bool: ...
def should_archive(...) -> bool: ...
```

---

## API Routing Conventions

| Pattern                        | HTTP Method | Description    |
| ------------------------------ | ----------- | -------------- |
| `/api/v1/{resource}`           | POST        | Create         |
| `/api/v1/{resource}/{id}`      | GET         | Get by ID      |
| `/api/v1/{resource}/{id}`      | PUT         | Update by ID   |
| `/api/v1/{resource}/{id}`      | DELETE      | Delete by ID   |
| `/api/v1/{resource}/pagination`| POST        | Paginated list |
| `/api/v1/{resource}/search`    | POST        | Custom search  |

- Resource names are **singular** lowercase (e.g., `/example`, `/product`)
- Use **POST** for pagination because the body carries complex filter/sort specs
- Versioning lives in the URL prefix (`/api/v1/`)

---

## Error Code Naming

```
ERR-{HTTP_STATUS}-{SLUG}
```

- `HTTP_STATUS` — three digits matching the response status
- `SLUG` — short uppercase identifier (≤12 chars)

Examples: `ERR-400-VALIDATION`, `ERR-404-NOTFOUND`, `ERR-409-PG-UNIQUE`.

See [15-error-handling.md](./15-error-handling.md) for the full list.

---

## Permission Code Naming

### Pages

`snake_case`, singular, matches the resource name:

```
example
product
order
employee
```

### Events

`snake_case`, action-oriented:

```
view
upsert
delete
export
import
approve
reject
```

### Combined Permission Key

Stored in Redis as `{page}:{event}`:

```
example:view
example:upsert
product:delete
order:approve
```

---

## Environment Variable Naming

Use `UPPER_SNAKE_CASE` with `__` for nested keys (matches `pydantic-settings.env_nested_delimiter`):

```ini
APP_CODE=app015
DATABASE__POSTGRES__HOST=localhost
JWT__SECRET_KEY=...
SSO__CLIENT_ID=...
```

See [10-configuration.md](./10-configuration.md).

---

## Test Naming

### Files

```
tests/
├── unit/
│   ├── application/
│   │   └── services/
│   │       └── test_example_service.py
│   └── infrastructure/
│       └── repositories/
│           └── test_example_repository.py
└── integration/
    └── api/
        └── test_example_router.py
```

### Test Functions

`test_{unit_under_test}_{scenario}_{expected_outcome}`:

```python
async def test_get_by_id_when_record_exists_returns_dto(): ...
async def test_get_by_id_when_record_not_found_raises_not_found(): ...
async def test_create_when_code_already_exists_raises_conflict(): ...
```

### Fixtures

```python
@pytest.fixture
async def example_service(...): ...

@pytest.fixture
async def seeded_example(...) -> Example: ...
```

---

## Logging Field Naming

Use `snake_case` for all structured log fields:

```python
logger.info("Created example", extra={
    "example_id": str(entity.id),
    "example_code": entity.code,
    "user_id": str(user.user_id),
    "request_id": request_id,
})
```

---

## When in Doubt

1. Match the closest existing example in the codebase.
2. Prefer **clarity** over **brevity** — a longer name that explains intent beats a short cryptic one.
3. Run `ruff` and `mypy --strict` — they enforce many of these conventions automatically.

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Project Setup](02-project-setup.md)
- [Step-by-Step Guide](17-step-by-step-guide.md)

# Domain Layer

## Introduction

The Domain layer contains the core business entities of the application. These are SQLAlchemy 2.0 declarative classes that map to database tables. All entities follow strict naming conventions, inherit from `BaseEntity` (the `IBaseEntity` equivalent), and include standardized audit fields.

---

## Entity Location

All entities are placed in:

```
domain/
└── entities/
    ├── __init__.py
    ├── base_entity.py
    ├── example.py
    ├── developer.py
    ├── developer_user_type.py
    ├── employee.py
    └── employee_user_type.py
```

**Module path:** `pyboilerplate.{appcode}.domain.entities`

---

## BaseEntity (IBaseEntity Equivalent)

Every entity **must** inherit from `BaseEntity` (provided by `pyboilerplate-common` or local `shared/`). This base class defines the standard contract that `BaseRepository` and `BaseCrudService` depend on.

The `BaseEntity` provides these fields:

| Field          | Type              | Description               |
| -------------- | ----------------- | ------------------------- |
| `id`           | `UUID`            | Primary key (UUIDv7)      |
| `name`         | `str`             | Display name              |
| `code`         | `str`             | Unique business code      |
| `is_active`    | `bool`            | Soft delete flag          |
| `created_date` | `datetime`        | Record creation timestamp |
| `updated_date` | `datetime \| None`| Last update timestamp     |
| `deleted_date` | `datetime \| None`| Soft deletion timestamp   |
| `created_by`   | `str \| None`     | Creator's name            |
| `updated_by`   | `str \| None`     | Last updater's name       |
| `deleted_by`   | `str \| None`     | Deleter's name            |

### Reference Implementation

```python
# pyboilerplate/shared/common/base_entity.py
from datetime import datetime, timezone
from uuid import UUID
from sqlalchemy import String, Boolean, DateTime
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from uuid_utils.compat import uuid7


class Base(DeclarativeBase):
    """Root declarative base. All ORM models inherit from this."""
    pass


class BaseEntity(Base):
    """Equivalent of IBaseEntity. Declares standard columns and audit fields.

    Concrete entities must:
      1. Set `__tablename__` following the dbs{appcode}_{entityname} convention
      2. Override columns to set proper `__table_args__` indexes if needed
      3. Use `mapped_column(name="{entity}_{prop}")` for snake_case DB columns
    """
    __abstract__ = True

    id: Mapped[UUID] = mapped_column(primary_key=True, default=lambda: uuid7())
    name: Mapped[str] = mapped_column(String(255), default="")
    code: Mapped[str] = mapped_column(String(255), default="")
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)

    created_date: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(timezone.utc),
    )
    updated_date: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)
    deleted_date: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)
    created_by: Mapped[str | None] = mapped_column(String(255), nullable=True)
    updated_by: Mapped[str | None] = mapped_column(String(255), nullable=True)
    deleted_by: Mapped[str | None] = mapped_column(String(255), nullable=True)
```

---

## Entity Definition Rules

### 1. Table Name

Every entity must declare its table name using `__tablename__` with the convention:

```
dbs{appcode}_{entityname}
```

- `{appcode}` — The project application code (e.g., `015`)
- `{entityname}` — Lowercase entity name

```python
class Example(BaseEntity):
    __tablename__ = "dbs015_example"
```

### 2. Column Names

All inherited columns from `BaseEntity` should be **renamed in subclasses** to follow the `{entityname}_{propertyname}` convention. SQLAlchemy supports this through `mapped_column(name=...)` overrides on the concrete class:

```python
class Example(BaseEntity):
    __tablename__ = "dbs015_example"

    id: Mapped[UUID] = mapped_column("example_id", primary_key=True, default=lambda: uuid7())
    name: Mapped[str] = mapped_column("example_name", String(255), default="")
    code: Mapped[str] = mapped_column("example_code", String(255), default="")
    description: Mapped[str] = mapped_column("example_description", default="")
    order: Mapped[int] = mapped_column("example_order", default=0)
    is_active: Mapped[bool] = mapped_column("example_isactive", default=True)
    created_date: Mapped[datetime] = mapped_column("example_createddate", default=lambda: datetime.now(timezone.utc))
    updated_date: Mapped[datetime | None] = mapped_column("example_updateddate", nullable=True)
    deleted_date: Mapped[datetime | None] = mapped_column("example_deleteddate", nullable=True)
    created_by: Mapped[str | None] = mapped_column("example_createdby", nullable=True)
    updated_by: Mapped[str | None] = mapped_column("example_updatedby", nullable=True)
    deleted_by: Mapped[str | None] = mapped_column("example_deletedby", nullable=True)
```

All column names are **lowercase**.

### 3. Primary Key

The primary key follows the convention `{entityname}_id`:

```python
id: Mapped[UUID] = mapped_column("example_id", primary_key=True, default=lambda: uuid7())
```

> **Note:** Use `uuid7()` from `uuid-utils` as the default. UUIDv7 is time-ordered and significantly more performant for B-tree indexes.

### 4. Max Length

String fields should declare appropriate length limits:

```python
name: Mapped[str] = mapped_column("example_name", String(255), default="")
```

### 5. Indexes

Always define a composite index on `(is_active, code)` for entities queried by code with soft-delete filtering:

```python
from sqlalchemy import Index

class Example(BaseEntity):
    __tablename__ = "dbs015_example"
    __table_args__ = (
        Index("ix_dbs015_example_isactive_code", "example_isactive", "example_code"),
    )
    # ... columns
```

---

## Concrete Example: `Example` Entity

The `Example` entity serves as the reference implementation:

```python
# domain/entities/example.py
from datetime import datetime, timezone
from typing import ClassVar
from uuid import UUID

from sqlalchemy import String, Boolean, DateTime, Index
from sqlalchemy.orm import Mapped, mapped_column
from uuid_utils.compat import uuid7

from pyboilerplate.shared.common.base_entity import BaseEntity


class Example(BaseEntity):
    """Reference entity demonstrating the standard pattern."""

    __tablename__ = "dbs015_example"
    __table_args__ = (
        Index("ix_dbs015_example_isactive_code", "example_isactive", "example_code"),
    )

    id: Mapped[UUID] = mapped_column(
        "example_id", primary_key=True, default=lambda: uuid7()
    )
    name: Mapped[str] = mapped_column("example_name", String(255), default="")
    code: Mapped[str] = mapped_column("example_code", String(255), default="")
    description: Mapped[str] = mapped_column("example_description", default="")
    order: Mapped[int] = mapped_column("example_order", default=0)
    is_active: Mapped[bool] = mapped_column("example_isactive", default=True)

    created_date: Mapped[datetime] = mapped_column(
        "example_createddate",
        DateTime(timezone=True),
        default=lambda: datetime.now(timezone.utc),
    )
    updated_date: Mapped[datetime | None] = mapped_column(
        "example_updateddate", DateTime(timezone=True), nullable=True
    )
    deleted_date: Mapped[datetime | None] = mapped_column(
        "example_deleteddate", DateTime(timezone=True), nullable=True
    )
    created_by: Mapped[str | None] = mapped_column(
        "example_createdby", String(255), nullable=True
    )
    updated_by: Mapped[str | None] = mapped_column(
        "example_updatedby", String(255), nullable=True
    )
    deleted_by: Mapped[str | None] = mapped_column(
        "example_deletedby", String(255), nullable=True
    )

    # Static constants for seed data references
    EXAMPLE_DATA: ClassVar[str] = "example_data"
    EXAMPLE_DATA_ID: ClassVar[UUID] = UUID("019c198e-b59a-77dd-bb80-8cd6a3a6958e")
```

---

## Audit Fields

Every entity inheriting from `BaseEntity` includes these audit fields:

| Field          | Type              | Set When            | Set By                                        |
| -------------- | ----------------- | ------------------- | --------------------------------------------- |
| `is_active`    | `bool`            | Creation / Deletion | Service layer (soft delete sets to `False`)   |
| `created_date` | `datetime`        | Creation            | Default value `datetime.now(timezone.utc)`    |
| `created_by`   | `str \| None`     | Creation            | Service layer reads `name` from `UserContext` |
| `updated_date` | `datetime \| None`| Update              | Service layer                                 |
| `updated_by`   | `str \| None`     | Update              | Service layer reads from `UserContext`        |
| `deleted_date` | `datetime \| None`| Soft Delete         | Service layer                                 |
| `deleted_by`   | `str \| None`     | Soft Delete         | Service layer                                 |

> **Important:** Entities are **never physically deleted** from the database. The `delete_async` method in `BaseCrudService` sets `is_active = False` and stamps `deleted_date` / `deleted_by`.

---

## Seed Data Constants

Entities that require seeded data should expose `ClassVar` constants for their seed UUIDs and codes. This enables referencing seed data across seeders without duplication:

```python
class Example(BaseEntity):
    # ...
    EXAMPLE_DATA: ClassVar[str] = "example_data"
    EXAMPLE_DATA_ID: ClassVar[UUID] = UUID("019c198e-b59a-77dd-bb80-8cd6a3a6958e")
```

---

## User Type Entities

The boilerplate supports a polymorphic user type system. Each user type has:

1. **A main entity** — Represents the user type's profile data (e.g., `Developer`, `Employee`)
2. **A linking entity** — Connects the profile to the central `User` table via `UserType` (e.g., `DeveloperUserType`, `EmployeeUserType`)

This allows different user categories to have different attribute schemas while sharing a unified authentication record.

See [Authentication and Authorization](08-authentication-authorization.md) for the relationship between users, user types, and roles.

---

## Registering Entities for Migrations

For Alembic autogenerate to detect entity changes, **all entities must be imported** in `domain/entities/__init__.py`:

```python
# domain/entities/__init__.py
from pyboilerplate.shared.common.base_entity import Base, BaseEntity
from .example import Example
from .developer import Developer
from .developer_user_type import DeveloperUserType
from .employee import Employee
from .employee_user_type import EmployeeUserType

__all__ = [
    "Base",
    "BaseEntity",
    "Example",
    "Developer",
    "DeveloperUserType",
    "Employee",
    "EmployeeUserType",
]
```

---

## Related Documentation

- [Architecture Overview](01-overview.md)
- [Infrastructure Layer](04-infrastructure-layer.md) — Repositories
- [Application Layer](05-application-layer.md) — Services
- [Naming Conventions](18-naming-conventions.md)
- [Step-by-Step Guide](17-step-by-step-guide.md)

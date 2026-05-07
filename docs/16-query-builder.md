# Query Builder

## Introduction

The boilerplate ships with a dynamic query builder (`pyboilerplate.shared.query_builder`) that translates client-supplied filter, sort, and pagination specifications into SQLAlchemy `Select` statements. This is the Python equivalent of building Expression Trees in `.NET` — except SQLAlchemy 2.0's typed Core API does most of the heavy lifting.

---

## Why a Query Builder?

Without the query builder, every paginated/filterable endpoint reinvents:

- Field resolution (including dot-notation: `category.name`)
- Operator-to-SQL translation
- Sort direction and null handling
- Count + page slicing
- Response shape (`ItemCountResponse`)

With the query builder, services delegate this to a single component:

```python
async def get_pagination_async(self, query: PaginationQuery) -> ItemCountResponse[ExampleDto]:
    stmt = select(Example).where(Example.is_active == True)
    return await self._query_builder.build_pagination(
        query, stmt, model=Example, dto=ExampleDto, session=self._session,
    )
```

---

## Filter Operators

The query builder supports these operators (matching the `.NET` boilerplate's set):

| Operator    | SQL Equivalent                  | Description                |
| ----------- | ------------------------------- | -------------------------- |
| `eq`        | `= value`                       | Equals                     |
| `neq`       | `<> value`                      | Not equals                 |
| `gt`        | `> value`                       | Greater than               |
| `gte`       | `>= value`                      | Greater than or equal      |
| `lt`        | `< value`                       | Less than                  |
| `lte`       | `<= value`                      | Less than or equal         |
| `cn`        | `ILIKE '%value%'`               | Contains (case-insensitive)|
| `nc`        | `NOT ILIKE '%value%'`           | Does not contain           |
| `bw`        | `ILIKE 'value%'`                | Begins with                |
| `ew`        | `ILIKE '%value'`                | Ends with                  |
| `in`        | `IN (...)`                      | In list                    |
| `ni`        | `NOT IN (...)`                  | Not in list                |
| `isnull`    | `IS NULL`                       | Is null                    |
| `notnull`   | `IS NOT NULL`                   | Is not null                |
| `between`   | `BETWEEN a AND b`               | Range (value is `[a, b]`)  |
| `nbetween`  | `NOT BETWEEN a AND b`           | Outside range              |

---

## ExpressionBuilder

The core operator-to-SQL translator.

```python
# shared/query_builder/expression_builder.py
from typing import Any
from sqlalchemy import and_, or_, ColumnElement


_OPERATORS: dict[str, callable] = {
    "eq":      lambda c, v: c == v,
    "neq":     lambda c, v: c != v,
    "gt":      lambda c, v: c > v,
    "gte":     lambda c, v: c >= v,
    "lt":      lambda c, v: c < v,
    "lte":     lambda c, v: c <= v,
    "cn":      lambda c, v: c.ilike(f"%{v}%"),
    "nc":      lambda c, v: ~c.ilike(f"%{v}%"),
    "bw":      lambda c, v: c.ilike(f"{v}%"),
    "ew":      lambda c, v: c.ilike(f"%{v}"),
    "in":      lambda c, v: c.in_(v),
    "ni":      lambda c, v: ~c.in_(v),
    "isnull":  lambda c, v: c.is_(None),
    "notnull": lambda c, v: c.is_not(None),
    "between": lambda c, v: c.between(v[0], v[1]),
    "nbetween": lambda c, v: ~c.between(v[0], v[1]),
}


class ExpressionBuilder:
    def __init__(self, model: type) -> None:
        self._model = model

    def build_filter(self, field: str, operator: str, value: Any) -> ColumnElement[bool]:
        column = self._resolve_column(field)
        op = _OPERATORS.get(operator)
        if op is None:
            raise ValueError(f"Unsupported operator '{operator}'")
        return op(column, value)

    def _resolve_column(self, field: str) -> ColumnElement:
        # Supports dot-notation for relationships: "category.name"
        parts = field.split(".")
        current = self._model
        for part in parts:
            attr = getattr(current, part, None)
            if attr is None:
                raise ValueError(f"Field '{field}' is not valid on {self._model.__name__}")
            current = attr
        return current
```

---

## QueryBuilder

The high-level entry point that composes filters, sorts, and pagination into a finished result set.

```python
# shared/query_builder/query_builder.py
import math
from typing import Generic, TypeVar
from sqlalchemy import Select, select, func
from sqlalchemy.ext.asyncio import AsyncSession
from pydantic import BaseModel

from pyboilerplate.shared.request_response import (
    PaginationQuery,
    ItemCountResponse,
)
from pyboilerplate.shared.query_builder.expression_builder import ExpressionBuilder

ModelT = TypeVar("ModelT")
DtoT = TypeVar("DtoT", bound=BaseModel)


class QueryBuilder(Generic[ModelT, DtoT]):
    async def build_pagination(
        self,
        query: PaginationQuery,
        stmt: Select,
        *,
        model: type[ModelT],
        dto: type[DtoT],
        session: AsyncSession,
    ) -> ItemCountResponse[DtoT]:
        eb = ExpressionBuilder(model)

        # 1. Filters
        for f in query.filters:
            stmt = stmt.where(eb.build_filter(f.field, f.operator, f.value))

        # 2. Search (matches name and code by default)
        if query.search:
            term = f"%{query.search}%"
            stmt = stmt.where(or_(model.name.ilike(term), model.code.ilike(term)))

        # 3. Count BEFORE pagination
        count_stmt = select(func.count()).select_from(stmt.subquery())
        total: int = await session.scalar(count_stmt) or 0

        # 4. Sort
        for s in query.sorts:
            column = eb._resolve_column(s.field)
            ordering = column.asc().nulls_last() if s.direction == "asc" else column.desc().nulls_last()
            stmt = stmt.order_by(ordering)

        # 5. Pagination
        page = query.pagination.page
        page_size = query.pagination.page_size
        stmt = stmt.offset((page - 1) * page_size).limit(page_size)

        # 6. Execute & map
        result = await session.scalars(stmt)
        items = [dto.model_validate(row, from_attributes=True) for row in result]

        return ItemCountResponse(
            items=items,
            count=total,
            page=page,
            page_size=page_size,
            total_pages=math.ceil(total / page_size) if total > 0 else 0,
        )
```

---

## Search

The `search` field on `PaginationQuery` is a free-text search that defaults to matching `name` and `code`. Override per service if your entity needs different searchable columns:

```python
class CustomerService(BaseCrudService):
    SEARCH_FIELDS = ("name", "code", "email", "phone")
```

The `QueryBuilder` reads `cls.SEARCH_FIELDS` (or accepts a parameter) to know which columns to scan.

---

## Sorting and Null Handling

By default, `null` values appear **last** for ascending sorts and **first** for descending sorts (PostgreSQL default). The query builder uses `.nulls_last()` to ensure consistent behavior across databases:

```python
ordering = column.asc().nulls_last() if direction == "asc" else column.desc().nulls_last()
```

To override, pass an explicit `nulls_first=True` flag when constructing `SortCondition` (extension point).

---

## Dot-Notation for Relationships

The expression builder resolves dotted field paths like `category.name`:

```json
{
  "filters": [
    { "field": "category.name", "operator": "cn", "value": "electronics" }
  ]
}
```

For this to work, the `Select` statement must `JOIN` the related table:

```python
stmt = (
    select(Product)
    .join(Product.category)
    .options(joinedload(Product.category))
)
```

---

## Type Conversion

Pydantic v2 handles type coercion when the request is parsed. The query builder receives already-typed values. For edge cases (e.g., date strings in filter values), implement a coercion layer in the `ExpressionBuilder._resolve_column` step using the column's Python type:

```python
def _coerce(self, column: ColumnElement, raw: Any) -> Any:
    py_type = column.type.python_type
    if py_type is datetime and isinstance(raw, str):
        return datetime.fromisoformat(raw)
    if py_type is UUID and isinstance(raw, str):
        return UUID(raw)
    return raw
```

---

## Service Integration

```python
class ExampleService(BaseCrudService):
    async def get_pagination_async(self, query: PaginationQuery) -> ItemCountResponse[ExamplePaginationDto]:
        stmt = select(Example).where(Example.is_active == True)
        return await self._query_builder.build_pagination(
            query,
            stmt,
            model=Example,
            dto=ExamplePaginationDto,
            session=self._session,
        )
```

The query builder is registered as a per-request `Factory` in the DI container so it can use the active session.

---

## Related Documentation

- [Application Layer](05-application-layer.md)
- [Infrastructure Layer](04-infrastructure-layer.md)
- [Request/Response Patterns](13-request-response-patterns.md)

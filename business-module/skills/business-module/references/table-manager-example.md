# Table Manager Module — Complete Reference

Reference implementation of a business module for dynamic table operations.

## File Listing

```
modules/table_manager/
├── __init__.py              # 50 lines - re-exports
├── facade.py                # 280 lines - TableManager class
├── domain/
│   ├── __init__.py          # 30 lines
│   ├── value_objects.py     # 162 lines - SqlColumnType, SchemaName, TableName, ColumnName
│   ├── entities.py          # 68 lines - Column, TableSchema
│   └── exceptions.py        # 48 lines - TableManagerError hierarchy
└── application/
    ├── __init__.py          # 42 lines
    ├── dtos.py              # 45 lines - ColumnInfo, TableInfo, TableStats
    ├── ports.py             # 43 lines - TableStoragePort Protocol
    └── use_cases.py         # 172 lines - Commands, Queries, TableUseCases

infrastructure/table_storage/
├── __init__.py              # 6 lines
├── sql_builder.py           # 180 lines - SafeSqlBuilder
├── adapters.py              # 177 lines - DjangoTableAdapter
└── factory.py               # 8 lines - get_table_adapter()
```

## Domain Layer

### Value Objects

Immutable, self-validating types. Use `frozen=True` dataclasses.

```python
# domain/value_objects.py
from dataclasses import dataclass
from enum import Enum
from typing import ClassVar
import re

class SqlColumnType(Enum):
    """Supported SQL column types."""
    TEXT = "text"
    INTEGER = "integer"
    NUMERIC = "numeric"
    # ...
    
    @classmethod
    def from_string(cls, value: str) -> "SqlColumnType":
        """Create from string, case-insensitive with aliases."""
        aliases = {"varchar": cls.TEXT, "int": cls.INTEGER}
        normalized = value.lower().strip()
        return aliases.get(normalized, cls(normalized))


@dataclass(frozen=True)
class TableName:
    identifier: str
    schema: SchemaName | None = None
    
    MAX_LENGTH: ClassVar[int] = 63
    PATTERN: ClassVar[re.Pattern] = re.compile(r'^[a-z_][a-z0-9_]*$')
    RESERVED_WORDS: ClassVar[frozenset] = frozenset({'select', 'from', ...})
    
    def __post_init__(self) -> None:
        stripped = self.identifier.strip().lower()
        if not stripped:
            raise ValueError("Table name cannot be empty")
        if len(stripped) > self.MAX_LENGTH:
            raise ValueError(f"Table name cannot exceed {self.MAX_LENGTH} characters")
        if not self.PATTERN.match(stripped):
            raise ValueError(f"Invalid table name: {stripped}")
        if stripped in self.RESERVED_WORDS:
            raise ValueError(f"Reserved SQL keyword: {stripped}")
        object.__setattr__(self, "identifier", stripped)
    
    @classmethod
    def from_qualified(cls, qualified_name: str) -> "TableName":
        """Parse 'schema.table' or just 'table'."""
        if "." in qualified_name:
            schema, table = qualified_name.split(".", 1)
            return cls(identifier=table, schema=SchemaName(schema))
        return cls(identifier=qualified_name)
    
    @property
    def qualified(self) -> str:
        if self.schema:
            return f"{self.schema.value}.{self.identifier}"
        return self.identifier
```

### Entities

Mutable objects with identity. Aggregate roots enforce invariants.

```python
# domain/entities.py
@dataclass
class Column:
    name: ColumnName
    sql_type: SqlColumnType
    nullable: bool = True
    primary_key: bool = False
    
    def __post_init__(self) -> None:
        if self.primary_key:
            object.__setattr__(self, "nullable", False)


@dataclass
class TableSchema:
    """Aggregate root — enforces table invariants."""
    name: TableName
    columns: list[Column] = field(default_factory=list)
    
    def __post_init__(self) -> None:
        if not self.columns:
            raise ValueError("TableSchema must have at least one column")
        names = [col.name.value for col in self.columns]
        if len(names) != len(set(names)):
            raise ValueError("Column names must be unique")
```

### Exceptions

Domain-specific exception hierarchy.

```python
# domain/exceptions.py
class TableManagerError(Exception):
    """Base exception for table manager errors."""

class InvalidIdentifierError(TableManagerError):
    def __init__(self, identifier: str, reason: str):
        self.identifier = identifier
        self.reason = reason
        super().__init__(f"Invalid identifier '{identifier}': {reason}")

class TableNotFoundError(TableManagerError):
    def __init__(self, table_name: str):
        self.table_name = table_name
        super().__init__(f"Table '{table_name}' not found")
```

## Application Layer

### DTOs

Immutable data containers for API boundaries.

```python
# application/dtos.py
@dataclass(frozen=True)
class TableInfo:
    name: str
    schema: str | None
    columns: list[ColumnInfo]
    
    @property
    def qualified_name(self) -> str:
        return f"{self.schema}.{self.name}" if self.schema else self.name
```

### Ports

Protocol interfaces — the contracts adapters must fulfill.

```python
# application/ports.py
from typing import Protocol, Sequence
import pandas as pd

class TableStoragePort(Protocol):
    """Port for dynamic table storage operations."""
    
    def create_schema(self, schema: SchemaName, if_not_exists: bool = True) -> None: ...
    def create_table(self, table_schema: TableSchema, if_not_exists: bool = True) -> None: ...
    def table_exists(self, table_name: TableName) -> bool: ...
    def drop_table(self, table_name: TableName, if_exists: bool = True) -> None: ...
    def insert_dataframe(self, table_name: TableName, df: pd.DataFrame) -> int: ...
```

### Use Cases

Commands (mutations), Queries (reads), and orchestrator.

```python
# application/use_cases.py
@dataclass
class CreateTableCommand:
    table_name: str
    columns: dict[str, str]
    schema: str | None = None
    if_not_exists: bool = True


class TableUseCases:
    def __init__(self, storage: TableStoragePort):
        self._storage = storage
    
    def create_table(self, command: CreateTableCommand) -> TableInfo:
        table_schema = TableSchema.from_dict(
            table_name=command.table_name,
            columns=command.columns,
            schema=command.schema,
        )
        if not command.if_not_exists and self._storage.table_exists(table_schema.name):
            raise TableAlreadyExistsError(table_schema.name.qualified)
        self._storage.create_table(table_schema, if_not_exists=command.if_not_exists)
        return self._storage.get_table_info(table_schema.name)
```

## Infrastructure Layer

### Adapters

Concrete implementations that explicitly inherit from Protocol.

```python
# infrastructure/table_storage/adapters.py
from modules.table_manager.application.ports import TableStoragePort

class DjangoTableAdapter(TableStoragePort):  # EXPLICIT inheritance
    def __init__(self):
        vendor = connection.vendor
        self._vendor = {"sqlite": DatabaseVendor.SQLITE, "postgresql": DatabaseVendor.POSTGRESQL}[vendor]
        self._sql = SafeSqlBuilder(self._vendor)
    
    def create_table(self, table_schema: TableSchema, if_not_exists: bool = True) -> None:
        sql = self._sql.create_table(table_schema, if_not_exists)
        with connection.cursor() as cursor:
            cursor.execute(sql)
```

### Factory

Simple factory function — keeps adapter instantiation in one place.

```python
# infrastructure/table_storage/factory.py
def get_table_adapter() -> DjangoTableAdapter:
    return DjangoTableAdapter()
```

## Facade

The public API — hides internal structure.

```python
# facade.py
class TableManager:
    def __init__(self, adapter: TableStoragePort | None = None):
        if adapter is None:
            # Inline import to avoid circular dependency
            from infrastructure.table_storage.factory import get_table_adapter
            adapter = get_table_adapter()
        self._adapter = adapter
        self._use_cases = TableUseCases(adapter)
    
    def create_table(self, table_name: str, columns: dict[str, str], ...) -> TableInfo:
        """Public API method with clean signature."""
        return self._use_cases.create_table(CreateTableCommand(...))
```

## Public Exports

```python
# __init__.py
from .facade import TableManager
from .application.dtos import ColumnInfo, TableInfo, TableStats
from .domain.exceptions import (
    DataInsertionError, InvalidIdentifierError, SchemaNotFoundError,
    TableAlreadyExistsError, TableManagerError, TableNotFoundError,
)

__all__ = [
    "TableManager",
    "TableInfo", "ColumnInfo", "TableStats",
    "TableManagerError", "InvalidIdentifierError", "TableNotFoundError",
    "TableAlreadyExistsError", "SchemaNotFoundError", "DataInsertionError",
]
```

## Usage

```python
from modules.table_manager import TableManager, TableNotFoundError

manager = TableManager()
manager.ensure_schema("datasets")
manager.create_table("datasets.population", {
    "geo_code": "text",
    "year": "integer",
    "value": "numeric",
})
manager.insert_dataframe("datasets.population", df)

if manager.table_exists("datasets.population"):
    stats = manager.get_stats("datasets.population")
    print(f"Rows: {stats.row_count}")
```

## Testing with DI

```python
# Use Protocol for type safety
class FakeTableAdapter(TableStoragePort):
    def __init__(self):
        self.tables: dict[str, TableSchema] = {}
    
    def create_table(self, schema: TableSchema, if_not_exists: bool = True) -> None:
        self.tables[schema.name.qualified] = schema

# Inject fake in tests
def test_create_table():
    fake = FakeTableAdapter()
    manager = TableManager(adapter=fake)
    manager.create_table("test.users", {"id": "integer"})
    assert "test.users" in fake.tables
```

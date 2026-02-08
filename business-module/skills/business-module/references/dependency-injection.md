# Dependency Injection with python-injector

All adapters are created and wired by DI containers using python-injector. Never instantiate adapters manually.

## DI Entry Points

```
cli/container.py              # CLI dependency wiring (primary)
infrastructure/di.py          # Web/API dependency wiring (if separate)
```

## Module Pattern

```python
# cli/container.py
from __future__ import annotations
from typing import TYPE_CHECKING
from injector import Injector, Module, provider, singleton

if TYPE_CHECKING:
    from modules.table_manager import TableManager
    from modules.dataset_ingestion import DatasetIngestor
    from modules.dataset_ingestion.application.ports import JobRepository

class AtlasModule(Module):
    """Injector module providing application dependencies."""

    @singleton
    @provider
    def provide_table_manager(self) -> "TableManager":
        """Provide TableManager instance."""
        from modules.table_manager import TableManager
        return TableManager()

    @singleton
    @provider
    def provide_job_repository(self) -> "JobRepository":
        """Provide JobRepository instance."""
        from infrastructure.ingestion.factory import get_job_repository
        return get_job_repository()

    @singleton
    @provider
    def provide_ingestor(
        self,
        table_manager: "TableManager",
        job_repo: "JobRepository",
    ) -> "DatasetIngestor":
        """Provide DatasetIngestor with dependencies injected."""
        from modules.dataset_ingestion import DatasetIngestor
        return DatasetIngestor(
            table_manager=table_manager,
            job_repo=job_repo,
        )


def create_container() -> Injector:
    """Create and configure the DI container."""
    return Injector([AtlasModule()])


# Global container — lazy initialization
_container: Injector | None = None


def get_container() -> Injector:
    """Get the global container instance."""
    global _container
    if _container is None:
        _container = create_container()
    return _container


def reset_container() -> None:
    """Reset the global container for testing."""
    global _container
    _container = None
```

## Provider Rules

1. **Use `@singleton` for stateful adapters** — repositories, API clients, connection pools
2. **Lazy imports inside providers** — avoid circular dependencies at import time
3. **Type hints in `TYPE_CHECKING` block** — enables IDE support without runtime imports
4. **Providers can depend on other providers** — injector resolves the dependency graph

## Factory Functions (for convenience)

```python
# cli/container.py (continued)
def get_table_manager() -> "TableManager":
    """Get TableManager from container."""
    from modules.table_manager import TableManager
    return get_container().get(TableManager)

def get_ingestor() -> "DatasetIngestor":
    """Get DatasetIngestor from container."""
    from modules.dataset_ingestion import DatasetIngestor
    return get_container().get(DatasetIngestor)
```

## Usage

```python
# WRONG - manual instantiation
from infrastructure.geography import DjangoGeographyRepository
repo = DjangoGeographyRepository()  # Don't do this

# RIGHT - get from container
from cli.container import get_container
from modules.table_manager import TableManager
manager = get_container().get(TableManager)

# RIGHT - use factory function
from cli.container import get_table_manager
manager = get_table_manager()

# RIGHT - inject via constructor (for use cases)
class MyUseCase:
    def __init__(self, repo: GeographyRepository):  # Injected by container
        self._repo = repo
```

## Testing with DI

```python
# tests/conftest.py
import pytest
from injector import Injector, Module, provider
from modules.table_manager.application.ports import StoragePort

class TestModule(Module):
    """Test module with mock adapters."""

    @provider
    def provide_storage(self) -> StoragePort:
        return InMemoryStorageAdapter()

@pytest.fixture
def test_container() -> Injector:
    """Provide test container with mocks."""
    return Injector([TestModule()])

@pytest.fixture
def table_manager(test_container: Injector) -> TableManager:
    """Provide TableManager with test dependencies."""
    from modules.table_manager import TableManager
    return test_container.get(TableManager)
```

## When to Use Singletons

| Type | Singleton? | Reason |
|------|------------|--------|
| Repositories | Yes | Database connections, caching |
| API clients | Yes | Connection pooling, auth state |
| Facades | Yes | Stateless, but expensive to create |
| Use cases | No | Stateless, cheap to create |
| DTOs | No | Data containers, always new |

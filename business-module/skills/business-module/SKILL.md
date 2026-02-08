---
name: business-module
description: Create clean architecture business modules with domain layer, application layer, and infrastructure adapters. Use when building new bounded contexts, feature modules, or refactoring existing code into proper module boundaries. Follows ports & adapters pattern with explicit Protocol implementation.
---

# Business Module Creation

Create self-contained business modules following clean architecture principles.

## Core Principle

**Modules contain only domain and application layers.** Infrastructure adapters live separately in `infrastructure/` to enforce layer discipline. Modules define ports (interfaces); infrastructure implements them.

## Non-Negotiables vs Escape Hatches

### Non-Negotiables (NEVER violate)

| Rule | Rationale |
|------|-----------|
| No imports inside functions | Makes dependencies invisible; breaks tooling |
| Domain layer has zero external imports | Keeps business logic portable and testable |
| No infrastructure imports in modules | Modules must be infrastructure-agnostic |
| Production code obtains adapters via DI | Ensures consistent wiring and testability |
| Adapters explicitly inherit from Protocol | Enables type checking and IDE support |

### Escape Hatches (testing and scripts only)

| Pattern | When Allowed | Where Allowed | How to Mark |
|---------|--------------|---------------|-------------|
| Facade with optional adapter | Unit tests, REPL exploration | `tests/`, REPL only | Type hint as `StoragePort | None` |
| Direct adapter instantiation | Integration test fixtures | `tests/conftest.py` or test modules | — |
| Hard-coded configuration | One-off scripts, demos | `scripts/`, `examples/` only | Comment: `# DEMO ONLY` |

**Hard constraints:**
- Escape hatches are **forbidden** in `modules/` and `infrastructure/`
- Hard-coded config with `# DEMO ONLY` is not a license to skip DI — it's for throwaway scripts
- If you're tempted to use an escape hatch in production code, you need DI instead

**Rule:** If code runs in production, it uses DI. No exceptions.

## Decision Cheatsheet

When uncertain where code belongs, ask these questions:

| Question | Answer Points To |
|----------|------------------|
| Is this about meaning, rules, or policy? | **Domain** (entities, value objects) |
| Is this about orchestrating a workflow? | **Application** (use case) |
| Is this about talking to something external? | **Infrastructure** (adapter) |
| Does this answer *what* should happen? | **Use case** |
| Does this answer *how* it happens? | **Adapter** |
| Is this the only thing external callers touch? | **Facade** |
| Does this define a capability without implementation? | **Port** (Protocol) |

**Quick tests:**
- Can this code run without any imports? → Domain
- Does this code need to know about databases/APIs/files? → Infrastructure
- Would deleting this break the business rules? → Domain or Application
- Would deleting this break only the wiring? → Infrastructure or Facade

## Module Sizing and Scope

### Scope Rule

A module should represent **one cohesive business capability** that tends to change for the same reasons. Avoid "grab bag" modules (too big) and "single-function" modules (too small).

### When a Module Is Too Big (split triggers)

Split a module when **any** of these are true:

* It has **multiple independent reasons to change** (e.g., ingestion rules + geography resolution + billing logic).
* It contains **two+ aggregates** that rarely change together.
* It exposes **two distinct public APIs** used by different callers.
* The application layer becomes a "service soup" where use cases no longer share the same core concepts.

### When a Module Is Too Small (merge triggers)

Merge or keep code in an existing module when:

* It's just a thin wrapper around one adapter with no domain concepts.
* It exists only to "organize files" (no clear bounded context).
* It can't define at least **one meaningful invariant**, value object, or domain exception.

### File/Class Size Guidance (non-goal, but a smell)

Large files/classes aren't automatically wrong, but they're a **smell**. If a single file/class grows past what a human can hold in working memory, first try splitting by **conceptual seams** (commands vs queries, aggregates, policy objects), not by "helpers".

> Rule of thumb: **split by reasons-to-change**, not by line count.

## Module Structure

```
modules/<module_name>/
├── __init__.py              # Public API (re-exports from facade)
├── facade.py                # High-level facade class
├── domain/
│   ├── __init__.py          # Domain exports
│   ├── value_objects.py     # Immutable validated types
│   ├── entities.py          # Business entities (aggregate roots)
│   └── exceptions.py        # Domain-specific exceptions
└── application/
    ├── __init__.py          # Application exports
    ├── dtos.py              # Data transfer objects
    ├── ports.py             # Protocol interfaces
    └── use_cases.py         # Commands, queries, orchestrator

infrastructure/<adapter_name>/       # Named by adapter type, not module
├── __init__.py
├── adapters.py              # Concrete implementations
├── factory.py               # Adapter factory functions
└── [helpers].py             # Implementation-specific helpers
```

### Infrastructure Naming

Name infrastructure packages by what they adapt to, not the module they serve:
- `infrastructure/table_storage/` — PostgreSQL table operations
- `infrastructure/datahub/` — DataHub API integration
- `infrastructure/profiling/` — Datasculpt profiler wrapper

One infrastructure package may serve one module, or multiple related modules.

### Extended Domain/Application Files

The standard files (value_objects, entities, exceptions, ports, dtos, use_cases) cover most cases. Add extra files when a concern is complex enough to warrant separation:

```
domain/
├── value_objects.py
├── entities.py
├── exceptions.py
├── alias_entities.py        # Extended: separate entity group
└── alias_value_objects.py   # Extended: related value objects

application/
├── ports.py
├── dtos.py
├── use_cases.py
├── alias_ports.py           # Extended: separate port group
└── detectors.py             # Extended: detection/inference logic
```

**When to extend:** The concern has 3+ types/functions AND its own domain concepts.

### Sub-packages Within Modules

Create a sub-package when a concern could theoretically be extracted to a separate module:

```
modules/<module_name>/<subpackage>/
├── __init__.py      # Public exports with __all__
├── <main>.py        # Primary service/logic
└── <supporting>.py  # Supporting classes
```

**Examples:**
- `geography/resolution/` — Fuzzy matching and geography resolution
- `dataset_ingestion/reshaping/` — Data transformation strategies

**Do NOT create sub-packages for:**
- Simple grouping or organizational convenience
- Alternative implementations of the same logic
- Helpers that only support a single use case
- Code split purely to reduce file length
- Code without its own domain concepts

**Counterexample:** A 500-line `use_cases.py` with 8 related use cases does NOT need splitting. File length alone is never justification. Split only when a subset has distinct domain concepts that could theoretically become a separate module.

## Implementation Order

1. **Domain layer** — Value objects, entities, exceptions (no dependencies)
2. **Application layer** — Ports, DTOs, use cases (depends on domain)
3. **Infrastructure adapter** — Concrete implementation (depends on application ports)
4. **Facade** — Public API wiring everything together
5. **Migration** — Update consumers to use new module

## Layer Rules

| Layer | May Import | Must NOT Import |
|-------|------------|-----------------|
| Domain | stdlib only | Application, Infrastructure |
| Application | Domain | Infrastructure |
| Infrastructure | Domain, Application | Other infrastructure (use ports) |
| Facade | All internal layers | — |

**Critical:** Never import from `infrastructure/` inside a module. Modules are infrastructure-agnostic.

### Cross-Module Dependency Rule (Hard)

Modules must not import from other modules' internals (`domain/`, `application/`, `infrastructure/`).

**Forbidden:**
```python
from modules.other.domain.entities import SomeEntity      # ❌
from modules.other.application.use_cases import SomeUseCase  # ❌
from infrastructure.other.adapters import SomeAdapter     # ❌
```

**Allowed:**
```python
# Option 1: Import from public API only
from modules.other import PublicFacade, ExportedDTO  # ✓ explicit exports

# Option 2: Define a port in consumer, inject adapter that calls provider
class OtherModulePort(Protocol):
    def get_data(self, id: str) -> MyDTO: ...  # ✓ consumer owns the contract
```

**Rationale:** Prevents bounded contexts from forming a type graph and avoids circular imports.

### Domain Exception Rule (Hard)

Domain code must raise domain exceptions, not `ValueError`, `TypeError`, or framework exceptions.

```python
# WRONG
def validate(self) -> None:
    if not self.name:
        raise ValueError("Name required")  # ❌ generic exception

# RIGHT
def validate(self) -> None:
    if not self.name:
        raise InvalidEntityError("Name required")  # ✓ domain exception
```

**Rules:**
- Domain validation failures → module's base domain exception subclasses
- Adapters must translate external exceptions into domain/application exceptions at the boundary
- Never let `IntegrityError`, `ConnectionError`, `HTTPError` etc. propagate past adapters

## Dependency Injection

**Production code MUST obtain adapters via DI containers.** This is non-negotiable.

```python
# WRONG - manual instantiation in production
repo = DjangoGeographyRepository()
facade = ModuleFacade(repo)  # Bypasses DI

# WRONG - inline import anywhere
def some_function():
    from infrastructure.adapters import SomeAdapter  # NEVER
    ...

# RIGHT - get facade from container
from infrastructure.di import get_module_facade
facade = get_module_facade()

# RIGHT - inject via constructor (container provides dependency)
class MyUseCase:
    def __init__(self, repo: RepositoryPort):
        self._repo = repo
```

**Key concepts:**
- `Module` class with `@provider` methods for wiring
- `@singleton` for stateful adapters (repositories, clients)
- All imports at module top level (including in providers)
- Providers can depend on other providers (injector resolves the graph)

See [references/dependency-injection.md](references/dependency-injection.md) for complete patterns and examples.

## Quick Reference

### Value Objects (domain/value_objects.py)

```python
@dataclass(frozen=True)
class TableName:
    identifier: str
    schema: SchemaName | None = None

    MAX_LENGTH: ClassVar[int] = 63
    PATTERN: ClassVar[re.Pattern] = re.compile(r'^[a-z_][a-z0-9_]*$')

    def __post_init__(self) -> None:
        if not self.PATTERN.match(self.identifier):
            raise InvalidTableNameError(f"Invalid identifier: {self.identifier}")
        # Use object.__setattr__ for frozen dataclass mutations
        object.__setattr__(self, "identifier", self.identifier.lower())
```

### Ports (application/ports.py)

**Port Semantics Rule:** Ports represent capabilities, not decisions.

| Ports MAY | Ports MUST NOT |
|-----------|----------------|
| Store, fetch, execute | Infer meaning |
| Read/write external systems | Apply business rules |
| | Make policy decisions |
| | Transform or normalize data |

**Port type rules:**
- Port methods speak in domain entities, application DTOs, or primitives
- Serialization/deserialization happens inside adapters, not in port signatures
- Framework types (`DataFrame`, `HttpResponse`, `Model`) belong in adapters, not ports

Any method that answers "what should we do?" belongs in application or domain code, not a port.

```python
# GOOD - mechanical operations
class StoragePort(Protocol):
    """Interface for storage operations."""
    def save(self, entity: Entity) -> None: ...
    def get(self, id: EntityId) -> Entity | None: ...

# BAD - business logic in port
class StoragePort(Protocol):
    def infer_schema(self, df: DataFrame) -> TableSchema: ...  # NO: "infer" = decision
    def validate_entity(self, entity: Entity) -> bool: ...     # NO: validation = rule
    def choose_storage_tier(self, size: int) -> str: ...       # NO: policy decision
```

### Adapters (infrastructure/adapters.py)

```python
from modules.table_manager.application.ports import StoragePort

class PostgresAdapter(StoragePort):  # EXPLICIT Protocol inheritance
    """Concrete implementation."""
    def save(self, entity: Entity) -> None:
        # Implementation
```

### Facade (facade.py)

**Facade Rules:**

| Facades MAY | Facades MUST NOT |
|-------------|------------------|
| Translate public inputs into use-case calls | Contain business rules |
| Compose multiple use cases | Perform validation beyond basic type coercion |
| Re-export DTOs and exceptions | Access infrastructure APIs directly |
| | Add retries, logging, or cross-cutting concerns |
| | Bypass use cases "for convenience" |

The facade is a thin translation layer. If you're adding logic, it belongs in a use case.

**Production pattern** — adapter is required, provided by DI:

```python
class ModuleManager:
    """Public API for the module. Receives dependencies via constructor."""

    def __init__(self, adapter: StoragePort):
        self._adapter = adapter
        self._use_cases = UseCases(adapter)

    def create(self, name: str) -> EntityInfo:
        return self._use_cases.create(name)
```

**Test/REPL escape hatch** — optional adapter for unit tests only:

```python
class ModuleManager:
    """Public API. Optional adapter is an ESCAPE HATCH for testing."""

    def __init__(self, adapter: StoragePort | None = None):
        # ESCAPE HATCH: only for unit tests and REPL exploration
        if adapter is None:
            adapter = InMemoryAdapter()  # Test double, NOT production adapter
        self._adapter = adapter
        self._use_cases = UseCases(adapter)
```

**Rules:**
- Production code ALWAYS provides the adapter via DI
- The `None` default ONLY instantiates test doubles, never production adapters
- Never use inline imports to fetch adapters

### Public API (__init__.py)

**Export only what external callers need.** Typically this is just the facade and ports.

```python
from .facade import ModuleManager
from .application.ports import StoragePort  # Only if external code implements this port

__all__ = ["ModuleManager", "StoragePort"]
```

**Do NOT export:**
- DTOs (callers receive them from facade methods, don't construct them)
- Domain entities or value objects (internal implementation details)
- Exceptions (catch at facade boundary, return error DTOs or re-raise as facade-level errors)
- Use cases (facade is the only entry point)

**Exception:** Export a DTO only if external code must construct it as input to a facade method. Even then, prefer primitive parameters.

## Test Structure

```
tests/module_tests/<module_name>/
├── __init__.py
├── unit/
│   ├── test_value_objects.py
│   ├── test_entities.py
│   ├── test_use_cases.py
│   └── test_facade.py
└── integration/
    └── test_integration.py

tests/infra_tests/<adapter_name>/
├── __init__.py
└── test_adapters.py
```

**Critical:** Test directories must NOT shadow package names. Use `module_tests/` not `modules/`.

### Test Invariants

| Test Type | Exercises | Uses | Touches Real Systems |
|-----------|-----------|------|----------------------|
| Unit | Domain and application logic | Fake/in-memory adapters | Never |
| Integration | Infrastructure adapters | Real adapters | Always |

**Rules:**
- Unit tests inject fake adapters; they NEVER touch databases, APIs, or filesystems
- Integration tests use real adapters against real systems (test DB, staging API)
- Never mix the two in the same test — no "partial mocks" or "kind of real" setups
- If a test needs both business logic AND real infrastructure, split it into two tests

## Checklist

### Non-Negotiables
- [ ] No imports inside functions (all imports at module top level)
- [ ] Module contains only domain/ and application/ (no infrastructure)
- [ ] Domain has no external dependencies
- [ ] Production code obtains adapters via DI container only
- [ ] Adapters explicitly inherit from Protocol

### Port Design
- [ ] Ports are Protocols in application layer
- [ ] Ports contain only mechanical operations (store, fetch, execute)
- [ ] No inference, validation, or policy logic in ports

### Structure
- [ ] DI wiring uses python-injector Module with `@provider` methods
- [ ] Facade is the only public entry point
- [ ] `__init__.py` exports only facade and ports (no DTOs, entities, exceptions)
- [ ] All functions have type annotations
- [ ] Exceptions are domain-specific, not generic

### Testing
- [ ] Tests use dependency injection, not patching
- [ ] Facade escape hatch only instantiates test doubles, never production adapters

## References

- [references/dependency-injection.md](references/dependency-injection.md) — DI patterns, testing, singleton guidance
- [references/table-manager-example.md](references/table-manager-example.md) — Complete module implementation
- [references/failure-patterns.md](references/failure-patterns.md) — 16 anti-patterns with symptoms, causes, and fixes

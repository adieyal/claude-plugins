# 📄 **Document 1: Domain Layer Standard**

**Filename:** `domain-layer-standard.md`
**Role:** *Normative specification. Binding rules.*

---

# Domain Layer Standard

**Version:** 1.1
**Status:** Binding Specification
**Last Updated:** 2026-01-09

## 1. Purpose

The domain layer defines and protects the core business logic of your application.
It contains *what the business does*, not *how the system performs it*.

The domain layer MUST remain independent of:

* frameworks (Django, Celery, DRF, etc.)
* infrastructure (ORM models, external APIs, queues)
* application layer (use cases, DTOs)

---

## 2. Responsibilities

The domain layer **MUST**:

* Define rich domain entities and value objects
* Express business rules and invariants
* Contain pure business logic (calculations, validations, transformations)
* Coordinate entity behavior via domain services
* Define outbound ports (interfaces the domain requires from infrastructure)
* Provide domain exceptions (business-level errors)
* Stay completely deterministic and side-effect free

The domain layer **MUST NOT**:

* Import or depend on Django models, database objects, or ORM APIs
* Import anything from the application layer
* Perform I/O (network, DB, disk, queues)
* Contain use cases
* Contain DTOs that belong to the application layer
* Contain framework configuration (settings, tasks, serializers, etc.)
* Contain business logic in data carriers (anti-pattern)

---

## 3. Allowed Types of Domain Objects

The domain layer may contain only these object types:

### 3.1 **Entities**

Objects with identity and lifecycle, encapsulating rules and behavior.

### 3.2 **Value Objects**

Immutable objects defined by their attributes and invariants.

### 3.3 **Domain Services**

Business logic that spans multiple entities or aggregates.

### 3.4 **Aggregates**

Entities + associated objects that form a consistency boundary.

### 3.5 **Domain Events** *(optional but encouraged)*

Represent meaningful state changes inside domain.

### 3.6 **Ports (Outbound Interfaces)**

Pure abstract protocols describing what the domain needs from infrastructure.

### 3.7 **Exceptions**

Domain errors representing violated business rules.

---

## 4. Domain Object Rules

### 4.1 Entities

Entities MUST:

* Encapsulate behavior and enforce invariants
* Expose methods that maintain internal consistency
* Avoid leaking internal structure
* NOT call frameworks or infrastructure

Entities MUST NOT:

* Persist themselves
* Query the database
* Access Django models
* Perform side effects

---

### 4.2 Value Objects

Value objects MUST:

* Be immutable
* Have value-based equality
* Contain no business logic beyond their invariant rules

**Implementation Options:**

**Option A: Frozen Dataclass (simple cases)**
```python
@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str = "AUD"
```

**Option B: Pydantic BaseModel (validation, serialization)**
```python
class InvoiceAnalysisRun(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    run_id: UUID = Field(default_factory=uuid4)
    provider: str
    status: RunStatus = RunStatus.COMPLETED
```

**When to use Pydantic:**
* Need JSON serialization (`model_dump()`)
* Need validation with `Field()` constraints
* Need factory defaults (`default_factory`)
* Working with external data that needs parsing

Value objects MUST NOT:

* Have identity (no `id` attributes)
* Access infrastructure
* Depend on framework objects

### 4.2.1 Updating Immutable Objects

Use `model_copy(update={})` for Pydantic or `dataclasses.replace()` for dataclasses:

```python
# Pydantic
updated_run = run.model_copy(update={"status": RunStatus.ACCEPTED})

# Dataclass
updated_money = replace(money, amount=Decimal("100"))
```

---

### 4.3 Domain Services

Domain services MUST:

* Encapsulate business logic that doesn’t naturally fit within entities
* Use injected dependencies via ports
* Remain deterministic
* NOT perform I/O
* NOT import infrastructure implementations

---

### 4.4 Aggregates

Aggregates MUST:

* Protect consistency
* Be modified only via aggregate root
* Own their lifecycle rules
* Prevent external mutation of nested members

### 4.4.1 Mutable Root / Immutable Children Pattern

Aggregates MAY use a mutable root that manages immutable child objects:

```python
class InvoiceAnalysisStore(BaseModel):
    """Mutable aggregate root managing immutable analysis runs."""
    model_config = ConfigDict(extra="allow", frozen=False)

    revision: int = 0  # Monotonic counter for change tracking
    analysis_runs: Dict[RunId, InvoiceAnalysisRun] = Field(default_factory=dict)
    active_run_id: Optional[RunId] = None
    accepted_run_id: Optional[RunId] = None

    def record_run(self, **kwargs) -> InvoiceAnalysisRun:
        """Create and store a new immutable run."""
        run = InvoiceAnalysisRun(**kwargs)
        self.analysis_runs[run.json_key()] = run
        self.active_run_id = run.json_key()
        self.revision += 1
        return run

    def accept(self, run_id: RunId) -> None:
        """Accept a run and reject all others."""
        for other_id in self.analysis_runs:
            new_status = RunStatus.ACCEPTED if other_id == run_id else RunStatus.REJECTED
            self._set_status(other_id, new_status)
        self.accepted_run_id = run_id
        self.revision += 1
```

**Key characteristics:**
* Root is mutable (`frozen=False`) to manage state
* Children are immutable (`frozen=True`)
* Updates to children create new instances via `model_copy(update={})`
* `revision` counter enables change tracking for UI polling

---

### 4.5 Domain Events

Domain events MAY be used when:

* domain objects need to signal changes
* multiple handlers must react to a single change
* side effects must be deferred to the application layer

Events MUST:

* Be immutable
* Carry only domain primitives/value objects

---

## 5. Ports (Outbound Interfaces)

The domain layer may declare outbound ports as `Protocol` interfaces.

Ports MUST:

* Describe behavior needed from infrastructure
* Use domain entities/value objects in signatures
* NOT reference application DTOs
* Remain stable even if infrastructure changes

Ports MUST NOT:

* Import Django models
* Return Django models
* Return application DTOs

### 5.1 Runtime Checkable Protocols

Use `@runtime_checkable` for protocols that may need `isinstance()` checks:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class IInvoiceRepository(Protocol):
    """Repository interface for invoice operations."""

    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        ...

    def save_metadata(self, invoice: InvoiceLike, store: InvoiceAnalysisStore) -> None:
        ...
```

### 5.2 TYPE_CHECKING Imports

Use `TYPE_CHECKING` to avoid circular imports in protocol files:

```python
from typing import TYPE_CHECKING, Protocol, runtime_checkable

if TYPE_CHECKING:
    from main.domain.business.invoice.analysis.entities import InvoiceAnalysisStore

@runtime_checkable
class IInvoiceRepository(Protocol):
    def save_metadata(self, invoice: InvoiceLike, store: "InvoiceAnalysisStore") -> None:
        ...
```

### 5.3 Port with Default Implementation

Domain MAY provide a simple default implementation alongside the port:

```python
class IProviderStatisticsService(Protocol):
    """Port for provider performance statistics."""

    def get_most_successful_provider(
        self, identifiers: list[str], exclude_providers: list[str] = []
    ) -> str | None:
        ...


class SimpleProviderStatisticsService:
    """Simple implementation with configurable provider priority."""

    DEFAULT_ORDER = ["textract", "analytics_ocr", "chatgpt"]

    def __init__(self, default_provider: str = "textract", order: list[str] | None = None):
        self._default = default_provider
        self._order = order or self.DEFAULT_ORDER

    def get_most_successful_provider(
        self, identifiers: list[str], exclude_providers: list[str] = []
    ) -> str | None:
        for provider in self._order:
            if provider not in exclude_providers:
                return provider
        return None
```

**When to provide default implementations:**
* Simple logic that doesn't require infrastructure
* Configurable behavior (injected at composition time)
* Testing utilities

---

## 6. Exceptions

Domain exceptions MUST:

* Inherit from a domain-specific base error
* Use clear semantic names (e.g., `InvoiceNotFoundError`)
* Represent rule violations, not infrastructure failures
* Remain free of HTTP or transport concerns

---

## 7. Enums and Domain Types

### 7.1 String Enums for Serialization

Use `(str, Enum)` pattern for enums that need JSON serialization:

```python
class RunStatus(str, Enum):
    """Status of an analysis run."""
    COMPLETED = "completed"
    ACCEPTED = "accepted"
    REJECTED = "rejected"
    ERROR_REPORTED = "error_reported"
    FAILED = "failed"
```

**Benefits:**
* JSON serializable without custom encoder
* Works naturally with Pydantic models
* String comparison works: `status == "completed"`

### 7.2 Domain DTOs

The domain MAY contain simple DTOs for cross-layer data transfer when:

* Data is shared between domain and application/infrastructure
* DTO represents a domain concept (not application-specific)
* DTO is immutable and has no behavior beyond formatting

```python
@dataclass(frozen=True)
class ExtractionRunsInfo:
    """Information about OCR extraction runs (shared across layers)."""
    run_count: int
    providers_used: list[str]

    def format_summary(self) -> str:
        """Format as human-readable summary."""
        return f"{self.run_count} extraction run(s)"
```

---

## 8. Module Structure

Minimal required structure:

```
domain/
├── business/
│   └── {subdomain}/
│       ├── entities.py       # Entities and value objects
│       ├── services.py       # Domain services
│       ├── errors.py         # Domain exceptions
│       └── dto.py            # Domain DTOs (optional)
├── shared/
│   ├── protocols.py          # Entity-like protocols (InvoiceLike, etc.)
│   ├── ports.py              # Repository and service ports
│   └── errors.py             # Shared domain errors
└── types/                    # Enums, type aliases
```

Strict rules:

* `business/{subdomain}/` may import from `shared/` and `types/`
* `shared/protocols.py` defines contracts for entity-like objects
* `shared/ports.py` defines repository and service interfaces
* `types/` contains only enums and type definitions (no behavior)

---

## 9. Naming Conventions

| Concept        | Example                                               |
| -------------- | ----------------------------------------------------- |
| Entity         | `InvoiceEntity`, `InvoiceAnalysisRun`                 |
| Value Object   | `Money`, `DateRange`, `MatchDetails`                  |
| Domain Service | `InvoiceComparisonService`                            |
| Port           | `InvoiceRepositoryPort`, `ProviderStatisticsPort`     |
| Aggregate      | `InvoiceAggregate`, `RecipeAggregate`                 |
| Exception      | `InvoiceCannotDeleteError`, `InvalidInvoiceDataError` |

---

## 10. Prohibited Patterns

These patterns are strictly forbidden:

#### ❌ Domain depends on Django models

#### ❌ Domain imports application-layer DTOs

#### ❌ Domain contains use cases

#### ❌ Domain calls ORM methods

#### ❌ Entities directly mutate nested items (use `model_copy(update={})`)

#### ❌ Business logic inside Django models

#### ❌ Wrapping Django models with minimal "services" instead of extracting logic

#### ❌ "Helper" modules without clear invariants

**Note:** Domain DTOs (§7.2) are allowed when they represent domain concepts shared across layers.

---

## 11. Cross-References

Complementary documents:

* `domain-patterns.md` — examples & patterns
* `domain-migration-guide.md` — refactoring legacy models
* `application-layer-standard.md` — rules for use cases

---

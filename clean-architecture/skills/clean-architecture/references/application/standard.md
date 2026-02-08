# 📄 **Document 1: Application Layer Standard**

**Filename:** `application-layer-standard.md`
**Role:** *Normative specification. All rules MUST be followed unless explicitly exempted.*

---

# Application Layer Standard

**Version:** 1.1
**Status:** Binding Specification
**Last Updated:** 2026-01-09

## 1. Purpose

The application layer coordinates business operations. It is responsible for:

* orchestrating domain services
* loading and saving domain entities via ports
* mapping domain exceptions to application exceptions
* returning DTOs to the presentation layer

The application layer MUST remain isolated from HTTP, infrastructure, ORMs, frameworks, or any concrete technology.

---

## 2. Responsibilities

The application layer **MUST**:

* Define use cases that execute a single business operation
* Use DTOs (frozen dataclasses) for all inputs/outputs
* Coordinate domain services, repositories, and ports
* Map domain errors to application-layer errors
* Remain deterministic (all non-determinism must be injected)
* Accept dependencies via constructor (see §3 for patterns)
* Persist domain changes through ports
* Enforce business rules via domain services (not DTOs)

The application layer **MUST NOT**:

* Depend on infrastructure implementations
* Access HTTP objects or return HTTP types
* Create or modify domain entities outside domain methods
* Perform IO (network, file system, DB) except through ports
* Return domain entities from use cases
* Contain business logic inside DTOs, mappers, or ports

---

## 3. Use Case Contract

A valid use case MUST satisfy one of the following patterns:

### 3.1 Pattern A: Traditional Constructor (Recommended for complex dependencies)

```python
class MyUseCase:
    def __init__(self, *, dependency_a: PortA, dependency_b: DomainService):
         self._dependency_a = dependency_a
         self._dependency_b = dependency_b

    def execute(self, request: MyRequestDTO) -> MyResultDTO:
         ...
```

### 3.2 Pattern B: Dataclass Constructor (Recommended for simple use cases)

```python
@dataclass
class MyUseCase:
    dependency_a: PortA
    dependency_b: DomainService

    def execute(self, request: MyRequestDTO) -> MyResultDTO:
         ...
```

**Benefits of dataclass pattern:**
* Less boilerplate (no manual `__init__` assignment)
* Automatic `__repr__` for debugging
* Works well with DI containers that support field injection

**Note:** When using dataclass pattern, dependencies are positional by default.
For keyword-only enforcement, use `kw_only=True`:

```python
@dataclass(kw_only=True)
class MyUseCase:
    dependency_a: PortA
```

### 3.3 Required Properties

Every use case MUST:

1. Accept dependencies through constructor (keyword-only preferred, but dataclass fields allowed).
2. Use exactly one execution method: `execute()`.
3. Accept exactly one Request DTO and return exactly one Result DTO.
4. Handle domain exceptions and raise application exceptions.
5. NEVER return domain entities.
6. NEVER instantiate infrastructure classes.

### 3.4 Determinism

A use case MUST be deterministic given the same inputs and dependencies.
Any non-deterministic values (timestamps, UUIDs, randomness) MUST come from injected services.

---

## 4. DTO Specification

### 4.1 Default DTO Rule

All DTOs MUST be defined as frozen dataclasses:

```python
@dataclass(frozen=True)
class MyRequestDTO:
    ...
```

### 4.2 Allowed Types

DTO fields MUST use:

* primitives
* strings
* decimals
* nested DTOs
* lists/sets/dicts of the above

DTOs MUST NOT contain:

* domain entities
* infrastructure objects
* ORM models

### 4.3 Mutability Exception

A module MAY define a mutable DTO **only when**:

* the underlying data structure is dynamic and unpredictable (e.g., OCR line items)
* the exception is explicitly documented in the class docstring

### 4.4 Serialization Helpers

Result DTOs MAY include serialization helper methods for presentation layer convenience:

```python
@dataclass(frozen=True)
class GetOrdersResult:
    orders: list[OrderDTO]

    def to_payload(self) -> dict[str, Any]:
        """Convert to JSON-friendly format for API responses."""
        return {"orders": [asdict(order) for order in self.orders]}
```

**Rules for serialization helpers:**

* MUST be pure functions (no side effects)
* MUST NOT import presentation layer code
* SHOULD use standard library (`asdict`, `json`)
* MAY include format-specific methods (`to_csv()`, `to_xml()`) when needed

---

## 5. Error Handling

### 5.1 Application Exceptions

Application exceptions MUST:

* Be defined in `exceptions.py`
* Contain `code` field (snake_case string or enum)
* Be raised for all domain rule violations, not allowed to leak domain errors
* Use `__post_init__()` to properly initialize base `Exception` class

### 5.2 Error Code Patterns

**Pattern A: String codes (simple cases)**

```python
@dataclass(frozen=True)
class InvoiceAppError(Exception):
    code: str
    message: str | None = None

    def __post_init__(self) -> None:
        super().__init__(self.message or self.code)
```

**Pattern B: Enum codes (recommended for type safety)**

```python
class FeatureFlagErrorCode(str, Enum):
    """Error codes for feature flag operations."""
    INVALID_FLAG = "invalid_feature_flag"
    NOT_FOUND = "flag_not_found"

@dataclass(frozen=True)
class FeatureFlagError(Exception):
    code: FeatureFlagErrorCode
    message: str

    def __post_init__(self) -> None:
        super().__init__(self.message)

    def __str__(self) -> str:
        return f"{self.code.value}: {self.message}"
```

**Benefits of enum codes:**
* Type-safe error codes with IDE autocomplete
* Prevents typos in error code strings
* Easier to document and discover all possible errors
* Can be used for error code registries

### 5.3 Success/Failure Strategy

* **Raise an application exception** when the caller cannot continue.
* **Return a success/failure DTO** when the failure is part of normal flow.

Example of failure DTO:

```python
@dataclass(frozen=True)
class UploadResult:
    success: bool
    error_code: str | None = None
    error_message: str | None = None
```

---

## 6. Ports

### 6.1 Definition

Ports MUST be declared as `Protocol` interfaces in `ports.py`.
Ports MUST define the contract for infrastructure classes.

### 6.2 Rules

Ports MUST:

* Describe behavior, not implementation
* Use domain entities for repositories
* Use DTOs for non-repository ports
* Document expected exceptions

Ports MUST NOT:

* Contain business logic
* Import infrastructure implementations

### 6.3 Runtime Checkable Protocols

Use `@runtime_checkable` when the port may need `isinstance()` checks:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class InvoiceRepository(Protocol):
    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        ...
```

**When to use `@runtime_checkable`:**
* DI containers that validate implementations at registration
* Factory functions that need to verify port compliance
* Testing utilities that check mock implementations

**Note:** Runtime checking only validates method names exist, not signatures.

### 6.4 CQRS Port Separation (Optional)

For complex domains, separate Command and Query ports:

```python
@runtime_checkable
class InvoiceCommandRepository(Protocol):
    """Write operations for invoices."""
    def save(self, invoice: InvoiceLike) -> None: ...
    def delete(self, invoice_id: int) -> None: ...

@runtime_checkable
class InvoiceQueryRepository(Protocol):
    """Read operations for invoices."""
    def get_by_id(self, invoice_id: int) -> InvoiceLike: ...
    def list_by_restaurant(self, restaurant_id: int) -> list[InvoiceLike]: ...
```

**Benefits:**
* Clear separation of read vs write concerns
* Easier to optimize (read replicas, caching)
* Use cases declare minimal required interface

### 6.5 Two-Layer Port Architecture

Ports exist at two levels:

1. **Domain Ports** (`domain/shared/ports.py`): Core entity operations
2. **Application Ports** (`application/{module}/ports.py`): Use-case-specific refinements

```
Domain Layer:
  IInvoiceRepository  # General invoice operations

Application Layer:
  InvoiceQueryRepository   # Refined for query use cases
  InvoiceCommandRepository # Refined for command use cases
```

Application ports MAY:
* Extend domain ports with additional methods
* Specialize for specific use case needs
* Use application-layer DTOs in signatures

### 6.6 TYPE_CHECKING Imports

Use `TYPE_CHECKING` to avoid circular imports in port definitions:

```python
from typing import TYPE_CHECKING, Protocol

if TYPE_CHECKING:
    from main.application.invoice.dto import InvoiceDTO

class InvoicePort(Protocol):
    def get_summary(self, id: int) -> "InvoiceDTO":
        ...
```

**Rules:**
* Import DTOs and other application types under `TYPE_CHECKING`
* Use string annotations for forward references
* Keep runtime imports minimal in port files

---

## 7. Module Structure

Every application module MUST use this structure:

```
application/{module_name}/
├── __init__.py     # Public API (export use cases, DTOs)
├── dto.py          # All request/result/data DTOs
├── ports.py        # Ports (or documentation of shared ports)
├── exceptions.py   # Application exceptions
└── usecases/
      ├── __init__.py
      └── feature.py
```

Optional files (used only when needed):

* `validation.py` – standalone validation functions (see §7.1)
* `context.py` – shared loading/validation helpers
* `mappers.py` – complex mappings
* `services/` – application service facades

Prohibited:

* `policies/` (policy wrappers are domain logic or use case logic)
* `helpers/` (vague naming; prefer explicit names)

### 7.1 Validation Module

Standalone validation functions provide reusable input validation:

```python
# validation.py
def validate_feature_flag(flag: str) -> None:
    """Validate that flag is a known FeatureType.

    Raises:
        InvalidFeatureFlagError: If flag is not valid
    """
    valid_flags = {f.value for f in FeatureType}
    if flag not in valid_flags:
        raise InvalidFeatureFlagError(
            code=ErrorCode.INVALID_FLAG,
            message=f"Invalid flag: {flag}. Valid: {sorted(valid_flags)}",
        )
```

**Validation function rules:**

* MUST raise application exceptions (not return bool)
* MUST be pure functions (no side effects)
* SHOULD validate a single concern per function
* MAY be called from multiple use cases

---

## 8. Naming Rules

Use the following naming patterns:

* `{Verb}{Noun}` – CreateInvoice
* `{Verb}{Noun}{Context}` – RetryInvoiceAnalysis
* `Get{Plural}` – GetPendingOrders
* `Apply{Noun}` – ApplyInvoiceDecision
* `Auto{Verb}` – AutoAcceptAnalysis

---

## 9. Application Services (Optional Pattern)

An application service is a **facade** that groups related use cases and queries for convenience.

### 9.1 When to Use

Application services MAY be used when:

* Multiple use cases share common setup or context loading
* External callers need a simplified interface to multiple operations
* Query and command operations are naturally grouped by domain concept
* The presentation layer needs a single entry point for a feature area

### 9.2 Rules

Application services MUST:

* Accept all dependencies via keyword-only constructor arguments
* Delegate command operations to use cases
* Return DTOs (never domain entities)
* Use ports/protocols only (no infrastructure imports)
* Remain stateless (no instance state beyond injected dependencies)

Application services MAY:

* Perform simple queries directly (if not complex enough for a use case)
* Combine multiple use case calls in a single method
* Provide convenience methods for common operation sequences

Application services MUST NOT:

* Contain business logic (delegate to domain services or use cases)
* Perform infrastructure operations directly (use ports)
* Replace use cases (they are a convenience layer, not a replacement)
* Manage transactions (delegate to use cases or infrastructure)

### 9.3 Example

```python
class InvoiceManagementService:
    """Facade for invoice-related operations."""

    def __init__(
        self,
        *,
        create_invoice: CreateInvoiceUseCase,
        delete_invoice: DeleteInvoiceUseCase,
        invoice_repo: IInvoiceRepository,
    ):
        self._create = create_invoice
        self._delete = delete_invoice
        self._repo = invoice_repo

    # Command - delegate to use case
    def create(self, request: CreateInvoiceRequest) -> CreateInvoiceResult:
        """Create a new invoice."""
        return self._create.execute(request)

    # Command - delegate to use case
    def delete(self, invoice_id: int) -> DeleteInvoiceResult:
        """Delete an invoice."""
        request = DeleteInvoiceRequest(invoice_id=invoice_id)
        return self._delete.execute(request)

    # Simple query - direct implementation OK
    def get_summary(self, invoice_id: int) -> InvoiceSummaryDTO:
        """Get invoice summary (simple query without complex logic)."""
        invoice = self._repo.get_by_id(invoice_id)
        return InvoiceSummaryDTO(
            id=invoice.pk,
            total=invoice.total,
            date=invoice.date,
        )
```

### 9.4 Location

Application services SHOULD be located in:

```
application/{module_name}/services/
├── __init__.py
└── {domain}_service.py
```

---

## 10. Cross-References

This Standard is complemented by:

* **Patterns & Examples Guide** (`application-patterns.md`)
* **Migration & Anti-Pattern Guide** (`application-migration.md`)
* **Domain Layer Standards** (for domain service guidelines)

---

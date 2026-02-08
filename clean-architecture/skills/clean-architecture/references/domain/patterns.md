# 📄 **Document 2: Domain Layer Patterns & Examples Guide**

**Filename:** `domain-patterns.md`
**Role:** Examples, templates, design patterns. Not normative.

---

# Domain Patterns & Examples Guide

**Version:** 1.1
**Status:** Informational
**Last Updated:** 2026-01-09

This guide elaborates on patterns that comply with the **Domain Layer Standard**.
It shows how to model entities, value objects, aggregates, services, and ports.

---

## 1. Entities

### 1.1 Dataclass Entity

```python
@dataclass
class InvoiceEntity:
    id: int
    line_items: list[LineItem]
    status: InvoiceStatus
    is_credit_note: bool

    def add_line_item(self, item: LineItem) -> None:
        if self.status.is_final():
            raise InvoiceCannotModifyError()

        self.line_items.append(item)
        self._validate_totals()

    def calculate_total(self) -> Money:
        return sum((item.total for item in self.line_items), Money.zero())

    def approve(self) -> None:
        if not self.line_items:
            raise InvoiceValidationError("Invoice must have at least one item.")
        self.status = InvoiceStatus.APPROVED
```

### 1.2 Pydantic Entity (Immutable)

For entities that need serialization and validation:

```python
class InvoiceAnalysisRun(BaseModel):
    """Immutable snapshot of a single provider analysis run."""
    model_config = ConfigDict(extra="forbid", frozen=True)

    run_id: UUID = Field(default_factory=uuid4)
    provider: str
    payload: dict[str, Any]
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    created_by: Optional[int] = None
    status: RunStatus = RunStatus.COMPLETED
    notes: Optional[str] = None

    def json_key(self) -> str:
        """Return string representation for use as JSON/dict key."""
        return str(self.run_id)
```

**When to use Pydantic:**
* Need `model_dump()` for JSON serialization
* Need `Field()` for validation and defaults
* Working with external data (APIs, JSON storage)

---

## 2. Value Objects

### 2.1 Simple Dataclass Value Object

```python
@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str = "AUD"

    @classmethod
    def zero(cls, currency="AUD") -> "Money":
        return cls(Decimal("0"), currency)

    def __add__(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise CurrencyMismatchError()
        return Money(self.amount + other.amount, self.currency)
```

### 2.2 Result Value Object with Diagnostic Info

For operations that need to explain their decisions:

```python
@dataclass
class ProviderSelectionResult:
    """Result of provider selection with diagnostic information."""

    provider: str
    """Selected provider name."""

    reason: str
    """Human-readable explanation of why this provider was selected."""

    identifiers_checked: list[str] = field(default_factory=list)
    """All supplier identifiers that were checked during selection."""

    preference_found: str | None = None
    """Identifier for which a preference was found, if any."""
```

**Use case:** Diagnostic commands, audit trails, debugging.

---

## 3. Aggregates

### 3.1 Simple Aggregate

```
InvoiceAggregate
└── InvoiceEntity (root)
    ├── LineItem (value objects)
    └── PriceAdjustment (value objects)
```

All modifications to line items MUST go through the entity.

### 3.2 Mutable Root / Immutable Children Pattern

For complex aggregates managing multiple immutable children:

```python
class InvoiceAnalysisStore(BaseModel):
    """Mutable aggregate root managing immutable analysis runs."""
    model_config = ConfigDict(extra="allow", frozen=False)

    metadata_version: int = 1
    revision: int = 0  # Monotonic counter for change tracking
    analysis_runs: Dict[str, InvoiceAnalysisRun] = Field(default_factory=dict)
    active_run_id: Optional[str] = None
    accepted_run_id: Optional[str] = None
    legacy_view: dict[str, Any] = Field(default_factory=dict)

    def record_run(self, **kwargs) -> InvoiceAnalysisRun:
        """Create and store a new immutable run."""
        run = InvoiceAnalysisRun(**kwargs)
        self.analysis_runs[run.json_key()] = run
        self.active_run_id = run.json_key()
        self.revision += 1
        return run

    def accept(self, run_id: str) -> None:
        """Accept a run and reject all others."""
        self._require_run(run_id)
        self.accepted_run_id = run_id

        for other_id in self.analysis_runs:
            new_status = RunStatus.ACCEPTED if other_id == run_id else RunStatus.REJECTED
            self._set_status(other_id, new_status)
        self.revision += 1

    def _set_status(self, run_id: str, status: RunStatus) -> None:
        """Update status of an immutable run by creating a new copy."""
        run = self.analysis_runs[run_id]
        if run.status != status:
            updated_run = run.model_copy(update={"status": status})
            self.analysis_runs[run_id] = updated_run

    def _require_run(self, run_id: str) -> InvoiceAnalysisRun:
        """Get run or raise KeyError."""
        if run_id not in self.analysis_runs:
            raise KeyError(f"Unknown analysis run '{run_id}'")
        return self.analysis_runs[run_id]
```

**Key patterns:**
* Root is mutable (`frozen=False`)
* Children are immutable (`frozen=True`)
* Use `model_copy(update={})` to update immutable children
* `revision` counter for change tracking / UI polling

### 3.3 Legacy Data Migration Factory

For aggregates that must handle legacy data formats:

```python
class InvoiceAnalysisStore(BaseModel):
    # ... fields ...

    @classmethod
    def from_metadata(cls, data: Any) -> "InvoiceAnalysisStore":
        """Construct from raw metadata, handling legacy formats.

        This method handles:
        1. None/empty data → empty store
        2. Legacy flat payloads → move to legacy_view
        3. Structured data → normal Pydantic validation
        """
        if data is None:
            return cls()

        if not isinstance(data, dict):
            raise TypeError(f"metadata must be dict or None, got {type(data).__name__}")

        # Check if this is legacy data (no structured fields)
        if not any(k in data for k in ["metadata_version", "analysis_runs"]):
            return cls(legacy_view=deepcopy(data))

        # Handle structured data...
        return cls(**data)

    @classmethod
    def model_validate(cls, obj: Any, **kwargs) -> "InvoiceAnalysisStore":
        """Override to use from_metadata for legacy handling."""
        if isinstance(obj, dict) and cls._looks_like_structured(obj):
            return super().model_validate(obj, **kwargs)
        return cls.from_metadata(obj)
```

---

## 4. Domain Services

### 4.1 Service with Injected Dependencies

```python
class InvoiceComparisonService:
    def __init__(
        self,
        numeric_matcher: NumericMatcherPort,
        description_matcher: DescriptionMatcherPort,
        scorer: LineItemMatchScorer,
    ):
        self._numeric = numeric_matcher
        self._text = description_matcher
        self._scorer = scorer

    def compare(self, items1, items2) -> ComparisonResult:
        ...
```

### 4.2 Service with Configurable Business Rules

```python
class RetryEvaluator:
    """Evaluates whether an invoice analysis can be retried.

    Business Rules:
    1. If any run has been accepted by the user, no more retries
    2. Maximum number of completed/rejected runs enforced
    3. In-progress and error runs don't count toward limit
    """

    def __init__(self, max_automated_runs: int = 2):
        self.max_automated_runs = max_automated_runs

    def is_retry_allowed(self, store: InvoiceAnalysisStore) -> bool:
        """Check if another automated retry is allowed."""
        # Rule 1: If user has accepted a run, lock it in
        if store.accepted_run_id:
            return False

        # Rule 2: Count completed and rejected runs
        completed_or_rejected = sum(
            1 for run in store.iter_runs()
            if run.status in {RunStatus.COMPLETED, RunStatus.REJECTED}
        )

        return completed_or_rejected < self.max_automated_runs
```

### 4.3 Strategy-Based Service (Provider Selection)

Complex decision logic with diagnostic output:

```python
class SupplierProviderResolver:
    """Intelligent provider selection based on preferences and statistics.

    Strategy priority:
    1. Check restaurant preferences for supplier identifiers
    2. Query performance statistics
    3. Fall back to global popular provider
    """

    def __init__(
        self,
        preference_repository: Any,  # ISupplierPreferenceRepository
        statistics_service: IProviderStatisticsService,
    ):
        self._preferences = preference_repository
        self._statistics = statistics_service

    def resolve(
        self,
        restaurant: RestaurantLike,
        supplier: Any,
        invoice: InvoiceLike,
        previous_runs: list[InvoiceAnalysisRun],
        exclude_providers: list[str] = [],
    ) -> ProviderSelectionResult:
        """Select best provider with full reasoning for diagnostics."""
        identifiers = self._extract_identifiers(invoice, previous_runs)

        # Strategy 1: Supplier preference
        if supplier:
            pref = self._preferences.get_supplier_preference(restaurant, supplier)
            if pref and pref.preferred_provider not in exclude_providers:
                return ProviderSelectionResult(
                    provider=pref.preferred_provider,
                    reason=f"Saved preference for supplier '{supplier.name}'",
                    identifiers_checked=identifiers,
                )

        # Strategy 2: Statistics-based
        popular = self._statistics.get_most_successful_provider(
            identifiers, exclude_providers=exclude_providers
        )
        if popular:
            return ProviderSelectionResult(
                provider=popular,
                reason="Most successful provider for this supplier",
                identifiers_checked=identifiers,
            )

        # Strategy 3: Global default
        default = self._statistics.get_global_popular_provider(exclude_providers)
        return ProviderSelectionResult(
            provider=default,
            reason="Global default provider",
            identifiers_checked=identifiers,
        )
```

---

## 5. Pure Functions (when appropriate)

Use pure functions for stateless logic used by ETL and webapp.

```python
def contains_mixed_signs(line_items: list[dict]) -> bool:
    has_pos = any(item["total"] > 0 for item in line_items)
    has_neg = any(item["total"] < 0 for item in line_items)
    return has_pos and has_neg
```

---

## 6. Ports (Outbound Interfaces)

### 6.1 Repository Port

```python
@runtime_checkable
class IInvoiceRepository(Protocol):
    """Repository interface for invoice operations."""

    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        ...

    def save_metadata(self, invoice: InvoiceLike, store: InvoiceAnalysisStore) -> None:
        ...
```

Infrastructure implements this; domain never imports infrastructure.

### 6.2 Port with Default Implementation

When simple logic doesn't require infrastructure:

```python
class IProviderStatisticsService(Protocol):
    """Port for provider performance statistics."""

    def get_most_successful_provider(
        self, identifiers: list[str], exclude_providers: list[str] = []
    ) -> str | None:
        ...

    def get_global_popular_provider(self, exclude_providers: list[str] = []) -> str:
        ...


class SimpleProviderStatisticsService:
    """Simple implementation with configurable provider priority.

    Composition layer injects configuration from settings.
    """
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

    def get_global_popular_provider(self, exclude_providers: list[str] = []) -> str:
        if self._default not in exclude_providers:
            return self._default
        for provider in self._order:
            if provider not in exclude_providers:
                return provider
        return "textract"  # Absolute fallback
```

### 6.3 Entity-Like Protocols

For protocols that describe ORM model interfaces:

```python
@runtime_checkable
class InvoiceLike(Protocol):
    """Minimal contract for invoice entities across the domain."""

    pk: int
    id: int
    invoiceNumber: str | None
    total: Any  # Decimal
    supplier: Any | None
    restaurant: RestaurantLike
    metadata: Any  # JSONField | dict

    def save(self, update_fields: list[str] | None = None) -> None:
        ...

    def get_attachments(self) -> list[Any]:
        ...

    def is_processing(self) -> bool:
        ...
```

**Purpose:** Allow domain to work with ORM models without importing them.

---

## 7. Domain Events

```python
@dataclass(frozen=True)
class InvoiceApprovedEvent:
    at: datetime
    invoice_id: int
    total: Money
```

Application layer collects and dispatches events.

---

## 8. Enums

### 8.1 String Enum for JSON Serialization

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
* Works with Pydantic models
* String comparison: `status == "completed"`

---

## 9. Domain DTOs

Domain MAY contain DTOs when they represent domain concepts shared across layers:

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

**Rules for domain DTOs:**
* Immutable (frozen dataclass or Pydantic with `frozen=True`)
* No behavior beyond formatting helpers
* Represents a domain concept, not application-specific data

---

## 10. Anti-Patterns (Illustrated)

### ❌ Domain entity calling Django:

```python
def approve(self):
    from django.db import transaction  # Forbidden
```

### ❌ Repository returning Django model:

```python
def get_by_id(self, id) -> Invoice:   # Wrong - should return InvoiceLike or domain entity
```

### ❌ Directly mutating immutable children:

```python
# Wrong - InvoiceAnalysisRun is frozen
run.status = RunStatus.ACCEPTED

# Correct - create new instance
updated_run = run.model_copy(update={"status": RunStatus.ACCEPTED})
```

### ❌ Domain service doing I/O:

```python
class ProviderService:
    def get_best_provider(self):
        # Wrong - domain shouldn't make HTTP calls
        response = requests.get("https://api.example.com/stats")
```

### ❌ Business logic in data carriers:

```python
@dataclass
class InvoiceDTO:
    total: Decimal

    def apply_discount(self, pct):  # Wrong - DTOs shouldn't have business logic
        self.total *= (1 - pct)
```

---

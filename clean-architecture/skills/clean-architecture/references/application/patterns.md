# 📄 **Document 2: Patterns & Examples Guide**

**Filename:** `application-patterns.md`
**Role:** Non-normative examples and patterns. Explains how to apply the Standard in real code.

---

# Patterns & Examples Guide

**Version:** 1.1
**Status:** Informational
**Last Updated:** 2026-01-09

This document supplements the **Application Layer Standard** with examples, templates, and module patterns.
It is not normative; when rules and examples conflict, the Standard governs.

---

## 1. Common Use Case Templates

### 1.1 Traditional Constructor Pattern

Best for use cases with many dependencies or complex initialization:

```python
class GetInvoice:
    def __init__(self, *, repo: IInvoiceRepository):
        self._repo = repo

    def execute(self, request: GetInvoiceRequest) -> GetInvoiceResult:
        try:
            invoice = self._repo.get(request.invoice_id)
        except InvoiceNotFoundError as e:
            raise InvoiceAppError("invoice_not_found") from e

        return GetInvoiceResult(id=invoice.pk, number=invoice.number)
```

---

### 1.2 Dataclass Constructor Pattern

Best for simple use cases with few dependencies. Less boilerplate:

```python
@dataclass
class EnableFeatureFlag:
    repository: IFeatureFlagRepository

    def execute(self, request: EnableFeatureFlagRequest) -> EnableFeatureFlagResult:
        validate_feature_flag(request.flag)

        restaurant = self.repository.get_restaurant(request.restaurant_id)
        if restaurant is None:
            raise RestaurantNotFoundError(request.restaurant_id)

        previous = self.repository.has_flag(request.restaurant_id, request.flag)
        self.repository.set_flag(request.restaurant_id, request.flag, request.enable)

        return EnableFeatureFlagResult(
            restaurant_id=restaurant.id,
            restaurant_name=restaurant.name,
            flag=request.flag,
            previous_state=previous,
            new_state=request.enable,
        )
```

**Benefits:**
* Automatic `__repr__` for debugging
* Less boilerplate than manual `__init__`
* Works well with DI containers

---

### 1.3 Multi-Service Orchestration

```python
class ProcessInvoice:
    def __init__(
        self,
        *,
        repo: IInvoiceRepository,
        validator: IValidationService,
        notifier: INotificationService,
    ):
        self._repo = repo
        self._validator = validator
        self._notifier = notifier

    def execute(self, request: ProcessInvoiceRequest) -> ProcessInvoiceResult:
        invoice = self._repo.get(request.invoice_id)

        if not self._validator.is_valid(invoice):
            raise InvoiceAppError("validation_failed")

        invoice.mark_processed()
        self._repo.save(invoice)
        self._notifier.send(invoice)

        return ProcessInvoiceResult(success=True)
```

---

## 2. DTO Patterns

### 2.1 Nested Results

```python
@dataclass(frozen=True)
class LineItemDTO:
    sku: str
    amount: Decimal

@dataclass(frozen=True)
class InvoiceDetailResult:
    id: int
    number: str
    items: list[LineItemDTO]
```

---

### 2.2 Mutable DTO Exception Pattern

(Example from invoice_analysis)

```python
@dataclass
class InvoiceLineItem:
    """
    EXCEPTION: MUTABLE DTO.
    OCR may produce unpredictable fields stored in `extra`.
    This DTO is mutable by design.
    """
    description: str | None = None
    extra: dict[str, Any] = field(default_factory=dict)
```

---

### 2.3 Result DTOs with Serialization Helpers

Add helper methods for presentation layer convenience:

```python
from dataclasses import asdict

@dataclass(frozen=True)
class OrderDTO:
    id: int
    supplier_name: str
    total: Decimal

@dataclass(frozen=True)
class GetOrdersResult:
    orders: list[OrderDTO]

    def to_payload(self) -> dict[str, Any]:
        """Convert to JSON-friendly format for API responses."""
        return {"orders": [asdict(order) for order in self.orders]}

    def to_csv_rows(self) -> list[list[str]]:
        """Convert to CSV row format for exports."""
        return [
            [str(o.id), o.supplier_name, str(o.total)]
            for o in self.orders
        ]
```

**When to use:**
* API responses requiring specific JSON structure
* Export functionality (CSV, Excel)
* Complex nested structures

**Rules:**
* Keep helpers pure (no side effects)
* Don't import presentation layer code

---

### 2.4 Dynamic Field DTOs

For data with unknown fields (e.g., OCR results, external APIs):

```python
@dataclass
class InvoiceLineItem:
    """Line item with known and dynamic extra fields."""
    # Known fields
    description: str | None = None
    quantity: Decimal | None = None
    unit_price: Decimal | None = None
    total: Decimal | None = None

    # Catch-all for unknown fields
    extra: dict[str, Any] = field(default_factory=dict)

    def __init__(self, **kwargs: Any) -> None:
        """Initialize with known and extra fields separated."""
        known_fields = {f.name for f in fields(self) if f.name != "extra"}

        for field_name in known_fields:
            object.__setattr__(self, field_name, kwargs.pop(field_name, None))

        object.__setattr__(self, "extra", kwargs)  # Remaining fields
```

---

## 3. Context Helpers

Use when multiple use cases require shared setup.

```python
class InvoiceAnalysisContext:
    def __init__(self, *, invoice_id: int, repo: IInvoiceRepository):
        try:
            self.invoice = repo.get(invoice_id)
        except NotFoundError as e:
            raise InvoiceAppError("invoice_not_found") from e

        self.store = AnalysisStore.from_metadata(self.invoice.analysis)
```

---

## 4. Module Patterns

### 4.1 Minimal Module (`invoice_review`)

Best for CRUD-style flows using shared ports.

### 4.2 Complex Module (`invoice_analysis`)

Use when you need:

* multiple coordinated use cases
* context aggregators
* module-specific ports
* shared DTO definitions

---

## 5. Ports Patterns

### 5.1 Shared Ports

Use shared ports for core entities like Invoice, User, Order.

### 5.2 Module-Specific Ports

Define only when necessary:

```python
class IInvoiceAnalysisDispatcher(Protocol):
    def dispatch(self, invoice_id: int, provider: str) -> str:
        ...
```

### 5.3 CQRS Port Separation

Separate read and write operations for complex domains:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class InvoiceCommandRepository(Protocol):
    """Write operations for invoices."""

    def save(self, invoice: InvoiceLike) -> None:
        """Persist invoice changes."""
        ...

    def delete(self, invoice_id: int) -> None:
        """Delete an invoice."""
        ...

    def update_status(self, invoice_id: int, status: str) -> None:
        """Update invoice processing status."""
        ...


@runtime_checkable
class InvoiceQueryRepository(Protocol):
    """Read operations for invoices."""

    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        """Retrieve single invoice by ID."""
        ...

    def list_by_restaurant(
        self, restaurant_id: int, unapproved_only: bool = False
    ) -> list[InvoiceLike]:
        """List invoices for a restaurant."""
        ...

    def get_statistics(self, supplier_id: int) -> dict[str, int]:
        """Get aggregate statistics."""
        ...
```

**Benefits:**
* Clear intent (reading vs writing)
* Easier optimization (read replicas, caching)
* Use cases declare minimal interface needed

### 5.4 TYPE_CHECKING Import Pattern

Avoid circular imports in port definitions:

```python
from typing import TYPE_CHECKING, Protocol, runtime_checkable

if TYPE_CHECKING:
    from main.application.invoice.dto import InvoiceDTO, InvoiceSummaryDTO
    from main.domain.shared.protocols import InvoiceLike

@runtime_checkable
class InvoiceSummaryPort(Protocol):
    """Port for invoice summary operations."""

    def get_summary(self, invoice_id: int) -> "InvoiceSummaryDTO":
        """Get invoice summary DTO."""
        ...

    def list_summaries(self, restaurant_id: int) -> list["InvoiceDTO"]:
        """List invoice DTOs for restaurant."""
        ...
```

**Rules:**
* Import DTOs and protocols under `TYPE_CHECKING`
* Use string annotations (`"InvoiceDTO"`) for forward references
* Keep runtime imports minimal

### 5.5 Two-Layer Port Architecture

Domain ports define core operations; application ports specialize:

```python
# domain/shared/ports.py - Core operations
class IInvoiceRepository(Protocol):
    def get_by_id(self, id: int) -> InvoiceLike: ...
    def save(self, invoice: InvoiceLike) -> None: ...

# application/invoice_analysis/ports.py - Specialized
class InvoiceAnalysisQueryRepository(Protocol):
    """Specialized for analysis use cases."""

    def get_by_id(self, id: int) -> InvoiceLike: ...

    # Analysis-specific methods
    def get_with_metadata(self, id: int) -> tuple[InvoiceLike, dict]: ...
    def list_pending_analysis(self, restaurant_id: int) -> list[InvoiceLike]: ...
```

---

## 6. Error Pattern Examples

### 6.1 Simple Mapping

```python
try:
    invoice = self._repo.get(id)
except NotFoundError as e:
    raise InvoiceAppError("invoice_not_found") from e
```

### 6.2 Expected Failure DTO

```python
@dataclass(frozen=True)
class UploadInvoiceResult:
    success: bool
    error_code: str | None = None
    error_message: str | None = None
```

### 6.3 Error Code Enums (Recommended)

Type-safe error codes with IDE support:

```python
# exceptions.py
from enum import Enum

class FeatureFlagErrorCode(str, Enum):
    """Error codes for feature flag operations."""
    INVALID_FLAG = "invalid_feature_flag"
    NOT_FOUND = "flag_not_found"
    NO_RESTAURANTS = "no_restaurants"


@dataclass(frozen=True)
class InvalidFeatureFlagError(Exception):
    """Raised when an invalid feature flag name is provided."""
    code: FeatureFlagErrorCode
    message: str

    def __post_init__(self) -> None:
        """Initialize the base Exception class."""
        super().__init__(self.message)

    def __str__(self) -> str:
        return f"{self.code.value}: {self.message}"


@dataclass(frozen=True)
class RestaurantNotFoundError(Exception):
    """Raised when a restaurant cannot be found."""
    restaurant_id: int

    def __post_init__(self) -> None:
        super().__init__(f"Restaurant not found: {self.restaurant_id}")
```

**Benefits:**
* Type-safe with IDE autocomplete
* Prevents typos in error code strings
* Easy to document all possible errors
* Can be used to generate API error documentation

### 6.4 Comprehensive Error Handling in Use Cases

```python
def execute(self, request: ReportOCRIssueRequest) -> ReportOCRIssueResult:
    try:
        report = self.reporter.create_issue(repo=self.repo, payload=payload)
    except IssueAuthenticationError as e:
        logger.error("Authentication failed", extra={"invoice_id": request.invoice_id})
        return ReportOCRIssueResult(
            success=False,
            error_code="auth_failed",
            error_message="Unable to report issue. Please try again later.",
        )
    except IssueRateLimitError as e:
        logger.warning("Rate limit hit", extra={"retry_after": e.retry_after})
        return ReportOCRIssueResult(
            success=False,
            error_code="rate_limited",
            error_message=f"Too many requests. Try again in {e.retry_after}s.",
        )
    except Exception:
        logger.exception("Unexpected error")
        return ReportOCRIssueResult(
            success=False,
            error_code="internal_error",
            error_message="Unable to report issue. Please try again later.",
        )

    return ReportOCRIssueResult(success=True, issue_url=report.url)
```

---

## 6.5 Validation Patterns

### Standalone Validation Functions

Reusable validation called at the start of use cases:

```python
# validation.py
from main.domain.types import FeatureType
from main.application.feature_flags.exceptions import (
    InvalidFeatureFlagError,
    FeatureFlagErrorCode,
)


def validate_feature_flag(flag: str) -> None:
    """Validate that a flag name is a valid FeatureType.

    Args:
        flag: The flag name to validate

    Raises:
        InvalidFeatureFlagError: If the flag is not valid
    """
    valid_flags = {f.value for f in FeatureType}
    if flag not in valid_flags:
        raise InvalidFeatureFlagError(
            code=FeatureFlagErrorCode.INVALID_FLAG,
            message=f"Invalid flag: {flag}. Valid flags: {sorted(valid_flags)}",
        )


def validate_restaurant_ids(ids: list[int]) -> None:
    """Validate that restaurant ID list is not empty.

    Raises:
        NoRestaurantsError: If the list is empty
    """
    if not ids:
        raise NoRestaurantsError(
            code=FeatureFlagErrorCode.NO_RESTAURANTS,
            message="At least one restaurant ID is required",
        )
```

### Using Validation in Use Cases

```python
@dataclass
class EnableFeatureFlag:
    repository: IFeatureFlagRepository

    def execute(self, request: EnableFeatureFlagRequest) -> EnableFeatureFlagResult:
        # Validate early, fail fast
        validate_feature_flag(request.flag)

        # Proceed with business logic
        restaurant = self.repository.get_restaurant(request.restaurant_id)
        if restaurant is None:
            raise RestaurantNotFoundError(request.restaurant_id)

        # ... rest of implementation
```

**Rules:**
* Validate at the start of `execute()`
* Raise application exceptions (not return values)
* Keep validations pure and testable
* Reuse across multiple use cases

---

## 7. Application Service Patterns

Application services are **optional facades** that group related use cases. See Standard §9 for rules.

### 7.1 Basic Facade Pattern

```python
class InvoiceManagementService:
    """Convenience facade for invoice operations."""

    def __init__(
        self,
        *,
        create_use_case: CreateInvoice,
        update_use_case: UpdateInvoice,
        delete_use_case: DeleteInvoice,
        invoice_repo: IInvoiceRepository,
    ):
        self._create = create_use_case
        self._update = update_use_case
        self._delete = delete_use_case
        self._repo = invoice_repo

    def create(self, request: CreateInvoiceRequest) -> CreateInvoiceResult:
        """Command - delegate to use case."""
        return self._create.execute(request)

    def update(self, request: UpdateInvoiceRequest) -> UpdateInvoiceResult:
        """Command - delegate to use case."""
        return self._update.execute(request)

    def delete(self, invoice_id: int) -> DeleteInvoiceResult:
        """Command - delegate to use case."""
        request = DeleteInvoiceRequest(invoice_id=invoice_id)
        return self._delete.execute(request)

    def get_summary(self, invoice_id: int) -> InvoiceSummaryDTO:
        """Simple query - direct implementation acceptable."""
        invoice = self._repo.get_by_id(invoice_id)
        return InvoiceSummaryDTO(
            id=invoice.pk,
            total=invoice.total,
            supplier_name=invoice.supplier.name if invoice.supplier else None,
        )
```

### 7.2 Multi-Use Case Coordination

When a single operation needs to call multiple use cases:

```python
class InvoiceAnalysisService:
    def __init__(
        self,
        *,
        run_analysis: RunAnalysisUseCase,
        accept_run: AcceptRunUseCase,
        notify_completion: NotifyCompletionUseCase,
    ):
        self._run_analysis = run_analysis
        self._accept_run = accept_run
        self._notify = notify_completion

    def analyze_and_auto_accept(
        self, invoice_id: int
    ) -> AnalysisCompletionResult:
        """Coordinate multiple use cases for auto-acceptance workflow."""

        # Run analysis
        analysis_result = self._run_analysis.execute(
            RunAnalysisRequest(invoice_id=invoice_id)
        )

        # Auto-accept if confidence is high
        if analysis_result.confidence > 0.95:
            accept_result = self._accept_run.execute(
                AcceptRunRequest(
                    invoice_id=invoice_id,
                    run_id=analysis_result.run_id,
                )
            )

            # Notify stakeholders
            self._notify.execute(
                NotifyCompletionRequest(invoice_id=invoice_id)
            )

            return AnalysisCompletionResult(
                auto_accepted=True,
                run_id=analysis_result.run_id,
            )

        return AnalysisCompletionResult(auto_accepted=False)
```

### 7.3 When NOT to Use Application Services

**Don't create application services when:**

1. You only have 1-2 use cases - use them directly
2. There's no common setup or coordination logic
3. The "service" would just be a pass-through wrapper
4. You're tempted to add business logic to the service

**Example of unnecessary service:**

```python
# ❌ Bad: Just a wrapper with no value
class OrderService:
    def create_order(self, request):
        return self._create_order_use_case.execute(request)

# ✓ Good: Just use the use case directly
create_order_use_case.execute(request)
```

### 7.4 Shared Context Loading

Application services can load shared context for multiple operations:

```python
class InvoiceReviewService:
    def __init__(
        self,
        *,
        invoice_repo: IInvoiceRepository,
        supplier_repo: ISupplierRepository,
        apply_decision: ApplyDecisionUseCase,
        update_line_items: UpdateLineItemsUseCase,
    ):
        self._invoice_repo = invoice_repo
        self._supplier_repo = supplier_repo
        self._apply_decision = apply_decision
        self._update_line_items = update_line_items

    def _load_context(self, invoice_id: int) -> InvoiceReviewContext:
        """Shared context loading for all operations."""
        invoice = self._invoice_repo.get_by_id(invoice_id)
        supplier = self._supplier_repo.get_by_id(invoice.supplier_id)

        return InvoiceReviewContext(
            invoice=invoice,
            supplier=supplier,
            store=AnalysisStore.from_metadata(invoice.analysis),
        )

    def apply_decision(
        self, invoice_id: int, decision: str
    ) -> ApplyDecisionResult:
        """Apply decision with pre-loaded context."""
        context = self._load_context(invoice_id)

        request = ApplyDecisionRequest(
            invoice_id=invoice_id,
            decision=decision,
            # Context can inform request building
            active_run_id=context.store.active_run_id,
        )

        return self._apply_decision.execute(request)
```

---


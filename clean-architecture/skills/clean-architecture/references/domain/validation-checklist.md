# Domain Layer Validation Checklist for LLMs

## Purpose
This document provides a comprehensive checklist for LLMs to validate their domain layer code against Clean Architecture principles and project-specific best practices.

---

## 1. Architectural Boundaries & Dependency Rules

### ✅ Domain Layer Independence (CRITICAL)
- [ ] **NO framework imports** - No Django, Celery, or external frameworks
  - ❌ `from django.conf import settings`
  - ❌ `from django.db import models`
  - ❌ `from celery import task`
  - ✅ Pure Python only

- [ ] **NO infrastructure imports** - Domain cannot depend on infrastructure
  - ❌ `from main.providers.infrastructure import *`
  - ❌ `from analytics.infrastructure import *`
  - ✅ Use interfaces/protocols instead

- [ ] **NO view/presentation imports** - Keep presentation concerns out
  - ❌ `from main.views import *`
  - ❌ Template logic in domain code
  - ✅ Return data structures, not HTML

- [ ] **NO circular dependencies**
  - Use inline imports in models if necessary
  - Check `__init__.py` files for eager imports
  - Consider if logic belongs in a more specific location
  - ⚠️ **CRITICAL**: Eager imports in `__init__.py` create import chains to Django
    - Example: `domain/invoices/__init__.py` imports `commands` → imports `entities` → imports `business` → imports `main.models` ❌
    - Result: Cannot test domain code without Django (blocks TDD)
    - Fix: Keep `__init__.py` minimal or remove Django imports from domain entirely (see Violation 4)

### ✅ Use Case Placement (CRITICAL)
- [ ] **Use cases belong in Application Layer, NOT Domain Layer**
  - ❌ `analytics/domain/use_cases/` (violates Clean Architecture)
  - ✅ `analytics/application/use_cases/`
  - Use cases orchestrate domain AND infrastructure
  - Use cases handle transactions and workflow coordination

### ✅ Correct Import Patterns
```python
# ✅ CORRECT: Domain defines interfaces
from analytics.domain.interfaces.llm_interfaces import PromptRendererInterface

# ✅ CORRECT: Infrastructure implements domain interfaces
from analytics.infrastructure.llm.prompt_renderer import PromptRenderer

# ✅ CORRECT: Application uses both domain and infrastructure
from analytics.domain.entities.report_capsule import ReportCapsule
from analytics.infrastructure.adapters.report_capsule_adapter import ReportCapsuleAdapter

# ❌ FORBIDDEN: Domain importing infrastructure
from analytics.infrastructure.llm.prompt_renderer import PromptRenderer  # In domain layer

# ❌ FORBIDDEN: Domain importing frameworks
from django.conf import settings  # In domain layer
```

---

## 2. Domain Layer Structure & Organization

### ✅ Correct Directory Structure
```
main/domain/
├── entities/              # Rich domain entities (framework-agnostic)
│   ├── invoice.py                # InvoiceEntity with behavior
│   ├── order.py                  # OrderEntity with behavior
│   └── value_objects/            # Immutable value objects
│       ├── money.py              # Money value object
│       ├── date_range.py         # DateRange value object
│       └── line_item.py          # LineItem value object
├── business/              # Pure functions (for ETL/webapp sharing)
│   ├── invoice/
│   │   ├── credit_notes.py       # Shared credit note logic
│   │   └── calculations.py       # Shared calculation logic
│   ├── supplier_items/
│   │   └── pricing.py            # Shared pricing logic
│   └── finance_toolkit/          # Financial calculations
├── services/              # Domain services (multi-entity operations)
│   ├── pricing_service.py        # Complex pricing coordination
│   └── approval_service.py       # Approval workflows
├── exceptions/            # Domain exceptions
├── interfaces/            # Abstract contracts (Protocols)
│   └── repositories.py           # Repository interfaces
├── types/                # Domain-specific types
└── validators/           # Business validation logic

# ❌ WRONG: Use cases in domain layer
main/domain/use_cases/    # Should be in application layer
```

**Domain Exceptions Directory**
- Keep all domain-specific exceptions in `main/domain/exceptions/`, grouped per bounded context/module (`invoice.py`, `payment.py`, etc.).
- Rich entities, services, and value objects must import their errors from this directory to avoid leaking framework/application exceptions into the domain boundary.

### ✅ File Placement Guidelines
- **Rich domain entities** → `main/domain/entities/` (framework-agnostic with behavior)
- **Value objects** → `main/domain/entities/value_objects/` (immutable, equality by value)
- **Pure business logic** → `main/domain/business/` (stateless, shared between ETL/webapp)
- **Domain services** → `main/domain/services/` (multi-entity coordination)
- **Use cases** → `analytics/application/use_cases/` (NOT domain!)
- **Interfaces/Protocols** → `main/domain/interfaces/`
- **Validation logic** → `main/domain/validators/`
- **Domain exceptions** → `main/domain/exceptions/`

---

## 3. Domain Modeling Patterns

### When to Use What: Decision Tree

**Use Pure Functions** when:
- ✅ Logic is stateless calculations (tax calculations, conversions)
- ✅ Logic must be shared between ETL and Django webapp
- ✅ Logic doesn't belong to any specific entity
- ✅ Input/output is primitives or simple data structures

**Use Rich Domain Entities** when:
- ✅ Object has identity and lifecycle (Invoice, Order, Customer)
- ✅ Object has invariants that must be protected
- ✅ Behavior logically belongs to the object itself
- ✅ Object relationships need to be managed
- ✅ State transitions require validation

**Use Value Objects** when:
- ✅ Object defined by its attributes, not identity (Money, DateRange)
- ✅ Object should be immutable
- ✅ Equality is based on values, not identity
- ✅ Can be freely shared/copied

**Use Domain Services** when:
- ✅ Logic involves multiple entities
- ✅ Logic doesn't naturally belong to one entity
- ✅ Operation requires coordination of multiple domain objects
- ✅ Stateful business process needs orchestration

### ✅ Use Enums for Statuses and Choices
- [ ] **Use Python `Enum`/`StrEnum`** when representing bounded states (status, type, decision).
  - Avoid "magic strings" such as `"APPROVED"` or `"CREDIT_NOTE"` directly on entities.
  - Enum members enforce type-safety and prevent invalid transitions.
- [ ] **Keep enums in the domain layer** (e.g., `main/domain/entities/statuses.py`) so domain logic owns the vocabulary.

```python
# ✅ CORRECT: Type-safe status definition
from enum import StrEnum
from dataclasses import dataclass

class InvoiceStatus(StrEnum):
    PENDING = "PENDING"
    APPROVED = "APPROVED"
    REJECTED = "REJECTED"

@dataclass
class InvoiceEntity:
    # ...
    status: InvoiceStatus
```

---

## 4. Pattern 1: Pure Functions (For Shared Logic)

### ✅ Extract Shared Business Logic into Pure Functions
- [ ] **Create pure functions** in `main/domain/business/`
  - No Django model imports
  - No database queries
  - Work with primitive types and dictionaries
  - Single responsibility per function

### ✅ Pure Function Pattern (Ideal for ETL/Webapp Sharing)
```python
# ✅ CORRECT: Pure function in main/domain/business/invoice/credit_notes.py
def does_contain_mixed_signed_line_items(line_items_data: List[Dict[str, Any]]) -> bool:
    """Check if line items contain both positive and negative totals.

    Pure function - no side effects, works with data structures.
    Can be used by both Django models and ETL code.
    """
    has_positive = False
    has_negative = False

    for item in line_items_data:
        total = float(item.get("total", 0))
        if total > 0:
            has_positive = True
        elif total < 0:
            has_negative = True
        if has_positive and has_negative:
            return True
    return False

# ✅ CORRECT: Use in main models (wrapper pattern - transitional approach)
# main/models.py
def does_contain_mixed_signed_line_items(self):
    """Wrapper method - maintains backwards compatibility while using pure function."""
    from main.domain.business.invoice.credit_notes import does_contain_mixed_signed_line_items

    line_items = self.metadata.get("line_items", [])
    return does_contain_mixed_signed_line_items(line_items)

# ✅ CORRECT: Use in ETL (direct import)
# analytics/domain/business/etl/import_invoice.py
from main.domain.business.invoice.credit_notes import apply_credit_note_business_logic

if invoice.invoiceType == choices.INVOICE_TYPE_CREDIT_NOTE:
    line_items_data = invoice.metadata.get("line_items", [])
    price, quantity, total = apply_credit_note_business_logic(
        price, quantity, total, line_items_data
    )
```

**Note**: The wrapper pattern is **pragmatic for Django** but not the ultimate ideal.
See Section 5 for rich domain entity approach.

### ❌ Anti-Pattern: Model-Specific Logic in Shared Modules
```python
# ❌ BAD: Requires model instance
def calculate_invoice_total(invoice: Invoice) -> Decimal:
    return invoice.line_items.aggregate(Sum('total'))['total']

# ✅ GOOD: Works with data
def calculate_invoice_total(line_items: List[Dict]) -> Decimal:
    return sum(Decimal(item.get('total', 0)) for item in line_items)
```

---

## 5. Pattern 2: Rich Domain Entities (For Business Objects with Identity)

### ✅ When to Use Rich Domain Entities
Use when objects have:
- Identity and lifecycle
- Invariants that must be protected
- Behavior that logically belongs to the object
- State transitions requiring validation

### ✅ Rich Domain Entity Pattern
```python
# ✅ CORRECT: Rich domain entity in main/domain/entities/invoice.py
from dataclasses import dataclass
from typing import List, Optional
from decimal import Decimal
from main.domain.entities.value_objects import Money, LineItem
from main.domain.exceptions import InvoiceValidationError

@dataclass
class InvoiceEntity:
    """Framework-agnostic invoice entity with business behavior.

    This is the ideal Clean Architecture approach - entity with encapsulated behavior.
    """
    id: int
    invoice_number: str
    line_items: List[LineItem]
    status: str
    _is_credit_note: bool = False

    def add_line_item(self, item: LineItem) -> None:
        """Add line item and maintain invariants."""
        if self.status == "APPROVED":
            raise InvoiceValidationError("Cannot modify approved invoice")

        self.line_items.append(item)
        self._validate_credit_note_rules()

    def calculate_total(self) -> Money:
        """Calculate total - behavior belongs to the entity."""
        return sum((item.total for item in self.line_items), Money.zero())

    def approve(self, approved_by: int) -> None:
        """State transition with validation."""
        if not self.line_items:
            raise InvoiceValidationError("Cannot approve invoice without line items")

        if self.calculate_total().amount < 0 and not self._is_credit_note:
            raise InvoiceValidationError("Negative total requires credit note flag")

        self.status = "APPROVED"

    def _validate_credit_note_rules(self) -> None:
        """Private method to maintain invariants."""
        if self._is_credit_note:
            if self.calculate_total().amount > 0:
                raise InvoiceValidationError("Credit notes must have negative totals")
```

### ✅ Repository Pattern (Translates Between Models and Entities)
```python
# ✅ CORRECT: Repository in main/domain/interfaces/repositories.py
from typing import Protocol, Optional
from main.domain.entities.invoice import InvoiceEntity

class InvoiceRepositoryInterface(Protocol):
    """Interface for invoice persistence - domain layer defines contract."""
    def get_by_id(self, invoice_id: int) -> Optional[InvoiceEntity]: ...
    def save(self, invoice: InvoiceEntity) -> None: ...
    def delete(self, invoice_id: int) -> None: ...

# ✅ CORRECT: Implementation in main/providers/infrastructure/repositories.py
from main.models import Invoice as InvoiceModel
from main.domain.entities.invoice import InvoiceEntity
from main.domain.interfaces.repositories import InvoiceRepositoryInterface

class DjangoInvoiceRepository:
    """Infrastructure layer - implements domain interface using Django ORM."""

    def get_by_id(self, invoice_id: int) -> Optional[InvoiceEntity]:
        try:
            model = InvoiceModel.objects.get(pk=invoice_id)
            return self._to_entity(model)
        except InvoiceModel.DoesNotExist:
            return None

    def save(self, invoice: InvoiceEntity) -> None:
        model = self._to_model(invoice)
        model.save()

    def _to_entity(self, model: InvoiceModel) -> InvoiceEntity:
        """Translate Django model to domain entity."""
        return InvoiceEntity(
            id=model.pk,
            invoice_number=model.invoice_number,
            line_items=[self._line_item_to_vo(item) for item in model.line_items.all()],
            status=model.status,
            _is_credit_note=model.is_credit_note,
        )

    def _to_model(self, entity: InvoiceEntity) -> InvoiceModel:
        """Translate domain entity to Django model."""
        model, _ = InvoiceModel.objects.get_or_create(pk=entity.id)
        model.invoice_number = entity.invoice_number
        model.status = entity.status
        model.is_credit_note = entity._is_credit_note
        return model
```

### ✅ Comparison: Wrapper Pattern vs Repository Pattern

**Wrapper Pattern** (Current approach - pragmatic):
```python
# Django model wraps pure function
class Invoice(models.Model):
    def calculate_total(self):
        from main.domain.business.invoice import calculate_total
        return calculate_total(self.line_items_data)

# PRO: Easy to implement, maintains backwards compatibility
# CON: Anemic domain model, duplicated API surface
```

**Repository Pattern** (Ideal Clean Architecture):
```python
# Rich entity with behavior
class InvoiceEntity:
    def calculate_total(self) -> Money:
        return sum(item.total for item in self.line_items)

# Repository handles persistence
repository.save(invoice_entity)

# PRO: True domain-driven design, framework-independent
# CON: More upfront work, requires translation layer
```

**Recommendation**:
- Use the **Repository Pattern** for all new features and greenfield domain modeling—the ultimate target state.
- Use the **Wrapper Pattern** only as a transitional bridge while refactoring legacy Django models toward repositories.

---

## 6. Pattern 3: Value Objects (For Immutable Values)

### ✅ When to Use Value Objects
- Object is defined by its attributes, not identity
- Object should be immutable
- Equality is value-based, not identity-based
- Can be freely shared/copied without side effects

### ✅ Value Object Pattern
```python
# ✅ CORRECT: Value objects in main/domain/entities/value_objects.py
from dataclasses import dataclass
from decimal import Decimal
from typing import Optional

@dataclass(frozen=True)
class Money:
    """Immutable value object representing money.

    Value objects prevent primitive obsession and encapsulate business rules.
    NOTE: The dataclass `frozen=True` flag generates value-based `__eq__`
    implementations, so equality compares attributes rather than identity.
    """
    amount: Decimal
    currency: str = "AUD"

    def __add__(self, other: 'Money') -> 'Money':
        if self.currency != other.currency:
            raise ValueError(f"Cannot add {self.currency} and {other.currency}")
        return Money(self.amount + other.amount, self.currency)

    def __mul__(self, multiplier: Decimal) -> 'Money':
        return Money(self.amount * multiplier, self.currency)

    @classmethod
    def zero(cls, currency: str = "AUD") -> 'Money':
        return cls(Decimal("0"), currency)

    def is_negative(self) -> bool:
        return self.amount < 0

@dataclass(frozen=True)
class LineItem:
    """Value object for invoice line item."""
    description: str
    quantity: Decimal
    unit_price: Money
    tax_rate: Optional[Decimal] = None

    @property
    def total(self) -> Money:
        return self.unit_price * self.quantity

    @property
    def total_with_tax(self) -> Money:
        if self.tax_rate is None:
            return self.total
        return self.total * (Decimal("1") + self.tax_rate)

@dataclass(frozen=True)
class DateRange:
    """Value object for date ranges."""
    start_date: date
    end_date: date

    def __post_init__(self):
        if self.start_date > self.end_date:
            raise ValueError("start_date must be before end_date")

    def contains(self, date: date) -> bool:
        return self.start_date <= date <= self.end_date

    def overlaps(self, other: 'DateRange') -> bool:
        return not (self.end_date < other.start_date or self.start_date > other.end_date)
```

### ❌ Primitive Obsession Anti-Pattern
```python
# ❌ BAD: Using primitives everywhere
def calculate_discount(price: float, discount_rate: float, currency: str) -> float:
    return price * (1 - discount_rate)  # Can accidentally mix currencies!

# ✅ GOOD: Using value objects
def calculate_discount(price: Money, discount_rate: Decimal) -> Money:
    return price * (Decimal("1") - discount_rate)  # Type-safe, encapsulated
```

---

## 7. Pattern 4: Domain Services (For Multi-Entity Operations)

### ✅ When to Use Domain Services
- Logic involves multiple entities
- Logic doesn't naturally belong to one entity
- Operation requires coordination of domain objects
- Stateful business process needs orchestration

### ✅ Domain Service Pattern
```python
# ✅ CORRECT: Domain service in main/domain/services/pricing_service.py
from typing import Protocol
from decimal import Decimal
from main.domain.entities.supplier_item import SupplierItem
from main.domain.entities.value_objects import Money
from main.domain.interfaces.repositories import SupplierItemRepositoryInterface

class TaxCalculatorInterface(Protocol):
    def calculate_gst(self, amount: Money, gst_rate: Decimal) -> Money: ...

class PricingService:
    """Domain service for complex pricing calculations.

    Use domain services when:
    - Logic doesn't belong to a single entity
    - Multiple entities need coordination
    - Business process requires orchestration
    """

    def __init__(
        self,
        tax_calculator: TaxCalculatorInterface,
        supplier_item_repo: SupplierItemRepositoryInterface,
    ):
        self._tax_calculator = tax_calculator
        self._supplier_item_repo = supplier_item_repo

    def calculate_order_price_with_conversions(
        self,
        supplier_item_id: int,
        quantity: Decimal,
        target_uom_id: int,
        apply_gst: bool,
        gst_rate: Decimal,
    ) -> Money:
        """Complex pricing logic involving multiple domain concepts."""
        # Load supplier item
        supplier_item = self._supplier_item_repo.get_by_id(supplier_item_id)
        if not supplier_item:
            raise ValueError(f"Supplier item {supplier_item_id} not found")

        # Convert UOM if needed
        converted_quantity = supplier_item.convert_quantity(target_uom_id, quantity)

        # Calculate base price
        base_price = supplier_item.unit_price * converted_quantity

        # Apply tax if needed
        if apply_gst:
            return self._tax_calculator.calculate_gst(base_price, gst_rate)

        return base_price
```

### ✅ Domain Service vs Pure Function

**Use Pure Function** when:
```python
# Stateless, no dependencies, simple calculation
def calculate_gst_amount(amount: Decimal, gst_rate: Decimal) -> Decimal:
    return amount * gst_rate
```

**Use Domain Service** when:
```python
# Requires dependencies, coordinates multiple entities, stateful
class InvoiceApprovalService:
    def __init__(self, invoice_repo, notification_service, audit_log):
        self._invoice_repo = invoice_repo
        self._notification_service = notification_service
        self._audit_log = audit_log

    def approve_invoice(self, invoice_id: int, approved_by: int) -> None:
        # Coordinates multiple domain concepts
        invoice = self._invoice_repo.get_by_id(invoice_id)
        invoice.approve(approved_by)
        self._invoice_repo.save(invoice)
        self._notification_service.notify_approval(invoice)
        self._audit_log.log_approval(invoice, approved_by)
```

---

## 8. Advanced: Aggregates & Consistency Boundaries

### ✅ Understanding Aggregates
An **aggregate** is a cluster of domain objects treated as a single unit for data changes.
- One entity is the **aggregate root** (entry point for modifications)
- All changes to aggregate members go through the root
- Maintains consistency boundaries

### ✅ Aggregate Pattern
```python
# ✅ CORRECT: Invoice is aggregate root, LineItems are members
class InvoiceEntity:  # Aggregate root
    """Invoice is the aggregate root for invoice + line items."""

    def __init__(self, invoice_id: int, line_items: List[LineItem]):
        self.id = invoice_id
        self._line_items = line_items  # Private - cannot be modified directly

    def add_line_item(self, item: LineItem) -> None:
        """All modifications go through the aggregate root."""
        self._line_items.append(item)
        self._recalculate_totals()  # Maintain consistency

    def remove_line_item(self, item_id: int) -> None:
        """Aggregate root enforces invariants."""
        self._line_items = [item for item in self._line_items if item.id != item_id]
        self._recalculate_totals()

    @property
    def line_items(self) -> List[LineItem]:
        """Read-only access to prevent bypassing invariants."""
        return self._line_items.copy()

# ❌ WRONG: Modifying aggregate members directly
invoice.line_items[0].quantity = 10  # Bypasses aggregate root!

# ✅ CORRECT: Modifications through aggregate root
invoice.update_line_item_quantity(line_item_id=0, new_quantity=10)
```

### ✅ Identifying Aggregates
Common aggregate patterns:
- **Order** (root) + OrderItems (members)
- **Invoice** (root) + LineItems (members)
- **Cart** (root) + CartItems (members)
- **User** (root) + Profile, Preferences (members)

**Rule**: If objects must change together to maintain consistency, they belong in the same aggregate.

---

## 9. Advanced: Domain Events (Optional)

### ✅ When to Use Domain Events
- Decouple domain objects that need to react to changes
- Trigger side effects without tight coupling
- Maintain audit log of domain state changes
- Enable event sourcing patterns

### ✅ Domain Event Pattern
```python
# ✅ CORRECT: Domain events in main/domain/events.py
from dataclasses import dataclass
from datetime import datetime
from typing import List

@dataclass(frozen=True)
class DomainEvent:
    """Base class for all domain events."""
    occurred_at: datetime

@dataclass(frozen=True)
class InvoiceApprovedEvent(DomainEvent):
    """Raised when invoice is approved."""
    invoice_id: int
    approved_by: int
    total_amount: Decimal

@dataclass(frozen=True)
class InvoiceLineItemAddedEvent(DomainEvent):
    """Raised when line item is added."""
    invoice_id: int
    line_item_id: int
    amount: Decimal

# ✅ CORRECT: Entity emits events
class InvoiceEntity:
    def __init__(self):
        self._events: List[DomainEvent] = []

    def approve(self, approved_by: int) -> None:
        """State change emits event."""
        self.status = "APPROVED"
        self._events.append(InvoiceApprovedEvent(
            occurred_at=datetime.now(),
            invoice_id=self.id,
            approved_by=approved_by,
            total_amount=self.calculate_total().amount,
        ))

    def collect_events(self) -> List[DomainEvent]:
        """Application layer collects and processes events."""
        events = self._events.copy()
        self._events.clear()
        return events

# ✅ CORRECT: Application layer handles events
# analytics/application/use_cases/approve_invoice_use_case.py
class ApproveInvoiceUseCase:
    def execute(self, invoice_id: int, approved_by: int) -> None:
        invoice = self._repository.get_by_id(invoice_id)
        invoice.approve(approved_by)
        self._repository.save(invoice)

        # Process events
        for event in invoice.collect_events():
            self._event_publisher.publish(event)
```

**Note**: Domain events are advanced. Use only when decoupling is critical.

---

## 10. Dependency Injection & Type Safety

### ✅ Use Dependency Injection for Data Access
```python
# ✅ CORRECT: Pure function with injected data fetchers
def calculate_uom_conversion(
    supplier_item_id: int,
    from_uom_id: Optional[int],
    to_uom_id: int,
    get_supplier_item_conversion: Callable,
    get_general_uom_conversion: Callable,
) -> Optional[float]:
    if from_uom_id == to_uom_id:
        return 1.0

    # Try supplier-specific conversion
    if get_supplier_item_conversion:
        conversion = get_supplier_item_conversion(supplier_item_id, to_uom_id)
        if conversion is not None:
            return conversion

    # Fall back to general UOM conversion
    if get_general_uom_conversion:
        conversion = get_general_uom_conversion(from_uom_id, to_uom_id)
        if conversion is not None:
            return conversion

    return None
```

### ✅ Use Protocols for Type Safety
```python
# ✅ CORRECT: Protocol defines shape without coupling to models
from typing import Protocol

class SupplierItemProtocol(Protocol):
    """Works with any object that has these fields."""
    pk: int
    uom_id: Optional[int]
    pricePerUOM: Optional[float]
```

---

## 11. Testing Standards

### ✅ Test-Driven Development (TDD) Workflow

**Follow Red-Green-Refactor cycle for domain code:**

1. **🔴 RED**: Write failing test first
   ```python
   # Test defines expected behavior
   def test_create_invoice_validates_total():
       command = CreateInvoiceCommand(total=-100.00, ...)
       with pytest.raises(InvalidInvoiceDataError):
           invoice_repository.create(command)
   ```

2. **🟢 GREEN**: Write minimal code to pass
   ```python
   @dataclass(frozen=True)
   class CreateInvoiceCommand:
       total: Decimal

       def __post_init__(self):
           if self.total < 0:
               raise InvalidInvoiceDataError("Total cannot be negative")
   ```

3. **♻️ REFACTOR**: Improve without changing behavior
   ```python
   # Extract validation to method
   def _validate_total(self):
       if self.total < 0:
           raise InvalidInvoiceDataError("Total cannot be negative")
   ```

**Benefits of TDD:**
- ✅ Tests drive design (better APIs)
- ✅ Confidence in changes (immediate feedback)
- ✅ Documentation (tests show usage)
- ✅ Fast development (no manual testing)

### ✅ Domain Test Infrastructure

**Use fakes (not mocks) for repositories:**

```python
# ✅ CORRECT: In-memory fake repository
class InMemoryInvoiceRepository:
    """Fake implementation for testing - realistic behavior."""

    def __init__(self):
        self._invoices = {}
        self._next_id = 1

    def create(self, command: CreateInvoiceCommand) -> InvoiceLike:
        invoice_id = self._next_id
        self._next_id += 1
        invoice = MockInvoice(id=invoice_id, ...)
        self._invoices[invoice_id] = invoice
        return invoice

    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        if invoice_id not in self._invoices:
            raise InvoiceNotFoundError(f"Invoice {invoice_id} not found")
        return self._invoices[invoice_id]

# Use in tests
def test_invoice_creation(invoice_repository):  # Pytest fixture
    command = CreateInvoiceCommand(...)
    invoice = invoice_repository.create(command)
    assert invoice.id is not None
```

**Why Fakes > Mocks:**
- ✅ Implements full interface (type-safe)
- ✅ Realistic behavior (ID generation, filtering, etc.)
- ✅ Reusable across tests
- ✅ No mocking framework needed
- ✅ Tests behavior, not implementation

**When to use unittest.mock:**
- Testing error conditions (`side_effect=DatabaseError()`)
- Verifying method calls (`assert_called_once_with()`)
- External integrations (APIs, not repositories)

### ✅ Builder Pattern for Test Data

**Use builders to create test data easily:**

```python
# ✅ CORRECT: Builder pattern in tests/domain/fixtures/builders.py
class InvoiceBuilder:
    """Fluent API for creating test invoices."""

    def __init__(self):
        self._total = 0.0
        self._supplier_id = None
        self._metadata = {}

    def with_total(self, total: float) -> 'InvoiceBuilder':
        self._total = total
        return self

    def with_supplier(self, supplier_id: int) -> 'InvoiceBuilder':
        self._supplier_id = supplier_id
        return self

    def approved(self) -> 'InvoiceBuilder':
        """Pre-built state for common scenario."""
        self._metadata["state"] = "approved"
        return self

    def build(self) -> MockInvoice:
        return MockInvoice(
            total=self._total,
            supplier_id=self._supplier_id,
            metadata=self._metadata.copy()
        )

# Use in tests - readable and expressive
def test_approved_invoice_cannot_be_modified():
    invoice = (
        InvoiceBuilder()
        .with_supplier(10)
        .with_total(100.00)
        .approved()  # Pre-built state
        .build()
    )
    # Test behavior...
```

**Why Builders > FactoryBoy for domain tests:**
- ✅ No Django dependency
- ✅ Pure Python (fast, portable)
- ✅ More flexible
- ✅ Better for domain tests

**Note:** Still use FactoryBoy for integration tests with Django ORM

### ✅ Pytest Fixtures for Clean Tests

**Define reusable fixtures in conftest.py:**

```python
# tests/domain/conftest.py
@pytest.fixture
def invoice_repository():
    """Provide in-memory invoice repository."""
    return InMemoryInvoiceRepository()

@pytest.fixture
def invoice_builder():
    """Provide fresh builder instance."""
    return InvoiceBuilder()

@pytest.fixture
def sample_invoice(invoice_repository):
    """Pre-built invoice with sensible defaults."""
    command = CreateInvoiceCommand(
        restaurant_id=1,
        invoice_source="EMAIL",
        total=100.00,
    )
    return invoice_repository.create(command)

# Use in tests - no setup boilerplate
def test_something(sample_invoice, invoice_repository):
    # Fixtures provide everything needed!
    invoice_repository.save_metadata(sample_invoice.id, {...})
    # Test stays focused on behavior
```

### ✅ Test Performance Expectations

**Domain tests MUST be fast:**

- [ ] **Full test suite**: <200ms (39 tests in ~160ms)
- [ ] **Per test**: <10ms average
- [ ] **Setup time**: <10ms
- [ ] **NO database** required
- [ ] **NO Django** required

**How to achieve:**
```bash
# Run domain tests without Django
pytest tests/domain/ -v -p no:django -o addopts=""

# Should complete in <200ms
# Example: 39 passed in 0.16s ✅
```

**If tests are slow:**
- ❌ Importing Django models (blocks domain import)
- ❌ Using database/ORM
- ❌ Using FactoryBoy in domain tests
- ❌ Network calls or file I/O

### ✅ Pure Functions Are Easy to Test
```python
# ✅ CORRECT: Simple unit tests for pure functions
def test_credit_note_mixed_signs():
    line_items = [{"total": 100}, {"total": -50}]
    assert does_contain_mixed_signed_line_items(line_items) == True

def test_credit_note_transformations():
    price, qty, total = apply_credit_note_business_logic(
        10.0, 5.0, 50.0, [{"total": -100}]
    )
    assert price == 10.0
    assert qty == -5.0
    assert total == -50.0
```

### ✅ Coverage Requirements
- [ ] **≥ 90% test coverage** for domain layer
- [ ] **Test every branch** including error paths
- [ ] **Test edge cases** (null, empty arrays, zero values)
- [ ] **Use fakes for repositories** (not mocks)
- [ ] **Use unittest.mock only** for error conditions or external services

### ✅ Test Organization
```
tests/domain/
├── fakes/                    # In-memory repository implementations
│   ├── repositories.py       # Fake repositories (permanent - use in all domain tests)
│   └── commands.py           # ⚠️ TEMPORARY: Test stubs (until Violation 2 fixed)
├── fixtures/                 # Test data builders
│   └── builders.py           # Builder pattern for creating test data
├── invoices/
│   ├── test_invoice_repository.py
│   ├── test_invoice_builder.py
│   └── test_fixtures_demo.py
└── conftest.py               # Pytest fixtures

# ⚠️ NOTE: commands.py contains simplified test stubs because real commands
# trigger Django imports. Once Violation 2 is fixed (domain layer no longer
# imports main.models), replace test stubs with real domain commands:
#   from main.domain.invoices.commands import CreateInvoiceCommand
```

---

## 12. Code Quality Standards

### ✅ General Principles
- [ ] **No business logic in views** - Keep controllers thin
- [ ] **No business logic in models** (except simple CRUD)
- [ ] **Business logic only accesses providers through interfaces**
- [ ] **Prefer templatetags** for reusable template logic over views
- [ ] **Raise domain exceptions** - Domain logic should raise exceptions defined in its own `main/domain/exceptions/` modules (stdlib/third-party exceptions only when unavoidable).

### ✅ Import Organization
- [ ] **Imports at top of module** (not inside functions unless necessary)
- [ ] **Check for existing libraries** before adding dependencies
- [ ] **Avoid `getattr`/`hasattr`** - prefer direct attribute access
- [ ] **Prefer dataclasses over dicts** for structured data

### ✅ Code Style
- [ ] **Preserve exact indentation** when editing
- [ ] **Use type annotations** in Python code
- [ ] **Descriptive test names** - describe behavior, not implementation
- [ ] **No TODO/FIXME/placeholder** implementations

---

## 13. Common Violations & How to Fix Them

### ❌ Violation 1: Use Cases in Domain Layer
**Problem**: `analytics/domain/use_cases/` contains orchestration logic and Django imports

**Fix**:
```bash
# Move use cases to application layer
Move: analytics/domain/use_cases/prepare_report_use_case.py
To:   analytics/application/use_cases/prepare_report_use_case.py
```

### ❌ Violation 2: ETL Importing Main Models
**Problem**: ETL code imports Django models directly

**Fix**:
```python
# ❌ BAD: ETL importing models
from main.models import SupplierItem
result = SupplierItem.objects.get(pk=item_id).convert_to(uom)

# ✅ GOOD: ETL using shared business logic
from main.domain.business.uom_conversion import calculate_uom_conversion
result = calculate_uom_conversion(item_id, from_uom, to_uom, getter_func, ...)
```

### ❌ Violation 3: Business Logic in Models
**Problem**: Complex calculations embedded in Django model methods

**Fix**:
```python
# ❌ BAD: Business logic in model
class Invoice(models.Model):
    def calculate_taxable_amounts(self):
        # Complex GST calculations...
        return taxable, non_taxable

# ✅ GOOD: Extract to pure function
# main/domain/business/invoice/calculations.py
def calculate_taxable_amounts(line_items: List[Dict], gst_rate: float) -> Tuple[float, float]:
    # Pure function implementation
    return taxable, non_taxable

# main/models.py
class Invoice(models.Model):
    def calculate_taxable_amounts(self):
        from main.domain.business.invoice.calculations import calculate_taxable_amounts
        return calculate_taxable_amounts(self.line_items, self.restaurant.gst)
```

### ❌ Violation 4: Import Chain Through `__init__.py` (BLOCKS TDD)
**Problem**: Domain `__init__.py` files eagerly import entities that transitively import Django models

**Impact**: Cannot import domain code in tests without Django initialization

**Example**:
```python
# main/domain/invoices/__init__.py
from .commands import CreateInvoiceCommand  # Eager import
from .entities import InvoiceApprovalProcess  # Eager import

# This creates an import chain:
# commands.py → entities/line_items.py → business/supplier_items/tax.py → main.models

# Result: Cannot test domain code!
# pytest tests/domain/test_invoice.py
# django.core.exceptions.ImproperlyConfigured: Requested setting INSTALLED_APPS...
```

**Fix**:
```python
# ✅ OPTION 1: Remove eager imports from __init__.py
# main/domain/invoices/__init__.py
# (keep it minimal or empty)

# Import directly where needed:
from main.domain.invoices.commands import CreateInvoiceCommand
from main.domain.invoices.entities import InvoiceApprovalProcess

# ✅ OPTION 2: Fix the underlying violation
# Remove Django imports from domain layer entirely
# main/domain/business/supplier_items/tax.py
# ❌ from main.models import SupplierItem
# ✅ Use repository pattern with protocols instead

# ✅ OPTION 3: Temporary workaround for testing
# Create test stubs in tests/domain/fakes/ until violation is fixed
# tests/domain/fakes/commands.py
@dataclass
class CreateInvoiceCommand:  # Simplified version
    restaurant_id: int
    invoice_source: str
    total: Optional[float] = None
```

**Critical Discovery from Phase 1.2**:
- Domain tests should run in ~160ms (39 tests) without Django
- But import chain forces Django initialization
- Test stubs needed as temporary workaround
- **Root cause**: Violation 2 (domain importing `main.models`)

### ❌ Violation 5: Missing Null/Boundary Checks
**Problem**: Code assumes data exists without guards

**Fix**:
```python
# ❌ BAD: No null check
def process_invoice(self):
    supplier_name = self.supplier.name  # AttributeError if supplier is None

# ✅ GOOD: Guard for missing data
def process_invoice(self):
    if not self.supplier:
        raise ValidationError("Supplier required for processing")
    supplier_name = self.supplier.name

# ❌ BAD: Division without zero check
gst_amount = total / restaurant.gst  # ZeroDivisionError if gst is 0

# ✅ GOOD: Handle zero/None cases
if not restaurant.gst:
    raise ValidationError("GST rate must be configured")
gst_amount = total / restaurant.gst
```

---

## 14. Architecture Enforcement Checklist

### Before Committing Code
- [ ] Run import-linter: `make lint-imports`
- [ ] Check no Django imports in domain layer
- [ ] Verify use cases are in application layer
- [ ] Confirm pure functions have no external dependencies
- [ ] Test business logic with unit tests
- [ ] Verify test coverage ≥ 90%

### Code Review Checklist
- [ ] **AR-01**: No test file or coverage < 90%
- [ ] **AR-02**: TypeScript/Lint/Build error
- [ ] **AR-03**: UI contains business logic or data calls
- [ ] **AR-06**: Circular import, dynamic import inside fn
- [ ] **Domain Layer**: No framework dependencies
- [ ] **Domain Layer**: No infrastructure imports
- [ ] **Use Cases**: Located in application layer only

---

## 15. Quick Reference: When to Apply Patterns

Apply business logic separation when:
- ✅ ETL code calls model methods
- ✅ Business logic is embedded in model properties
- ✅ Complex calculations exist in models
- ✅ ETL needs to work in production without full Django models

Common patterns to extract:
1. **Calculations**: Price calculations, conversions, aggregations
2. **Validations**: Business rule validations
3. **Transformations**: Data formatting, parsing, normalization
4. **Lookups**: Complex queries or joins
5. **State Machines**: Status transitions, workflow logic

---

## 16. Self-Validation Questions

Before marking work as complete, ask yourself:

1. **Dependency Rules**
   - Did I import any Django/framework code in the domain layer?
   - Did I import infrastructure code from domain layer?
   - Did I place use cases in the application layer (not domain)?

2. **Business Logic**
   - Is the business logic in pure functions?
   - Can the logic work with dictionaries and primitive types?
   - Is the logic shared between main app and ETL?

3. **Testing**
   - Did I write unit tests for all pure functions?
   - Is test coverage ≥ 90%?
   - Did I test edge cases (null, empty, zero)?

4. **Type Safety**
   - Did I use type annotations?
   - Did I use Protocols for interface definitions?
   - Did I handle Optional types correctly?

5. **Error Handling**
   - Did I add null/boundary checks?
   - Did I raise appropriate domain exceptions?
   - Did I avoid generic try/except blocks?

6. **Domain Modeling**
   - Should this be a pure function, entity method, or domain service?
   - Should primitives be replaced with value objects?
   - Are aggregates boundaries correctly enforced?
   - Did I use repository pattern for entity persistence?

---

## 17. Example Migration Checklist

When extracting business logic from a model:

- [ ] **Step 1**: Identify the complex method on the model
- [ ] **Step 2**: Create pure function in `main/domain/business/`
- [ ] **Step 3**: Use dependency injection for data access
- [ ] **Step 4**: Make it work with IDs, not model instances
- [ ] **Step 5**: Update original model to use wrapper pattern
- [ ] **Step 6**: Import pure function in ETL code
- [ ] **Step 7**: Provide ETL-specific getter functions
- [ ] **Step 8**: Test both model wrapper and ETL usage
- [ ] **Step 9**: Ensure results are identical
- [ ] **Step 10**: Update test coverage

---

## Summary

**Golden Rules**:
1. **Domain layer = Pure Python only** (no Django, no frameworks)
2. **Use cases = Application layer** (never domain layer)
3. **Choose the right pattern**:
   - Pure functions → Stateless calculations, ETL/webapp sharing
   - Rich entities → Objects with identity, behavior, and invariants
   - Value objects → Immutable values defined by attributes
   - Domain services → Multi-entity coordination
4. **Repository pattern** → Abstract persistence, translate models ↔ entities
5. **Aggregates** → Maintain consistency boundaries, modify through root
6. **Type safety** → Use Protocols, type annotations, avoid primitive obsession
7. **Test coverage** → ≥ 90% for all domain code

**Decision Tree**:
- Sharing logic between ETL and webapp? → **Pure function**
- Object has identity and lifecycle? → **Rich entity**
- Object is immutable and defined by values? → **Value object**
- Logic spans multiple entities? → **Domain service**
- Need framework-agnostic persistence? → **Repository pattern**

**When in doubt**: If it imports Django, it doesn't belong in the domain layer.

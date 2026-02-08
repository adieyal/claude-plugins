# 📄 **Document 3: Migration & Anti-Pattern Guide**

**Filename:** `application-migration.md`
**Role:** A practical manual for upgrading legacy code + anti-patterns and fixes.

---

# Migration & Anti-Pattern Guide

**Version:** 1.0
**Status:** Informational
**Last Updated:** 2025-11-20

This guide explains how to migrate legacy code to the architecture defined in the **Application Layer Standard** and how to fix common anti-patterns.

---

# 1. Migration Recipes

## 1.1 Positional Constructor → Keyword-Only Constructor

**Before:**

```python
def __init__(self, repo, service):
    self.repo = repo
```

**After:**

```python
def __init__(self, *, repo, service):
    self._repo = repo
```

---

## 1.2 Domain Entities Returned → DTO Returned

**Before:**

```python
def execute(self, request):
    return self.repo.get(request.id)
```

**After:**

```python
@dataclass(frozen=True)
class GetInvoiceResult:
    id: int
    number: str

def execute(self, request):
    invoice = self._repo.get(request.id)
    return GetInvoiceResult(id=invoice.pk, number=invoice.number)
```

---

## 1.3 Inline Imports → Top-Level Imports

**Before:**

```python
def execute():
    from .dto import Result
```

**After:**

```python
from .dto import Result
```

---

## 1.4 Ad-Hoc Exceptions → Application Exceptions

**Before:**

```python
raise Exception("not found")
```

**After:**

```python
raise InvoiceAppError(code="not_found")
```

---

## 1.5 Infra Leakage → Use of Ports

**Before:**

```python
self.client = StripeClient()
```

**After:**

```python
def __init__(self, *, payments: IPaymentGateway):
    self._payments = payments
```

---

# 2. Anti-Patterns and Fixes

## 2.1 Returning Domain Entities

**Violation:** Standard §3.2
**Fix:** Generate DTOs.

---

## 2.2 Business Logic Inside DTOs

**Violation:** Standard §4
**Fix:** Move logic to a domain service.

---

## 2.3 Use Case Performing IO Directly

**Violation:** Standard §2 “Infrastructure-independent”
**Fix:** Wrap in a port.

---

## 2.4 No Error Mapping

**Violation:** Standard §5
**Fix:** Wrap domain exceptions in application exceptions.

---

## 2.5 Use Case with Multiple Responsibilities

**Violation:** Standard §3
**Fix:** Split into separate use cases.

---

## 2.6 Mutable DTO Without Justification

**Violation:** Standard §4.3
**Fix:** Freeze or document.

---

## 2.7 Infrastructure in Domain Service

**Problem:**
A "domain service" that imports Django models, performs I/O, or manages transactions.

**Before:**

```python
# main/domain/invoices/services/invoice_service.py
from django.db import transaction
from main.models import Invoice, InvoiceAttachment

class SyncInvoiceService:
    @transaction.atomic
    def upload_and_analyze_invoice(self, files, user):
        invoice = Invoice.objects.create(...)  # Django ORM
        uploader = UploaderFactory.get_factory()  # Infrastructure
        uploader.upload(obj=attachment, data=file)  # I/O
        return invoice  # Returns entity
```

**After:**

Split into three layers:

```python
# 1. Domain service (pure business logic)
# main/domain/invoices/services/duplicate_detection.py
class DuplicateDetectionService:
    def find_duplicate(
        self,
        invoice: Invoice,
        existing: list[Invoice]
    ) -> Invoice | None:
        """Pure business logic - no infrastructure."""
        for candidate in existing:
            if self._is_duplicate(invoice, candidate):
                return candidate
        return None

# 2. Infrastructure adapter
# main/providers/infrastructure/adapters/invoice_storage.py
class InvoiceStorageAdapter:
    def store_attachment(
        self,
        invoice_id: int,
        file_data: bytes
    ) -> str:
        """Infrastructure concern - file storage."""
        uploader = UploaderFactory.get_factory()
        return uploader.upload(data=file_data)

# 3. Application use case (orchestration)
# main/application/invoice_management/usecases/upload_invoice.py
class UploadInvoiceUseCase:
    def __init__(
        self,
        *,
        invoice_repo: IInvoiceRepository,
        storage: IInvoiceStorage,
        duplicate_detector: DuplicateDetectionService,
    ):
        self._repo = invoice_repo
        self._storage = storage
        self._detector = duplicate_detector

    @transaction.atomic
    def execute(
        self, request: UploadInvoiceRequest
    ) -> UploadInvoiceResult:
        # Create invoice
        invoice = Invoice.create(...)
        self._repo.save(invoice)

        # Store file
        url = self._storage.store_attachment(invoice.id, request.file)

        # Check duplicates
        existing = self._repo.find_recent(...)
        duplicate = self._detector.find_duplicate(invoice, existing)

        return UploadInvoiceResult(
            invoice_id=invoice.id,
            is_duplicate=duplicate is not None,
        )
```

**Why split?**
- Domain service = testable without database
- Infrastructure = swappable implementations
- Use case = orchestration with clear boundaries

---

## 2.8 Application Service Containing Business Logic

**Problem:**
An application service that performs business calculations or validations instead of delegating.

**Before:**

```python
class InvoiceManagementService:
    def process_invoice(self, invoice_id: int) -> ProcessResult:
        invoice = self._repo.get(invoice_id)

        # ❌ Business logic in application service
        total = sum(item.price * item.quantity for item in invoice.items)
        if total > 10000:
            discount = total * 0.1
        else:
            discount = 0

        invoice.apply_discount(discount)
        self._repo.save(invoice)

        return ProcessResult(success=True)
```

**After:**

```python
# Move business logic to domain service
class InvoicePricingService:
    def calculate_discount(self, invoice: Invoice) -> Decimal:
        """Business rule: 10% discount for orders over $10,000."""
        total = invoice.calculate_total()
        if total > Decimal("10000"):
            return total * Decimal("0.1")
        return Decimal("0")

# Application service delegates
class InvoiceManagementService:
    def __init__(
        self,
        *,
        pricing_service: InvoicePricingService,
        apply_discount_use_case: ApplyDiscountUseCase,
    ):
        self._pricing = pricing_service
        self._apply_discount = apply_discount_use_case

    def process_invoice(self, invoice_id: int) -> ProcessResult:
        # Delegate to use case
        return self._apply_discount.execute(
            ApplyDiscountRequest(invoice_id=invoice_id)
        )
```

---

## 2.9 Application Service as Simple Pass-Through

**Problem:**
Creating an application service that adds no value.

**Before:**

```python
# Unnecessary wrapper
class OrderService:
    def __init__(self, *, create_order: CreateOrderUseCase):
        self._create = create_order

    def create_order(self, request: CreateOrderRequest) -> CreateOrderResult:
        return self._create.execute(request)  # Just passes through
```

**After:**

```python
# Just use the use case directly
from main.application.orders.usecases import CreateOrderUseCase

# In controller/view
result = create_order_use_case.execute(request)
```

**When is a service justified?**
- Coordinates 3+ use cases
- Shares complex context loading
- Provides domain-specific queries alongside commands
- Implements a port for external systems

---

# 3. Migration Strategy for "Fat Services"

## 3.1 Identify Service Type

**Step 1:** Determine what kind of service you have:

| Pattern | Location | Dependencies | Operations |
|---------|----------|--------------|------------|
| **Domain Service** | `domain/*/services/` | Entities, value objects | Pure business logic |
| **Application Service** | `application/*/services/` | Use cases, ports | Orchestration, queries |
| **Infrastructure Service** | `providers/infrastructure/` | External APIs, DB | Technical operations |

**Step 2:** If service has mixed concerns, split it.

## 3.2 Splitting Example

**Original mixed service:**

```python
# main/domain/invoices/services/invoice_service.py (WRONG LAYER)
class InvoiceService:
    def upload_invoice(self, files, user):
        # File I/O (infrastructure)
        data = self._merge_pdfs(files)

        # Database (infrastructure)
        invoice = Invoice.objects.create(...)

        # Business logic (domain)
        duplicate = self._check_duplicate(invoice)

        # External API (infrastructure)
        self._send_notification(invoice)

        return invoice
```

**After splitting:**

```python
# 1. Domain: main/domain/invoices/services/duplicate_detection.py
class DuplicateDetectionService:
    def check_duplicate(self, invoice, candidates):
        # Pure logic - no I/O

# 2. Infrastructure: main/providers/infrastructure/pdf/merger.py
class PDFMerger:
    def merge_files(self, files):
        # File operations

# 3. Infrastructure: main/providers/infrastructure/notifications/notifier.py
class InvoiceNotifier:
    def notify_creation(self, invoice_id):
        # External API

# 4. Application: main/application/invoice_management/usecases/upload_invoice.py
class UploadInvoiceUseCase:
    def __init__(
        self,
        *,
        invoice_repo: IInvoiceRepository,
        pdf_merger: IPDFMerger,
        duplicate_detector: DuplicateDetectionService,
        notifier: INotifier,
    ):
        # Orchestrates all concerns

    def execute(self, request):
        # Clean orchestration with injected dependencies
```

---

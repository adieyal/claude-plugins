# 📄 **Document 3: Domain Layer Migration Guide**

**Filename:** `domain-migration-guide.md`
**Role:** Refactoring manual for legacy code and ORM-bound domain logic.

---

# Domain Layer Migration Guide

**Version:** 1.0
**Status:** Informational
**Last Updated:** 2025-11-20

This guide describes how to migrate legacy Django-bound domain code toward Clean Architecture.

---

## 1. Migration Philosophy

Refactoring the domain layer is a *strangler process.*
You extract logic piece by piece, gradually isolating Django dependencies.

The end state:

* domain layer = pure Python
* infrastructure layer = Django ORM implementations
* application layer orchestrates both

---

## 2. Critical Violations to Fix First

1. **Domain importing application DTOs**
2. **Domain depending on Django models (99 files)**
3. **Domain services calling ORM model methods**
4. **Business logic implemented inside Django models**

These MUST be removed before deeper DDD modeling.

---

## 3. Sequential Migration Plan

### Phase 1 — Fix Dependency Direction (2 weeks)

1. Remove application DTO imports from domain ports
2. Introduce domain-native command/value objects
3. Move DTOs from domain → application where appropriate

### Phase 2 — Introduce Repository Pattern (1–2 months)

1. For each domain area (invoice, order, supplier):

   * Define a repository port in `domain/ports/`
   * Implement Django adapter in `infrastructure/repositories/`
2. Replace all direct ORM calls in domain services with repository ports

### Phase 3 — Extract Logic from Models (ongoing)

Replace:

```python
invoice.extract_line_items()
```

with:

```python
LineItemMatchingService.match(invoice_entity)
```

### Phase 4 — Introduce Rich Entities & Value Objects

Gradually transform data carriers into behavior-rich entities:

* Move invariants into entities
* Create value objects (`Money`, `DateRange`, `LineItem`)
* Consolidate business rules

### Phase 5 — Establish Aggregates & Domain Events

Add explicit aggregate roots and events for state transitions.
Examples:

* `InvoiceApprovedEvent`
* `AnalysisRunAcceptedEvent`

---

## 4. Case Study: Invoice Domain

### **Before (Current, Violating)**

* `LineItemMatchingService` calls Django model methods
* DTOs in the domain layer
* Entities missing
* Invariants not enforced or scattered

### **After (Target State)**

* Domain entities: `InvoiceEntity`, `InvoiceAnalysisEntity`
* Value objects: `LineItem`, `Money`, `MatchDetails`
* Domain services: `InvoiceComparisonService`, `ProviderSelectionService`
* Repository ports: `InvoiceRepositoryPort`, `SupplierRepositoryPort`
* Infrastructure: `DjangoInvoiceRepository` implementing ports

---

## 5. How to Refactor a Single Model Method

### Example: Extract Logic from Django Model

#### Before (model method):

```python
class Invoice(models.Model):
    def calculate_totals(self):
        ...
```

#### Step 1 — Pure Function

```python
def calculate_totals(items: list[dict]) -> Decimal:
    ...
```

#### Step 2 — Move to domain

```
domain/business/invoice/calculations.py
```

#### Step 3 — Create wrapper for backward compatibility

```python
class Invoice(models.Model):
    def calculate_totals(self):
        from domain.business.invoice.calculations import calculate_totals
        return calculate_totals(self.metadata["line_items"])
```

#### Step 4 — Entity method (Phase 2)

```python
@dataclass
class InvoiceEntity:
    line_items: list[LineItem]
    def calculate_totals(self) -> Money:
        ...
```

---

## 6. Eliminating Direct ORM Calls

Domain services currently call model methods like:

```python
invoice.extract_line_items()
order.set_invoice(invoice)
```

Replace with:

1. Repository ports
2. Domain entities with behavior
3. Application layer orchestration

---

## 7. Testing Migration

Domain tests MUST run without Django.

### Before Refactor

* Django imported → domain tests impossible without database
* Slow test suite

### After Refactor

* All domain tests pure Python
* Domain test suite <200ms
* Full behavior tested in isolation

---

## 8. Metrics for Completion

### You are done when:

* 0 domain files import Django models
* 0 domain files import application DTOs
* Repository pattern fully adopted
* All business logic extracted from ORM models
* Domain tests do not initialize Django
* Domain entities enforce invariants
* Ports are stable, well-documented
* Domain events replace cross-module coupling

---

## 9. Reference Extracted Objects

Includes:

* InvoiceAnalysisStore
* InvoiceAnalysisRun
* InvoiceComparisonService
* ProviderSelectionService
* RunStatus, ComparisonStatus
* MatchDetails
* LineItemMatchingResult

All described in detail in the “Domain Objects Catalog” (your provided analysis).

---

## 10. Developer Workflow During Migration

Each time you touch code:

1. Move logic out of Django model → pure function
2. Move pure function → domain/business
3. Create a test in `tests/domain/`
4. Ensure test runs without Django
5. Replace direct ORM calls with repository ports
6. Consider whether logic belongs in an entity or service
7. Remove any infrastructure or application imports
8. Align naming with domain conventions

This incremental method avoids big-bang rewrites.

---

# End of Document 3

---

If you want, I can also:

* generate a **Domain Objects Index** (machine-readable for RAG)
* produce **class diagrams** for entities, services, aggregates
* generate **migration sequences** specific to your 99 Django-importing domain files
* create a **unified architecture handbook** combining domain & application layers

Just tell me the format you want next.




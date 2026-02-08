# Clean Architecture Feature Design Template

This document provides the workflow for designing features using Clean Architecture principles. Use this template before writing any code.

## Design Workflow Overview

1. **Feature Understanding** - Clarify requirements
2. **Domain Analysis** - Identify core business concepts
3. **Use Case Definition** - Define application orchestration
4. **Ports Required** - Identify dependencies
5. **Infrastructure Adapters** - Plan implementations
6. **Presentation Entry Points** - Define how feature is triggered
7. **Composition/Wiring** - Plan dependency injection
8. **Pre-Implementation Checklist** - Verify design
9. **File Manifest** - List files to create/modify

---

## Phase 1: Feature Understanding

Before designing, answer these questions:

```text
## 1. Feature Understanding

**Summary**: [one sentence describing the feature]

**Actor**: [who/what triggers this - user, scheduler, external system]

**Outcome**: [what state change or output is expected]

**Scenarios**:
1. Happy path: ...
2. Edge case: ...
3. Failure mode: ...
```

---

## Phase 2: Domain Analysis

Identify the core business concept:

- Does this concept already exist in `references/domain/objects-catalog.md`?
- Is this a new entity, value object, aggregate, or domain service?
- What invariants must be protected?

```text
## 2. Domain Analysis

**Core Concept**: [entity/value object/aggregate name]

**Existing or New**: [reference existing OR propose new]

**Invariants**:
- [business rule that must always be true]

**Domain Behavior** (methods that belong in domain):
- [e.g., "Invoice.can_retry_analysis() -> bool"]

**Domain Events** (if any):
- [e.g., "AnalysisRetryRequested"]
```

---

## Phase 3: Use Case Definition

The use case orchestrates the feature:

```text
## 3. Use Case Definition

**Name**: `{Verb}{Noun}UseCase`

**Responsibility**: [one sentence - what it orchestrates]

**Request DTO**:
```python
@dataclass(frozen=True)
class {Name}Request:
    field: type
```

**Result DTO**:
```python
@dataclass(frozen=True)
class {Name}Result:
    field: type
```

**Application Exceptions**:
- `{Feature}Error(code="...", message="...")`
  - Raised when: ...

**Orchestration Steps**:
1. Load [entity] via [repository port]
2. Validate [precondition]
3. Call [domain method]
4. Persist via [repository port]
5. Return [Result DTO]
```

---

## Phase 4: Ports Required

Identify external capabilities needed:

```text
## 4. Ports Required

**Repository Ports**:
- `IInvoiceRepository.get_by_id(id) -> Invoice`
- `IInvoiceRepository.save(invoice) -> None`

**Service Ports** (external APIs, providers):
- `IOCRProvider.analyze(document) -> AnalysisResult`

**Query Ports** (read-only access):
- ...

**Port Location**: `application/{module}/ports.py` or `domain/ports.py`
```

---

## Phase 5: Infrastructure Adapters

Plan implementations for ports:

```text
## 5. Infrastructure Adapters

| Port | Adapter | Location |
|------|---------|----------|
| `IOCRProvider` | `GoogleVisionAdapter` | `providers/infrastructure/ocr/` |
| `IInvoiceRepository` | `DjangoInvoiceRepository` | `providers/infrastructure/repositories/` |

**New adapters needed**: [list]

**Existing adapters to reuse**: [list]
```

---

## Phase 6: Presentation Entry Points

How is this feature triggered?

```text
## 6. Presentation Entry Points

**API Endpoint** (if applicable):
- Method: POST
- Path: `/api/invoices/{id}/retry-analysis`
- Request body: [maps to Request DTO]
- Response: [maps from Result DTO]

**Management Command** (if applicable):
- Command: `python manage.py retry_invoice_analysis --invoice-id=X`

**Celery Task** (if applicable):
- Task: `retry_invoice_analysis_task`
- Triggered by: [event/schedule]

**Presentation rules**:
- Presentation calls use case only
- Maps HTTP/CLI input to Request DTO
- Maps Result DTO to HTTP/CLI response
- Maps Application Exceptions to HTTP status codes
```

---

## Phase 7: Composition/Wiring

Where are dependencies assembled?

```text
## 7. Composition / Wiring

**Container registration**:
```python
container.register(IOCRProvider, GoogleVisionAdapter)
container.register(IInvoiceRepository, DjangoInvoiceRepository)
container.register(RetryInvoiceAnalysisUseCase)
```

**Wiring rule**: Infrastructure is injected into application, never imported directly.
```

---

## Phase 8: Pre-Implementation Checklist

Confirm before coding:

```text
## 8. Pre-Implementation Checklist

- [ ] Domain concept identified (new or existing)
- [ ] Domain logic stays in domain (not in use case or view)
- [ ] Use case has single responsibility
- [ ] Request/Result DTOs are frozen dataclasses with primitives
- [ ] All external dependencies are behind ports
- [ ] Ports defined in application or domain layer
- [ ] Infrastructure adapters implement ports
- [ ] Presentation only calls use case (no domain/infrastructure imports)
- [ ] Composition root wires dependencies
- [ ] Error handling: domain errors → application exceptions → HTTP responses
```

---

## Phase 9: File Manifest

List all files to create or modify:

```text
## 9. Files to Create/Modify

**Domain** (`domain/`):
- [ ] `domain/{module}/entities.py` - [new/modify]

**Application** (`application/`):
- [ ] `application/{module}/dto.py` - Request/Result DTOs
- [ ] `application/{module}/ports.py` - Port protocols
- [ ] `application/{module}/exceptions.py` - Application exceptions
- [ ] `application/{module}/usecases/{feature}.py` - Use case

**Infrastructure** (`providers/infrastructure/`):
- [ ] `providers/infrastructure/{adapter}.py` - Adapter implementation

**Presentation**:
- [ ] `{app}/views.py` - API endpoint
- [ ] `{app}/management/commands/{cmd}.py` - CLI command (if needed)

**Wiring**:
- [ ] `providers/container.py` - Dependency registration

**Tests**:
- [ ] `tests/unit/domain/test_{concept}.py`
- [ ] `tests/unit/application/test_{usecase}.py`
- [ ] `tests/integration/test_{feature}.py`
```

---

## Ready for Implementation?

This design is ready when:
1. All checklist items are confirmed
2. No boundary violations in the plan
3. All ports and DTOs are specified
4. File manifest is complete

Proceed with `/ca-critique` after implementation to verify compliance.

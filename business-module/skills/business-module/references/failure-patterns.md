# Failure Patterns (Anti-Patterns + Fixes)

These are common ways clean-architecture modules decay. Treat them as lint rules for humans and LLMs.

---

## 1) Infrastructure Leaks Into the Module

### Symptom

Application or domain imports anything from `infrastructure/`.

```python
# modules/foo/application/use_cases.py
from infrastructure.table_storage.adapters import DjangoTableAdapter  # ❌
```

### Why it's bad

You've inverted the dependency rule. The module is no longer infrastructure-agnostic, testing gets harder, and refactors become coupled to frameworks.

### Fix

Move the dependency behind a port, inject it.

```python
# modules/foo/application/ports.py
class StoragePort(Protocol):
    def save(self, entity: Entity) -> None: ...
```

Then wire `DjangoTableAdapter` in DI, not in module code.

---

## 2) "Smart" Adapters That Contain Business Rules

### Symptom

Adapter methods do inference, validation, policy decisions, or domain computations.

```python
class PostgresAdapter(StoragePort):
    def save(self, entity: Entity) -> None:
        entity.total = entity.qty * entity.unit_price  # ❌ business logic
        ...
```

### Why it's bad

Adapters should translate between your world and external systems. If they encode meaning, you can't swap storage without changing business behavior.

### Fix

Compute in domain/application before persistence; adapters stay mechanical.

---

## 3) Ports That Encode Policy ("Decision Ports")

### Symptom

Ports expose methods that answer "what should we do?" rather than "do X".

```python
class PricingPort(Protocol):
    def choose_discount(self, customer: Customer) -> Discount: ...  # ❌
```

### Why it's bad

You've outsourced core logic to infrastructure (or to whatever implements the port). That's backwards: ports are capabilities, not brains.

### Fix

Put policy in a use case or domain service; ports provide needed data/actions.

```python
class CustomerRepoPort(Protocol):
    def get_customer(self, id: CustomerId) -> Customer: ...
```

---

## 4) Facade Becomes a God Object

### Symptom

The facade starts containing the actual business logic "because it's the public API".

```python
class ModuleManager:
    def create(self, name: str) -> EntityInfo:
        if name in RESERVED:  # ❌ domain rule here
            raise ValueError(...)
        ...
```

### Why it's bad

You get duplicated rules, inconsistent behavior between call paths, and the facade becomes untestable glue + logic blob.

### Fix

Facade delegates to use cases. At most it does input shaping and orchestration.

---

## 5) "Convenient" Manual Instantiation Everywhere

### Symptom

Code creates adapters or dependencies directly instead of using DI.

```python
class UseCases:
    def __init__(self):
        self.repo = DjangoRepo()  # ❌
```

### Why it's bad

You lose testability and end up with hidden global configuration and circular imports.

### Fix

Only DI wiring constructs adapters. Allowed exception: facade may create a default adapter for REPL/scripts if you explicitly allow it—*only* there.

---

## 6) Domain Depends on Serialization / Framework Types

### Symptom

Domain types depend on pandas, Django models, Pydantic models, ORM objects, HTTP responses.

```python
@dataclass(frozen=True)
class Table:
    df: pd.DataFrame  # ❌ domain now depends on pandas
```

### Why it's bad

Domain becomes coupled to representation. You've imported your plumbing into your meaning.

### Fix

Keep domain in primitive/value objects. Convert at boundaries (application/adapters).

---

## 7) "DTOs With Behavior" or "Entities As DTOs" Confusion

### Symptom A: DTOs start enforcing business invariants

```python
@dataclass(frozen=True)
class CreateUserDTO:
    email: str
    def __post_init__(self):
        assert "@" in self.email  # ❌ domain invariant in DTO
```

### Symptom B: Entities are passed across boundaries as DTOs

Adapters / APIs directly expose domain entities.

### Why it's bad

DTOs are boundary objects; entities are internal meaning. Mixing makes changes cascade.

### Fix

DTOs are dumb containers. Domain invariants live in domain objects. Use mapping.

---

## 8) Use Case Layer Turns Into "Service Soup"

### Symptom

A `use_cases.py` file becomes a pile of procedural functions with no cohesion; or a single `UseCases` class grows to thousands of lines.

### Why it's bad

You've recreated the monolith blob, just one directory deeper.

### Fix

Split use cases into:

* commands (mutations)
* queries (reads)
* orchestrators (composition)

And split by sub-domain when cohesive.

---

## 9) Cross-Module Imports That Skip Boundaries

### Symptom

Module A imports internals from Module B's domain/application rather than using B's public API or a shared port.

```python
from modules.table_manager.domain.entities import TableSchema  # ❌ from another module internals
```

### Why it's bad

You've coupled bounded contexts and made refactors extremely expensive.

### Fix

Consume only:

* `modules/<other>/__init__.py` exported API, or
* a port defined in the consuming module with an adapter implemented by the providing module.

---

## 10) Infrastructure-to-Infrastructure Calls

### Symptom

An adapter imports and calls another infrastructure adapter directly.

```python
from infrastructure.datahub.adapters import DataHubClient  # ❌ inside infrastructure/table_storage
```

### Why it's bad

Infrastructure becomes a tangled ball. Swapping one adapter now requires swapping many.

### Fix

If infra needs another capability, define a port and inject the dependency (yes, even inside infra).

---

## 11) Exceptions Are Generic or Leaky

### Symptom A: Raising generic exceptions in domain/application

```python
raise Exception("bad")  # ❌
```

### Symptom B: Raising framework exceptions across boundaries

```python
raise IntegrityError(...)  # ❌ leaking ORM exception outward
```

### Why it's bad

Callers can't reliably handle errors; boundaries aren't stable.

### Fix

Domain/application raise domain-specific exceptions. Adapters translate external exceptions into module exceptions.

---

## 12) Tests That Mix Concerns (Hybrid Tests)

### Symptom

A "unit" test hits a real database, or an "integration" test mocks half the world.

### Why it's bad

You get slow, flaky tests that don't tell you what broke.

### Fix

* Unit tests: domain + application with fake adapters
* Integration tests: real adapters + real external systems (DB, API), minimal mocking

---

## 13) "Just One Helper" That Smuggles in Global State

### Symptom

A helper reads environment variables, global settings, or module globals to decide behavior.

```python
DEFAULT_SCHEMA = os.getenv("SCHEMA")  # ❌ config leak
```

### Why it's bad

Hidden dependencies; behavior changes by environment without explicit wiring.

### Fix

Pass configuration via constructor/DI. Keep globals for constants only.

---

## 14) Ports Return Framework Objects

### Symptom

Ports return Django models, DB cursors, HTTP responses, pandas DataFrames.

```python
class RepoPort(Protocol):
    def get_user(self, id: str) -> UserModel: ...  # ❌
```

### Why it's bad

You've pushed representation across the boundary and welded your module to external types.

### Fix

Ports return domain entities or application DTOs (or primitives), not framework objects.

---

## 15) Premature Subpackages ("Taxonomy Fever")

### Symptom

Everything becomes a subpackage because it "looks clean".

### Why it's bad

Navigation cost explodes; cohesion falls; boundaries become arbitrary.

### Fix

Only subpackage when it could plausibly become its own module and has its own domain concepts. Otherwise keep it flat.

---

## 16) Module Boundary Drift via Shared "Utils"

### Symptom

A `shared/`, `utils/`, or `common/` directory appears containing business logic used by multiple modules.

```python
# shared/utils.py
def calculate_health_score(indicators: list[Indicator]) -> float: ...  # ❌ domain logic
def resolve_geography(name: str) -> Geography: ...  # ❌ domain logic
def normalize_dataset(df: DataFrame) -> DataFrame: ...  # ❌ business rule
```

### Why it's bad

You've created a shadow module with no clear ownership, no bounded context, and implicit coupling between every module that imports it. Refactoring becomes impossible because "shared" code has unknown dependents.

### Fix

Shared code must be one of:

1. **A dedicated module** — If it has domain concepts, make it a proper bounded context with facade, ports, and clear ownership
2. **Infrastructure helper** — Purely mechanical utilities (string formatting, date parsing) with zero domain terms
3. **Truly generic library** — Could be published as a standalone package; no project-specific concepts

**Test:** If the shared code contains domain terms (e.g., `Indicator`, `Geography`, `Dataset`), it's not a utility — it's a module boundary violation.

---

## "Stop Doing This" Quick Audit

If you see any of these, it's a failure pattern:

* `from infrastructure...` inside `modules/`
* `os.getenv`, `settings`, `connection`, `requests` inside domain/application
* adapters modifying domain rules
* ports with "choose/decide/infer/recommend" verbs
* facades containing business rules
* tests that can't tell you if you broke domain logic vs IO wiring

---

## Allowed Verbs by Layer

| Layer | Allowed Verbs |
|-------|---------------|
| Ports | save, get, list, delete, execute, fetch, store |
| Use Cases | create, update, delete, approve, reject, calculate, process |
| Domain | validate, enforce, derive, compute, check |

**Operational check:** Before writing a method, verify its verb fits the layer:
- Writing a port method with `infer`, `resolve`, `choose`, `recommend`, `detect`? **STOP.** That's application/domain logic.
- Writing a use case with `save`, `fetch`, `store`? **STOP.** Delegate to a port.
- Writing domain code with `get`, `list`, `execute`? **STOP.** That's infrastructure work.

If the verb doesn't fit, the code is in the wrong layer.

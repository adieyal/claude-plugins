# Domain Objects Catalog Template

**Purpose**: Document your project's domain objects for reference and architectural clarity.
**Organization**: Group by type (Entities, Value Objects, Services, etc.)

---

## How to Use This Template

1. Copy this template to your project's documentation
2. Fill in each section with your domain objects
3. Update as your domain evolves
4. Use for onboarding and architectural reviews

---

## Table of Contents
1. [Entities](#entities)
2. [Value Objects](#value-objects)
3. [Domain Services](#domain-services)
4. [Domain Events](#domain-events)
5. [Enumerations](#enumerations)
6. [Errors/Exceptions](#errorsexceptions)
7. [Protocols/Interfaces](#protocolsinterfaces)

---

## Entities

### **[EntityName]**
**Location**: `domain/business/{module}/entities.py`

**Responsibility**: [Describe the entity's role and responsibility]

**Key Responsibilities**:
- [List main responsibilities]

**State**:
- `field_name: type` - Description
- `field_name: type` - Description

**Key Methods**:
- `method_name()` - Description
- `method_name()` - Description

**Business Rules**:
- [List business rules/invariants]

---

## Value Objects

### **[ValueObjectName]**
**Location**: `domain/business/{module}/value_objects.py`

**Responsibility**: [Describe what this value object represents]

**State**:
- `field_name: type` - Description

**Characteristics**:
- Immutable (frozen=True)
- Value-based equality

**Example**:
```python
@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str = "USD"

    def __add__(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise CurrencyMismatchError()
        return Money(self.amount + other.amount, self.currency)
```

---

## Domain Services

### **[ServiceName]**
**Location**: `domain/business/{module}/services.py`

**Responsibility**: [Describe what logic this service encapsulates]

**Dependencies**:
- `dependency: Protocol` - Description

**Key Operations**:
- `operation()` - Description

**Used By**: [List use cases that use this service]

---

## Domain Events

### **[EventName]**
**Location**: `domain/events.py`

**Responsibility**: [Describe what state change this event represents]

**Payload**:
- `field_name: type` - Description

**Triggered When**: [Describe when this event is raised]

**Example**:
```python
@dataclass(frozen=True)
class OrderPlacedEvent:
    occurred_at: datetime
    order_id: int
    customer_id: int
    total_amount: Decimal
```

---

## Enumerations

### **[EnumName]**
**Location**: `domain/types.py`

**Values**:
- `VALUE_A = "value_a"` - Description
- `VALUE_B = "value_b"` - Description

**Example**:
```python
class OrderStatus(str, Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
```

---

## Errors/Exceptions

### Base Exception Hierarchy

```
DomainError (base)
├── EntityNotFoundError
├── ValidationError
├── BusinessRuleViolationError
└── [CustomDomainError]
```

### **[ExceptionName]**
**Location**: `domain/errors.py`
**Raised When**: [Describe when this exception is raised]

---

## Protocols/Interfaces

### Entity Protocols

#### **[EntityLike]**
**Location**: `domain/shared/protocols.py`

**Responsibility**: Protocol defining minimum contract for entity types.

**Key Attributes**:
- `pk: int`
- `attribute: type`

**Key Methods**:
- `method() -> ReturnType`

**Example**:
```python
@runtime_checkable
class OrderLike(Protocol):
    pk: int
    status: str
    total: Decimal
    created_at: datetime

    def can_cancel(self) -> bool: ...
    def get_items(self) -> list[Any]: ...
```

### Port Interfaces

#### **[RepositoryName]**
**Location**: `domain/shared/ports.py`

**Responsibility**: [Describe the repository's purpose]

**Operations**:
- `get_by_id(id: int) -> EntityLike`
- `save(entity: EntityLike) -> None`
- `delete(id: int) -> None`

---

## Summary Statistics

### Object Counts by Type

| Category | Count | Notes |
|----------|-------|-------|
| **Entities** | 0 | [Update count] |
| **Value Objects** | 0 | [Update count] |
| **Domain Services** | 0 | [Update count] |
| **Enumerations** | 0 | [Update count] |
| **Exceptions** | 0 | [Update count] |
| **Protocols** | 0 | [Update count] |
| **Ports** | 0 | [Update count] |

---

## Architectural Patterns

### Patterns in Use
- **Aggregate Root**: [List aggregate roots]
- **Entity**: [List entities with lifecycle]
- **Value Object**: [List immutable value types]
- **Domain Service**: [List cross-entity services]
- **Repository Pattern**: Via ports
- **Strangler Pattern**: [List legacy services being migrated]

### Good Practices ✅
- Pydantic/dataclass models for entities with validation
- Clear separation between components
- Immutability where appropriate
- Protocol-based interfaces

### Areas for Improvement ⚠️
- [Document any architectural violations]
- [Document migration plans]

---

## Navigation Guide

### By Responsibility

**Need to work with [domain concept]?**
→ `domain/business/{module}/entities.py`

**Need to [operation]?**
→ `domain/business/{module}/services.py`

**Need to handle errors?**
→ `domain/errors.py`

**Need entity protocols?**
→ `domain/shared/protocols.py`

**Need repository interfaces?**
→ `domain/shared/ports.py`

---

*Last Updated: [Date]*
*For architectural guidelines, see: `domain/standard.md`*

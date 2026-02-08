---
description: Evaluate Python code quality against strict standards
argument-hint: File paths, directories, or recent changes to evaluate
---

# Python Code Quality Evaluation

<task>
Evaluate the specified Python code against strict quality standards. Identify violations, provide file:line references, and suggest concrete fixes.
</task>

## Scope Identification

1. If arguments provided: evaluate those files/directories
2. If none: evaluate recent changes in the conversation

## Evaluation Criteria

Evaluate code against each criterion below. For each violation found, report:
- `[CATEGORY]` @ `file:line` -> issue description -> fix recommendation

### 1. Import Hygiene

**Rule**: Imports belong at module top. Inline imports are a code smell.

- Flag all inline imports (imports inside functions/methods)
- Only acceptable exceptions: circular dependency prevention, optional heavy libraries
- If inline import found, require explicit justification or suggest refactor

```python
# BAD
def process():
    import json  # inline import
    return json.loads(data)

# GOOD
import json

def process():
    return json.loads(data)
```

### 2. Dynamic Attribute Access

**Rule**: Prefer direct attribute access for clarity and type safety.

- Flag `getattr`, `setattr`, `hasattr`, `delattr` usage
- Acceptable only when: truly dynamic keys from external input, plugin systems, testing mocks
- Suggest explicit attribute access or typed alternatives

```python
# BAD
value = getattr(obj, 'name', None)
if hasattr(obj, 'process'):
    obj.process()

# GOOD
value = obj.name if obj.name else None
obj.process()  # let it fail if missing
```

### 3. Error Handling

**Rule**: Fail fast. Never use bare excepts. Never swallow exceptions silently.

Flag:
- **Bare `except:`** - ALWAYS specify exception type
- **`except Exception:`** - Too broad; catch specific exceptions
- **Silent exception swallowing** - `except: pass` or logging without re-raising
- Defensive checks for impossible conditions
- Excessive validation of internal data
- `try/except` around simple operations that should just fail

```python
# BAD - bare except
try:
    result = process()
except:
    pass

# BAD - too broad
try:
    result = data['key']
except Exception:
    result = None

# BAD - silent swallowing
try:
    send_email()
except EmailError:
    pass

# GOOD - specific exception, explicit handling
try:
    result = data['key']
except KeyError:
    raise ConfigurationError(f"Required key missing from config") from None

# GOOD - re-raise after logging
try:
    process()
except ValueError as e:
    logger.error(f"Processing failed: {e}")
    raise

# GOOD - intentional fallback (cache is optional)
try:
    value = cache.get(key)
except CacheUnavailable:
    value = fetch_from_db(key)

# BEST - fail fast, no try/except needed
result = data['key']
```

**Acceptable silent handling** (requires justification):
- Optional features (e.g., cache miss is not an error)
- Cleanup in `finally` blocks
- Best-effort operations where failure is truly acceptable

### 4. Code Simplicity

**Rule**: Avoid esoteric Python constructs. Simple beats clever.

Flag:
- Metaclasses (unless building frameworks)
- Descriptors (prefer @property)
- `__slots__` (premature optimization)
- Complex decorators that obscure logic
- Overuse of `__getattr__`, `__getattribute__`
- Walrus operator `:=` in complex expressions
- Nested comprehensions (prefer explicit loops)
- `exec`, `eval`, `compile`
- **Raw strings for control flow** - Use enums for state, status, mode, type values

```python
# BAD - walrus in complex expression
result = [y for x in data if (y := process(x)) > threshold]

# GOOD
results = []
for x in data:
    y = process(x)
    if y > threshold:
        results.append(y)

# BAD - strings for control flow
def process(status: str) -> None:
    if status == "pending":
        handle_pending()
    elif status == "active":
        handle_active()

task.status = "pending"

# GOOD - enums for control flow
class Status(Enum):
    PENDING = auto()
    ACTIVE = auto()

def process(status: Status) -> None:
    if status == Status.PENDING:
        handle_pending()
    elif status == Status.ACTIVE:
        handle_active()

task.status = Status.PENDING
```

### 5. Assertions in Production

**Rule**: Asserts are for tests, not production code.

- Flag `assert` statements outside test files
- Assertions can be disabled with `-O` flag
- Suggest explicit validation with proper exceptions

```python
# BAD (production code)
assert user_id is not None, "user_id required"

# GOOD
if user_id is None:
    raise ValueError("user_id required")
```

### 6. Fail-Fast Principle

**Rule**: Validate at boundaries, fail immediately on invalid state.

Flag:
- Functions that return `None` or default values on error instead of raising
- Silent fallbacks that hide bugs
- Code that continues after detecting invalid state

```python
# BAD
def get_user(user_id):
    if not user_id:
        return None  # hides caller bug

# GOOD
def get_user(user_id):
    if not user_id:
        raise ValueError("user_id required")
```

### 7. Composition Over Inheritance

**Rule**: Prefer composition. Avoid inheritance hierarchies. Explicit Protocol implementation.

Flag:
- Inheritance deeper than 2 levels
- Abstract base classes (prefer Protocol)
- Classes that exist only to be inherited
- `super()` chains
- Mixins (composition is clearer)
- **Implicit Protocol implementation** - Classes should explicitly inherit from Protocol

```python
# BAD
class Animal(ABC):
    @abstractmethod
    def speak(self): pass

class Dog(Animal):
    def speak(self): return "bark"

# BAD - implicit protocol implementation
class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog:  # implicitly implements Speaker
    def speak(self) -> str:
        return "bark"

# GOOD - explicit protocol implementation
class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog(Speaker):  # explicitly implements Speaker
    def speak(self) -> str:
        return "bark"
```

Explicit Protocol inheritance:
- Provides documentation of intent
- Enables IDE support and type checking at class definition
- Catches missing methods immediately, not at usage

### 8. Single Responsibility

**Rule**: One module/class/function = one purpose.

Flag:
- Functions longer than ~50 lines
- Classes with many unrelated methods
- Modules mixing unrelated concerns
- Functions that do multiple distinct operations

### 9. God Objects/Modules

**Rule**: No monolithic structures.

Flag:
- Modules > 500 lines (suggest splitting)
- Classes > 300 lines
- Classes with > 10 public methods
- Modules that import from many unrelated areas
- "Utils" modules that grow unbounded

### 10. Package Structure

**Rule**: Logical organization by domain/feature, not by type.

Flag:
- Flat structures with many unrelated modules
- Type-based organization (`models/`, `utils/`, `helpers/`)
- Circular imports between packages
- Deep nesting without clear benefit
- `__init__.py` that does heavy work

Prefer:
```
feature/
  domain.py      # entities, value objects
  service.py     # business logic
  repository.py  # data access
```

Over:
```
models/
  user.py
  order.py
utils/
  user_utils.py
  order_utils.py
```

### 11. Infrastructure Layer Modularity

**Rule**: Infrastructure components should be modular and decoupled from each other via interfaces.

The infrastructure layer is not homogeneous. Each infrastructure component (database, cache, email, queue, etc.) should:
- Be independently replaceable
- Use ports/interfaces when depending on other infrastructure services
- Not directly import concrete implementations from other infrastructure modules

Flag:
- Infrastructure service directly importing another infrastructure service
- Tight coupling between infrastructure components
- Infrastructure modules that assume specific implementations of other services

```python
# BAD - infrastructure coupling
# infrastructure/notification_service.py
from infrastructure.email_client import SmtpEmailClient
from infrastructure.user_repository import PostgresUserRepository

class NotificationService:
    def __init__(self):
        self.email = SmtpEmailClient()  # direct dependency
        self.users = PostgresUserRepository()  # direct dependency

# GOOD - infrastructure uses ports
# infrastructure/notification_service.py
from domain.ports import EmailPort, UserRepositoryPort

class NotificationService:
    def __init__(
        self,
        email: EmailPort,
        users: UserRepositoryPort,
    ) -> None:
        self.email = email
        self.users = users
```

This ensures:
- Infrastructure components can be tested in isolation
- Implementations can be swapped without cascading changes
- Clear boundaries between infrastructure concerns

### 12. Type Annotations

**Rule**: All code must be fully typed. No `Any` escape hatches. No suppression comments.

Flag:
- Functions without return type annotations
- Parameters without type annotations
- Variables where type cannot be inferred
- Use of `Any` (require specific types)
- Use of `object` as a catch-all
- Missing generic type parameters (e.g., `list` instead of `list[str]`)
- **`# type: ignore`** - Fix the underlying type issue instead of suppressing

```python
# BAD
def process(data):
    return data['key']

def fetch(url) -> Any:
    ...

items: list = []

# GOOD
def process(data: UserData) -> str:
    return data['key']

def fetch(url: str) -> Response:
    ...

items: list[Item] = []
```

### 13. Data Structures

**Rule**: Prefer dataclasses over TypedDict. Structured data deserves proper types.

Flag:
- `TypedDict` usage (prefer dataclass)
- Plain dicts for structured data
- Tuples for multi-field data (use dataclass or NamedTuple)

```python
# BAD
class UserData(TypedDict):
    name: str
    email: str

user: dict[str, str] = {"name": "alice", "email": "a@b.com"}

# GOOD
@dataclass
class User:
    name: str
    email: str

user = User(name="alice", email="a@b.com")
```

TypedDict acceptable only for: JSON schemas, external API contracts where dict structure is fixed.

### 14. Testing Standards

**Rule**: Tests verify behavior, not implementation details. Prefer DI over patching.

Flag:
- **Log assertion in tests** - Don't test that something was logged; test observable behavior
- **`@patch` / `patch.object`** - Prefer dependency injection with mock implementations
- Mocking internal implementation details
- Tests that break when refactoring without behavior change
- Testing private methods directly

```python
# BAD - testing logs
def test_process_logs_error(caplog):
    process(invalid_data)
    assert "Error processing" in caplog.text

# BAD - patching
@patch("myapp.service.repository")
def test_create_user(mock_repo):
    create_user(data)
    mock_repo.save.assert_called_once()

# BAD - testing internal calls
def test_save_user(mock_db):
    save_user(user)
    mock_db.execute.assert_called_with("INSERT...")

# GOOD - dependency injection with mock
def test_create_user():
    mock_repo = MockUserRepository()
    service = UserService(repository=mock_repo)
    service.create_user(data)
    assert mock_repo.saved_users == [expected_user]

# GOOD - test observable behavior
def test_process_raises_on_invalid():
    with pytest.raises(ValidationError):
        process(invalid_data)

# GOOD - test actual outcome
def test_save_user():
    save_user(user)
    assert get_user(user.id) == user
```

**When patching is acceptable**:
- Third-party libraries that don't support DI
- Time/date functions (`datetime.now`, `time.time`)
- Environment variables

## Output Format

```
## Python Quality Report

### Summary
- Files evaluated: X
- Total violations: Y
- Critical: Z

### Violations by Category

#### Import Hygiene (X violations)
- [IMPORT] @ path/file.py:42 -> Inline import of `json` -> Move to module top

#### Dynamic Attribute Access (X violations)
- [DYNAMIC] @ path/file.py:87 -> `getattr(obj, 'name')` -> Use `obj.name` directly

#### Type Annotations (X violations)
- [TYPES] @ path/file.py:15 -> Function `process` missing return type -> Add `-> Result`
- [TYPES] @ path/file.py:23 -> Parameter `data` has type `Any` -> Use specific type

#### Data Structures (X violations)
- [DATA] @ path/file.py:31 -> `TypedDict` usage -> Convert to dataclass

[... continue for each category ...]

### Critical Issues (Must Fix)
1. ...

### Recommendations
1. ...
```

## Execution

1. Read all specified files
2. Evaluate against each criterion
3. Provide specific file:line references
4. Suggest concrete fixes
5. Prioritize by severity

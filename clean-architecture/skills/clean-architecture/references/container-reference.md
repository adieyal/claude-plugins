# Dependency Injection Container System

## 5-Second Rationale

**Why DI?** Separates "what to do" (business logic) from "how to get dependencies" (wiring). Makes code testable, maintainable, and follows Clean Architecture. Services and use cases don't care about Django, databases, or infrastructure—they just declare what they need.

---

## Quickstart

### Getting a Use Case in a View

```python
from myapp.containers import container
from myapp.application.orders.usecases import ProcessOrder

def my_view(request: HttpRequest, order_id: int):
    # Get use case from DI container
    use_case = container.get(ProcessOrder)

    # Execute use case
    result = use_case.execute(ProcessOrderRequest(order_id=order_id))

    return JsonResponse({"status": "success"})
```

### Getting a Repository or Service

```python
from myapp.containers import container
from myapp.providers.infrastructure.repositories import DjangoOrderRepository

def another_view(request: HttpRequest):
    # Get repository directly from container
    order_repo = container.get(DjangoOrderRepository)
    order = order_repo.get_by_id(123)

    return JsonResponse({"order_id": order.id})
```

### The Container Provides Everything

The `container` (defined in your `containers.py`) is configured with all your:
- **Repositories**: Data access (e.g., `DjangoOrderRepository`)
- **Services**: Domain logic (e.g., `OrderProcessingService`)
- **Use Cases**: Application workflows (e.g., `ProcessOrder`)

Just call `container.get(YourClass)` and the container handles the rest—including injecting dependencies automatically.

---

## Overview

The dependency injection system follows Clean Architecture principles and uses the `injector` library to manage service dependencies. It provides:

- **Request-scoped dependencies**: Services are resolved per HTTP request with proper cleanup
- **Interface-based design**: Services depend on abstractions, not concrete implementations
- **Automatic dependency resolution**: Dependencies are automatically wired by the container
- **Testability**: Easy to mock dependencies for unit testing

## Process Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Auth as auth_middleware
    participant DI as dependency_injection_middleware
    participant View
    participant Container
    participant UseCase

    Client->>Auth: HTTP Request
    Note over Auth: Load user, tenant,<br/>context from session/DB

    Auth->>DI: Request with lazy properties
    Note over DI: set_current_tenant()<br/>stores in ContextVar

    DI->>View: Request ready

    View->>Container: container.get(ProcessOrder)
    Note over Container: Resolve dependencies:<br/>• DjangoOrderRepository (singleton)<br/>• OrderValidator (new)<br/>• NotificationService<br/>• IPaymentGateway (singleton)
    Container-->>View: Fully-constructed use case

    View->>UseCase: execute(request_dto)
    Note over UseCase: Business logic with<br/>injected dependencies
    UseCase-->>View: Result DTO

    View-->>DI: Response
    Note over DI: reset_current_tenant(token)<br/>clears ContextVar
    DI-->>Client: HTTP Response
```

---

## Architecture Components

### 1. Container Definition (`containers.py`)

The container is built using the `injector` library and organized into modules:

```python
from injector import Injector, Module, provider, singleton

class RepositoryModule(Module):
    @singleton
    @provider
    def provide_order_repository(self) -> DjangoOrderRepository:
        return DjangoOrderRepository()

class ServiceModule(Module):
    @provider
    def provide_order_processing_service(
        self,
        current_tenant: CurrentTenantAnnotated,
    ) -> OrderProcessingService:
        return OrderProcessingService(tenant=current_tenant)

class UseCaseModule(Module):
    @provider
    def provide_process_order(
        self,
        order_repo: DjangoOrderRepository,
        validator: OrderValidator,
        notification_service: NotificationService,
        payment_gateway: IPaymentGateway,
    ) -> ProcessOrder:
        return ProcessOrder(
            order_repo=order_repo,
            validator=validator,
            notification_service=notification_service,
            payment_gateway=payment_gateway,
        )

# Build the container
container = Injector([
    RepositoryModule(),
    RequestContextModule(),
    ServiceModule(),
    UseCaseModule(),
])
```

**Key points:**
- `@singleton`: One instance shared across all requests (use for stateless repositories)
- `@provider`: New instance created each time (default, use for use cases)
- Dependencies are automatically injected via constructor parameters

### 2. Request-Scoped Context (`containers.py`)

The current tenant/context is stored in a `ContextVar` for thread-safe, request-scoped access:

```python
import contextvars

_current_tenant = contextvars.ContextVar[Optional[Tenant]](
    "current_tenant", default=None
)

def set_current_tenant(t: Optional[Tenant]):
    return _current_tenant.set(t)

def reset_current_tenant(token):
    _current_tenant.reset(token)

def get_current_tenant() -> Optional[Tenant]:
    return _current_tenant.get()
```

The `RequestContextModule` provides the current tenant to any service that needs it:

```python
class RequestContextModule(Module):
    @provider
    def provide_current_tenant(self) -> CurrentTenantAnnotated:
        return _current_tenant.get()
```

### 3. Middleware Integration (`middleware.py`)

The `dependency_injection_middleware` sets up the request context:

```python
@sync_and_async_middleware
def dependency_injection_middleware(get_response):
    def _attach(request: HttpRequest) -> None:
        # Set current tenant in ContextVar
        tenant = getattr(request, "tenant", None)
        request._di_token = set_current_tenant(tenant)

    def _cleanup(request: HttpRequest) -> None:
        token = getattr(request, "_di_token", None)
        if token is not None:
            reset_current_tenant(token)
            request._di_token = None

    # ... sync/async handling
```

**Key points:**
- Middleware runs after authentication middleware which loads tenant data
- `set_current_tenant()` stores tenant in a ContextVar (thread-safe)
- Cleanup ensures the ContextVar is cleared after the request

### 4. Request Type (optional extension)

You can extend Django's `HttpRequest` with additional attributes:

```python
class AppRequest(HttpRequest):
    tenant: Optional[Tenant]
    app_user: Optional[AppUser]
    _di_token: Any  # Cleanup token for ContextVar
    # ... other attributes
```

---

## How It Works

### Request Lifecycle

1. **Request arrives**: Django creates an `HttpRequest` object
2. **Authentication/context middleware**:
   - Loads `tenant`, `user`, etc. from session/DB
   - Attaches them to the request as lazy properties
3. **Dependency injection middleware** (`dependency_injection_middleware`):
   - Reads `request.tenant` (lazy-loaded)
   - Calls `set_current_tenant(tenant)` → stores in ContextVar
   - Stores cleanup token on `request._di_token`
4. **View execution**:
   - View calls `container.get(UseCaseClass)` to get dependencies
   - Container resolves all dependencies automatically
   - Any service needing `CurrentTenantAnnotated` gets it from ContextVar
5. **Cleanup**: Middleware calls `reset_current_tenant(token)` to clear ContextVar

### Getting Services from the Container

In views, get services directly from the container using `container.get()`:

```python
from myapp.containers import container
from myapp.application.orders.usecases import ProcessOrder

@csrf_exempt
@require_http_methods(["POST"])
def process_order(request: HttpRequest, order_id: int):
    # Get use case from DI container
    use_case = container.get(ProcessOrder)

    # Execute with request DTO
    request_dto = ProcessOrderRequest(order_id=int(order_id))
    result = use_case.execute(request_dto)

    return JsonResponse({
        "status": result.status,
        "message": result.message,
        "order_id": result.order_id,
    }, status=202)
```

### Provider Scopes

- **`@singleton`**: One instance shared across all requests (e.g., repositories)
- **`@provider` (default)**: New instance created each time (e.g., use cases)
- **Request-scoped**: Via ContextVar (e.g., `CurrentTenant`)

## Service Registry (Legacy Bridge)

If migrating from an existing service pattern, you can provide backward compatibility:

```python
class ServiceRegistry:
    def __init__(self, tenant: Tenant | None = None):
        self.tenant = tenant

    @property
    def order_service(self) -> OrderService:
        return self._get_authenticated_service("order_service", SyncOrderService)
```

The middleware attaches this to requests for legacy code compatibility:

```python
def _attach(request: HttpRequest):
    # Legacy bridge (keep existing service_registry for backward compatibility)
    request.service_registry = _get_registry(request)
```

## Use Case Pattern

Use cases follow dependency injection patterns with constructor injection:

```python
class ProcessOrder:
    def __init__(
        self,
        *,
        order_repo: IOrderRepository,
        payment_gateway: IPaymentGateway,
        notification_service: INotificationService | None = None,
    ):
        self._order_repo = order_repo
        self._payment_gateway = payment_gateway
        self._notification_service = notification_service or NoOpNotificationService()
```

## Benefits

### 1. **Testability**
Services can be easily mocked for unit testing:

```python
def test_process_order():
    mock_repo = Mock(spec=IOrderRepository)
    mock_payment = Mock(spec=IPaymentGateway)

    use_case = ProcessOrder(
        order_repo=mock_repo,
        payment_gateway=mock_payment
    )
    # Test the use case with mocked dependencies
```

### 2. **Separation of Concerns**
- Views focus on HTTP concerns (parsing requests, formatting responses)
- Use cases contain business logic
- Repositories handle data access
- Services handle external integrations

### 3. **Request Scoping**
Each HTTP request gets its own set of dependencies, ensuring proper isolation between requests.

### 4. **Interface-Based Design**
Services depend on interfaces (`IInvoiceRepository`) rather than concrete implementations, making the system more flexible and testable.

## Configuration

The dependency injection system is configured in Django settings through middleware:

```python
MIDDLEWARE = [
    'myapp.middleware.auth_middleware',
    'myapp.middleware.dependency_injection_middleware',
    # ... other middleware
]
```

## Best Practices

### 1. **Use Constructor Injection in Use Cases**
Always declare dependencies in the constructor, never hard-code them:

```python
# Good ✓
class MyUseCase:
    def __init__(self, *, repo: IRepository):
        self._repo = repo

# Bad ✗
class MyUseCase:
    def __init__(self):
        self._repo = DjangoRepository()  # Hard-coded dependency!
```

### 2. **Depend on Interfaces (Protocols)**
Use interface/protocol types in constructor parameters, not concrete implementations:

```python
# Good ✓
def __init__(self, *, order_repo: IOrderRepository):
    ...

# Bad ✗
def __init__(self, *, order_repo: DjangoOrderRepository):
    ...
```

This makes testing easier and follows the Dependency Inversion Principle.

### 3. **Get Services from Container in Views**
Use `container.get()` to retrieve services in views:

```python
# Good ✓
from myapp.containers import container

def my_view(request: HttpRequest):
    use_case = container.get(MyUseCase)
    result = use_case.execute(...)
    return JsonResponse(result)

# Bad ✗ - Don't instantiate directly
def my_view(request: HttpRequest):
    use_case = MyUseCase(repo=DjangoRepository(), ...)  # Manual wiring!
```

### 4. **Register New Services in Container Modules**
When creating new services, add provider methods to the appropriate module:

```python
class UseCaseModule(Module):
    @provider
    def provide_my_new_use_case(
        self,
        order_repo: DjangoOrderRepository,
        some_service: SomeService,
    ) -> MyNewUseCase:
        return MyNewUseCase(
            order_repo=order_repo,
            some_service=some_service,
        )
```

### 5. **Use Keyword-Only Arguments**
Use `*` in constructors to enforce keyword arguments (makes code more readable):

```python
# Good ✓
def __init__(self, *, repo: IRepository, service: IService):
    ...

# Usage: MyUseCase(repo=repo, service=service)
```

## Migration from Service Registry

When migrating from the legacy `ServiceRegistry` pattern to dependency injection:

### Step 1: Identify Dependencies
List all services used in your view or use case:

```python
# Old pattern - using service_registry
def my_view(request: HttpRequest):
    order_service = request.service_registry.order_service
    inventory_repo = request.service_registry.inventory_repository
    # ... use services
```

### Step 2: Create or Update Use Case
Move business logic to a use case with constructor injection:

```python
# New pattern - use case with constructor injection
class MyUseCase:
    def __init__(
        self,
        *,
        order_service: IOrderService,
        inventory_repo: IInventoryRepository,
    ):
        self._order_service = order_service
        self._inventory_repo = inventory_repo

    def execute(self, request: MyRequest) -> MyResponse:
        # Business logic here
        ...
```

### Step 3: Register Use Case in Container
Add a provider method in the appropriate module:

```python
class UseCaseModule(Module):
    @provider
    def provide_my_use_case(
        self,
        order_service: OrderService,
        inventory_repo: DjangoInventoryRepository,
    ) -> MyUseCase:
        return MyUseCase(
            order_service=order_service,
            inventory_repo=inventory_repo,
        )
```

### Step 4: Update View
Get the use case from the container in your view:

```python
# New pattern - get from container
from myapp.containers import container

def my_view(request: HttpRequest):
    use_case = container.get(MyUseCase)
    result = use_case.execute(MyRequest(...))
    return JsonResponse(result.to_dict())
```

### Step 5: Remove Service Registry Calls
Delete all `request.service_registry.*` calls—they're no longer needed!

## Troubleshooting

### Common Issues

#### 1. **ImportError or Missing Service**
**Problem:** `container.get(MyService)` raises an error saying the service isn't registered.

**Solution:** Add a provider method for your service in the appropriate module:

```python
class ServiceModule(Module):
    @provider
    def provide_my_service(self) -> MyService:
        return MyService()
```

#### 2. **Circular Dependencies**
**Problem:** Two services depend on each other, causing an import or instantiation error.

**Solution:** Refactor to break the cycle:
- Create a shared interface or protocol
- Use lazy imports within provider methods
- Consider if one service should depend on a more primitive abstraction

#### 3. **Tenant/Context is None When Expected**
**Problem:** A service needs `CurrentTenantAnnotated` but receives `None`.

**Solution:** Ensure:
- The view has appropriate authentication/authorization decorators
- Authentication middleware runs before `dependency_injection_middleware`
- The user is authenticated and has access to the tenant

#### 4. **Wrong Provider Scope**
**Problem:** Service has state that leaks between requests, or is being recreated too often.

**Solution:**
- Use `@singleton` for stateless repositories and gateways
- Use `@provider` (default) for use cases and services with request-specific state
- Use `CurrentTenantAnnotated` via ContextVar for request-scoped data

### Debugging

To see what the container is doing, enable logging:

```python
import logging

# Enable injector debug logging
logging.getLogger('injector').setLevel(logging.DEBUG)
```

You can also inspect the container directly:

```python
from myapp.containers import container

# Get an instance and inspect its dependencies
use_case = container.get(ProcessOrder)
print(use_case._order_repo)  # Check what got injected
```

## Future Enhancements

- **Configuration-based providers**: Load provider configurations from settings
- **Lazy loading**: Load services only when needed
- **Health checks**: Monitor service availability
- **Metrics**: Track service usage and performance

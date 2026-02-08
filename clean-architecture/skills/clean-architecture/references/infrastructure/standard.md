# 📄 **Document 1: Infrastructure Layer Standard**

**Filename:** `infrastructure-layer-standard.md`
**Role:** *Normative specification. All rules MUST be followed unless explicitly exempted.*

---

# Infrastructure Layer Standard

**Version:** 1.1
**Status:** Binding Specification
**Last Updated:** 2026-01-09

## 1. Purpose

The infrastructure layer provides concrete implementations of technical capabilities required by the domain and application layers. It is responsible for:

* implementing repository interfaces (ports) defined by domain/application layers
* integrating with external services and APIs
* managing persistence (database, cache, file storage)
* handling messaging and events (Celery, queues)
* providing technical utilities (PDF processing, Excel generation)

The infrastructure layer MUST be completely replaceable without affecting business logic.

---

## 2. Responsibilities

The infrastructure layer **MUST**:

* Implement ports (interfaces) defined in domain/application layers
* Translate between domain entities and persistence models
* Handle all I/O operations (database, network, file system)
* Manage framework-specific concerns (Django ORM, Celery tasks)
* Provide adapter implementations for external services
* Isolate technical complexity from business logic
* Use dependency injection for all infrastructure dependencies

The infrastructure layer **MUST NOT**:

* Contain business logic or business rules
* Define business operations or workflows
* Bypass port interfaces to directly couple with domain/application
* Leak infrastructure details into domain or application layers
* Make business decisions based on technical concerns

---

## 3. Layer Organization

The infrastructure layer is organized by **technical concern** at the top level, with **domain-based** subdivision within technical areas.

### 3.1 Primary Structure

```
providers/
├── infrastructure/              # Internal technical implementations
│   ├── persistence/            # Data persistence layer
│   ├── messaging/              # Async messaging & events
│   ├── storage/                # File & object storage
│   ├── web/                    # HTTP infrastructure
│   └── utilities/              # Technical utilities
│
└── integrations/               # External third-party services
    ├── accounting/             # Accounting systems (Xero, MYOB, QB)
    ├── ocr/                    # OCR services (Textract, Analytics API)
    ├── llm/                    # LLM providers (OpenAI, Anthropic)
    ├── email/                  # Email providers (Gmail, SES)
    ├── hr/                     # HR systems (Deputy, Tanda)
    ├── pos/                    # POS systems (Square)
    └── payment/                # Payment processors (Stripe)
```

### 3.2 Infrastructure vs Integrations

| **Infrastructure** | **Integrations** |
|-------------------|------------------|
| Internal technical concerns | External third-party services |
| You control implementation | Adapters for external APIs |
| Django ORM, Celery, S3, Cache | Stripe, Xero, OpenAI, Textract |
| Stable interfaces | Adapter pattern required |

---

## 4. Persistence Layer

### 4.1 Structure

```
infrastructure/persistence/
├── django_orm/
│   ├── models.py                          # All Django models (Django requirement)
│   ├── migrations/                        # Database migrations
│   ├── repositories/                      # Repository implementations by domain
│   │   ├── invoices/
│   │   │   ├── django_invoice_repository.py
│   │   │   ├── invoice_mapper.py         # Entity ↔ Model translation
│   │   │   └── invoice_filters.py        # Query builders
│   │   ├── suppliers/
│   │   ├── purchases/
│   │   └── sales/
│   └── base.py                            # Base repository helpers
│
├── cache/
│   ├── redis_cache.py
│   └── django_cache.py
│
└── search/
    └── elasticsearch.py
```

### 4.2 Repository Implementation Rules

Repository implementations MUST:

* Implement port interfaces defined in domain/application layers
* Handle all database queries and persistence operations
* Use filters/query builders for complex queries
* Raise domain exceptions (not ORM exceptions)

Repository implementations MUST NOT:

* Contain business logic or validation
* Make business decisions

### 4.3 Protocol Satisfaction Pattern

Rather than using separate mapper classes, Django models MAY directly satisfy Protocol interfaces:

```python
# domain/shared/protocols.py
@runtime_checkable
class InvoiceLike(Protocol):
    pk: int
    invoiceNumber: str | None
    total: Any
    supplier: Any | None
    metadata: Any

    def save(self, update_fields: list[str] | None = None) -> None: ...
    def get_attachments(self) -> list[Any]: ...

# Django models automatically satisfy this protocol if they have matching attributes/methods
```

**When to use Protocol Satisfaction:**
* Django models already have the required attributes/methods
* No transformation logic needed between storage and domain
* Eager loading (select_related, prefetch_related) handles relationships

**When to use Mappers:**
* Domain entities differ significantly from storage models
* Complex transformation logic required
* Domain entities have behavior that ORM models shouldn't have

### 4.4 Mapper Rules (when used)

Mappers MUST:

* Be named `{Entity}Mapper` (e.g., `InvoiceMapper`)
* Provide bidirectional conversion: `to_entity()` and `to_model()`
* Handle all nested relationships and value objects
* Validate data completeness during conversion
* Raise meaningful errors for conversion failures

Mappers MUST NOT:

* Perform business logic
* Make decisions based on business rules
* Query the database
* Have side effects

### 4.5 Django Models Location

**IMPORTANT**: Django requires all models in a single location for migration discovery.

```
infrastructure/persistence/django_orm/
    models.py              # ALL Django models defined here
```

Rationale: Django's migration system scans specific locations. While repositories are organized by domain, models must remain centralized.

---

## 5. Messaging Layer

### 5.1 Structure

```
infrastructure/messaging/
├── celery/
│   ├── celery.py                          # Celery configuration
│   ├── serializers.py                     # Task serializers
│   └── tasks/                             # Organized by domain
│       ├── invoices/
│       │   ├── analysis_tasks.py
│       │   └── processing_tasks.py
│       └── suppliers/
│
└── event_bus/
    └── django_event_bus.py                # Domain event publishing
```

### 5.2 Task Implementation Rules

Celery tasks MUST:

* Be thin wrappers that delegate to use cases
* Accept primitive types or DTOs (serializable data)
* Use dependency injection for infrastructure dependencies
* Handle infrastructure errors (network, queue failures)
* Log task execution details

Celery tasks MUST NOT:

* Contain business logic
* Directly manipulate domain entities
* Make business decisions
* Bypass the application layer

### 5.3 Container-Based Task Pattern

Tasks SHOULD retrieve use cases from the DI container:

```python
from dataclasses import asdict
from celery import shared_task

@shared_task(queue="high_priority")
def task_retry_invoice_analysis(invoice_id: int) -> dict:
    """Retry invoice analysis via use case."""
    from main.containers import container

    # Get fully-configured use case from DI container
    use_case = container.get(RetryInvoiceAnalysis)

    # Execute with DTO
    request = RetryInvoiceAnalysisRequest(invoice_id=invoice_id)
    result = use_case.execute(request)

    # Return serializable result
    return asdict(result)
```

**Benefits:**
* Single source of dependency wiring
* Consistent configuration across sync/async execution
* Easy to test (mock container or use test container)

### 5.4 Manual Construction (Legacy)

For tasks not yet migrated to container-based pattern:

```python
@celery_app.task
def analyze_invoice_task(invoice_id: int) -> None:
    """Analyze invoice using OCR service."""
    # Manual infrastructure setup
    repository = DjangoInvoiceRepository()
    ocr_service = OCRServiceFactory.create()

    # Delegate to use case
    use_case = AnalyzeInvoiceUseCase(
        invoice_repo=repository,
        ocr_service=ocr_service,
    )

    request = AnalyzeInvoiceRequest(invoice_id=invoice_id)
    use_case.execute(request)
```

---

## 6. Storage Layer

### 6.1 Structure

```
infrastructure/storage/
├── local_storage.py
├── s3_storage.py
└── attachment_url_service.py
```

### 6.2 Storage Implementation Rules

Storage implementations MUST:

* Implement storage port interfaces
* Handle file upload/download/deletion
* Manage file metadata and URLs
* Handle storage-specific errors

Storage implementations MUST NOT:

* Make decisions about what to store
* Validate file contents for business rules
* Contain business logic

---

## 7. Integration Layer

### 7.1 Integration Module Structure

Every integration MUST follow this structure:

```
integrations/{category}/
├── ports.py                               # Interface definition
├── factory.py                             # Factory for creating adapters
├── {provider}_adapter.py                  # Concrete implementation
└── {provider}_types.py                    # Provider-specific types (optional)
```

### 7.2 Port Definition Rules

Integration ports MUST:

* Be defined as `Protocol` interfaces
* Use domain entities or DTOs in signatures (never provider-specific types)
* Document expected exceptions
* Remain stable even when providers change

Example:

```python
# integrations/ocr/ports.py
from typing import Protocol
from main.domain.invoices.entities import InvoiceData

class OCRPort(Protocol):
    """Interface for OCR services."""

    def extract_invoice_data(self, document: bytes) -> InvoiceData:
        """Extract structured data from invoice document.

        Args:
            document: Raw document bytes (PDF, image, etc.)

        Returns:
            Structured invoice data

        Raises:
            OCRServiceError: If extraction fails
            InvalidDocumentError: If document format unsupported
        """
        ...
```

### 7.3 Adapter Implementation Rules

Adapters MUST:

* Implement the port interface
* Translate between domain types and provider-specific types
* Handle provider-specific errors and translate to domain/application errors
* Isolate all provider-specific logic
* Use provider SDKs/libraries internally

Adapters MUST NOT:

* Leak provider-specific types to callers
* Contain business logic
* Make business decisions
* Bypass the port interface

### 7.4 Two-Layer Adapter Pattern

For external services, use two layers:

1. **Inner Class** - Direct API interaction with provider-specific exceptions
2. **Outer Adapter** - Exception mapping to application layer errors

```python
# Inner: Direct GitHub API interaction
@dataclass
class GithubIssueReporter:
    """Direct GitHub API reporter with provider-specific exceptions."""
    token: str
    base_url: str = "https://api.github.com"

    def create_issue(self, *, repo: str, payload: IssuePayload) -> IssueReport:
        response = self._session.post(url, json=body, headers=headers)
        if response.status_code not in (200, 201):
            self._handle_error(response)  # Raises GithubIssueError
        return IssueReport(url=data["html_url"], number=data["number"])

    def _handle_error(self, response: requests.Response) -> None:
        if status in (401, 403) and "bad credentials" in message.lower():
            raise GithubIssueAuthenticationError(message)
        if "rate limit" in message.lower():
            raise GithubIssueRateLimitError(message)
        raise GithubIssueUnexpectedError(f"GitHub API error: {message}")


# Outer: Exception mapping to application layer
@dataclass
class GithubIssueReporterAdapter(IssueReporter):
    """Adapter mapping GitHub exceptions to application errors."""
    github_reporter: GithubIssueReporter

    def create_issue(self, *, repo: str, payload: IssuePayload) -> IssueReport:
        try:
            return self.github_reporter.create_issue(repo=repo, payload=payload)
        except GithubIssueAuthenticationError as e:
            raise IssueAuthenticationError(str(e)) from e
        except GithubIssueRateLimitError as e:
            raise IssueRateLimitError(str(e)) from e
        except GithubIssueError as e:
            raise IssueReportingError(str(e)) from e
```

**Benefits:**
* Inner class is testable against mock HTTP
* Outer adapter provides clean exception contract
* Easy to swap providers (new inner class, same adapter pattern)

### 7.5 Factory Rules

Integration factories MUST:

* Provide a single method to create adapters: `create(provider: str) -> Port`
* Handle adapter configuration and initialization
* Support provider selection via string identifier
* Raise clear errors for unknown providers

Example:

```python
# integrations/ocr/factory.py
class OCRFactory:
    """Factory for creating OCR service adapters."""

    def create(self, provider: str) -> OCRPort:
        """Create OCR adapter for specified provider.

        Args:
            provider: One of 'textract', 'analytics_api', 'google_vision'

        Returns:
            Configured OCR adapter

        Raises:
            ValueError: If provider unknown
        """
        if provider == 'textract':
            return TextractAdapter(boto_client=self._create_boto_client())
        elif provider == 'analytics_api':
            return AnalyticsAPIAdapter(api_key=settings.ANALYTICS_API_KEY)
        elif provider == 'google_vision':
            return GoogleVisionAdapter(credentials=self._load_credentials())
        else:
            raise ValueError(f"Unknown OCR provider: {provider}")
```

---

## 8. Web Infrastructure

### 8.1 Structure

```
infrastructure/web/
├── middleware/
│   ├── authentication.py
│   └── dependency_injection.py
├── serializers/                           # API serializers by domain
│   ├── invoices/
│   └── suppliers/
└── validators/
    └── request_validators.py
```

### 8.2 Serializer Rules

Web serializers MUST:

* Transform DTOs to/from JSON or request/response formats
* Handle presentation-layer concerns only
* Validate input data structure (not business rules)
* Use DTOs from application layer

Web serializers MUST NOT:

* Contain business logic
* Make business decisions
* Directly access domain entities
* Perform complex transformations beyond data formatting

---

## 9. Utilities Layer

### 9.1 Structure

```
infrastructure/utilities/
├── pdf/
│   ├── pdf_cropper.py
│   └── pdf_merger.py
├── excel/
│   └── excel_gateway.py
└── rate_limiter.py
```

### 9.2 Utility Rules

Utilities MUST:

* Provide purely technical capabilities
* Have no knowledge of business domain
* Be reusable across domains
* Accept/return primitives or standard library types

Utilities MUST NOT:

* Contain business logic
* Make business decisions
* Access domain or application layers
* Assume specific business contexts

---

## 10. Naming Conventions

### 10.1 Repositories

```python
Django{Entity}Repository              # DjangoInvoiceRepository
{Entity}Mapper                         # InvoiceMapper
{Entity}Filters                        # InvoiceFilters
```

### 10.2 Integrations

```python
{Provider}{Category}Adapter            # XeroAccountingAdapter
{Provider}Client                       # TextractClient (internal helper)
{Category}Port                         # OCRPort, AccountingPort
{Category}Factory                      # OCRFactory, AccountingFactory
```

### 10.3 Services

```python
{Technical}Service                     # AttachmentURLService
{Technology}{Purpose}Service           # S3MetadataUploader
```

---

## 11. Dependency Injection

### 11.1 DI Container (`injector` library)

The codebase uses the `injector` library for dependency injection.

**Container Structure:**

```python
# containers.py
from injector import Injector, Module, provider, singleton

class ConfigurationModule(Module):
    """Environment configuration providers."""

    @singleton
    @provider
    def provide_github_token(self) -> str:
        return settings.GITHUB_TOKEN

    @singleton
    @provider
    def provide_s3_config(self) -> dict:
        return {
            "bucket_name": settings.AWS_STORAGE_BUCKET_NAME,
            "region_name": settings.AWS_S3_REGION_NAME,
        }


class RepositoryModule(Module):
    """Repository implementations."""

    @singleton
    @provider
    def provide_invoice_repository(self) -> IInvoiceRepository:
        return DjangoInvoiceRepository()

    @singleton
    @provider
    def provide_attachment_url_service(self, s3_config: dict) -> AttachmentURLService:
        return S3AttachmentURLService(s3_url_prefix=s3_config["url_prefix"])


class UseCaseModule(Module):
    """Use case providers with automatic dependency resolution."""

    @provider
    def provide_report_ocr_issue(
        self,
        issue_reporter: IssueReporter,
        config: ReportOCRIssueConfig,
        invoice_repo: InvoiceRepository,
    ) -> ReportOCRIssueUseCase:
        return ReportOCRIssueUseCase(
            reporter=issue_reporter,
            repo_cfg=config,
            invoice_repo=invoice_repo,
        )


def build_injector() -> Injector:
    return Injector([
        ConfigurationModule(),
        RepositoryModule(),
        UseCaseModule(),
    ])

container = build_injector()
```

### 11.2 Module Organization

| Module | Purpose |
|--------|---------|
| `ConfigurationModule` | Environment variables, settings |
| `RepositoryModule` | Repository implementations |
| `ServiceModule` | Domain services, adapters |
| `UseCaseModule` | Application use cases |

### 11.3 Provider Decorators

```python
@singleton  # Single instance for entire application
@provider   # Marks method as a dependency provider
def provide_invoice_repository(self) -> IInvoiceRepository:
    return DjangoInvoiceRepository()
```

**Use `@singleton` for:**
* Repositories (stateless, reusable)
* Configuration objects
* Service adapters with expensive initialization

**Avoid `@singleton` for:**
* Use cases (may have request-scoped state)
* Objects with mutable state

### 11.4 Constructor Injection (Fallback)

For classes not managed by the container:

```python
class DjangoInvoiceRepository:
    def __init__(self, *, mapper: InvoiceMapper | None = None):
        self._mapper = mapper or InvoiceMapper()
```

---

## 12. Error Handling

### 12.1 Translation Rules

Infrastructure implementations MUST:

* Catch framework/provider-specific exceptions
* Translate to domain or application exceptions
* Preserve error context and messages
* Log infrastructure-level errors

Example:

```python
# infrastructure/persistence/django_orm/repositories/invoices/django_invoice_repository.py
from django.core.exceptions import ObjectDoesNotExist
from main.domain.invoices.exceptions import InvoiceNotFoundError

class DjangoInvoiceRepository:
    def get_by_id(self, invoice_id: int) -> InvoiceEntity:
        try:
            model = InvoiceModel.objects.get(pk=invoice_id)
            return self._mapper.to_entity(model)
        except ObjectDoesNotExist:
            raise InvoiceNotFoundError(f"Invoice {invoice_id} not found")
```

### 12.2 Infrastructure Exceptions

Infrastructure MAY define its own exceptions for purely technical errors:

```python
# infrastructure/storage/exceptions.py
class StorageError(Exception):
    """Base exception for storage operations."""
    pass

class FileUploadError(StorageError):
    """Raised when file upload fails."""
    pass
```

---

## 13. Testing Infrastructure

### 13.1 Test Organization

```
tests/
├── unit/
│   └── main/
│       └── providers/
│           ├── infrastructure/
│           │   ├── persistence/
│           │   │   └── test_django_invoice_repository.py
│           │   └── storage/
│           └── integrations/
│               └── ocr/
│                   └── test_textract_adapter.py
│
└── integration/
    └── infrastructure/
        └── test_invoice_repository_integration.py
```

### 13.2 Test Rules

Infrastructure tests MUST:

* Test implementation behavior (not interface compliance)
* Use real infrastructure in integration tests
* Mock external services in unit tests
* Verify error handling and translation
* Test mapper bidirectional conversion

---

## 14. Migration from Current Structure

### 14.1 Issues to Address

Current codebase has:

* `providers/application/` - MUST move to `main/application/`
* Mixed organization (technical + domain) - MUST reorganize by technical concern
* Duplicate concepts (`infrastructure/storage/` + `integrations/storage/`) - MUST consolidate
* Missing port definitions in integrations - MUST add `ports.py`

### 14.2 Migration Steps

1. **Move misplaced application code**
   ```bash
   git mv providers/application/ main/application/
   ```

2. **Reorganize infrastructure by technical concern**
   ```bash
   # Create new structure
   mkdir -p infrastructure/persistence/django_orm/repositories
   mkdir -p infrastructure/messaging/celery/tasks
   mkdir -p infrastructure/utilities/{pdf,excel}

   # Move repositories
   git mv infrastructure/repositories/* infrastructure/persistence/django_orm/repositories/

   # Move utilities
   git mv infrastructure/pdftools/* infrastructure/utilities/pdf/
   git mv infrastructure/excel/* infrastructure/utilities/excel/
   ```

3. **Consolidate storage implementations**
   ```bash
   # Merge integrations/storage into infrastructure/storage
   # Keep only true external integrations in integrations/
   ```

4. **Add port definitions to integrations**
   ```bash
   # For each integration category, create ports.py
   touch integrations/ocr/ports.py
   touch integrations/accounting/ports.py
   touch integrations/llm/ports.py
   ```

---

## 15. Prohibited Patterns

These patterns are strictly forbidden:

#### ❌ Business logic in repositories

Repositories perform persistence only. Business rules belong in domain services.

#### ❌ Infrastructure directly called from domain

Domain must use ports. Infrastructure implements ports.

#### ❌ Adapters exposing provider-specific types

Adapters must translate to domain types at the boundary.

#### ❌ Celery tasks containing business logic

Tasks orchestrate use cases. Logic belongs in domain/application.

#### ❌ Django models imported in domain or application layers

Use Protocol interfaces (e.g., `InvoiceLike`) that Django models satisfy.

#### ❌ Hardcoded provider selection

Use factories with configuration-driven selection.

#### ❌ Infrastructure exceptions leaking to application layer

Map provider-specific exceptions to application exceptions in adapters.

#### ❌ Manual dependency construction in tasks

Use DI container for consistent dependency wiring.

---

## 16. Cross-References

This Standard is complemented by:

* **Domain Layer Standards** (`domain/standard.md`)
* **Application Layer Standards** (`application/standard.md`)
* **Infrastructure Patterns Guide** (`infrastructure/patterns.md`)
* **Container Reference** (`container-reference.md`)

---

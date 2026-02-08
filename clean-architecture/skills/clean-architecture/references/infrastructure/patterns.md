# 📄 **Document 2: Infrastructure Layer Patterns & Examples Guide**

**Filename:** `infrastructure-patterns.md`
**Role:** Examples, templates, design patterns. Not normative.

---

# Infrastructure Patterns & Examples Guide

**Version:** 1.0
**Status:** Informational
**Last Updated:** 2026-01-09

This guide elaborates on patterns that comply with the **Infrastructure Layer Standard**.
It shows how to implement repositories, adapters, DI configuration, and Celery tasks.

---

## 1. Repository Patterns

### 1.1 Basic Repository Implementation

```python
from main.domain.shared.ports import IInvoiceRepository
from main.domain.shared.protocols import InvoiceLike
from main.domain.business.invoice.errors import InvoiceNotFoundError

class DjangoInvoiceRepository(IInvoiceRepository):
    """Django ORM-backed invoice repository."""

    def get_by_id(self, invoice_id: int) -> InvoiceLike:
        """Fetch invoice by ID with eager-loaded relations."""
        try:
            invoice = Invoice.objects.select_related(
                "restaurant", "supplier"
            ).get(pk=invoice_id)
            return invoice  # Django model satisfies InvoiceLike protocol
        except Invoice.DoesNotExist as exc:
            raise InvoiceNotFoundError(f"Invoice {invoice_id} not found") from exc

    def save_metadata(self, invoice: InvoiceLike, store: InvoiceAnalysisStore) -> None:
        """Save analysis store to invoice metadata."""
        invoice.metadata = store.model_dump_for_invoice()
        invoice.save(update_fields=["metadata"])

    def list_by_restaurant(
        self, restaurant_id: int, unapproved_only: bool = False
    ) -> list[InvoiceLike]:
        """List invoices for a restaurant."""
        qs = Invoice.objects.filter(restaurant_id=restaurant_id)
        if unapproved_only:
            qs = qs.filter(approvedTimestamp__isnull=True)
        return list(qs.select_related("supplier"))
```

### 1.2 CQRS Repository Implementation

Separate repositories for queries and commands:

```python
class DjangoInvoiceQueryRepository(InvoiceQueryRepository):
    """Read-side repository for invoice queries."""

    def get_provider_usage_statistics(
        self, supplier_id: int, restaurant_id: int | None = None
    ) -> dict[str, dict[str, int]]:
        """Get OCR provider usage statistics."""
        qs = Invoice.objects.filter(supplier_id=supplier_id)
        if restaurant_id:
            qs = qs.filter(restaurant_id=restaurant_id)

        stats: dict[str, dict[str, int]] = {}
        for invoice in qs.only("metadata"):
            store = InvoiceAnalysisStore.from_metadata(invoice.metadata)
            for run in store.iter_runs():
                provider = run.provider
                if provider not in stats:
                    stats[provider] = {"total": 0, "accepted": 0}
                stats[provider]["total"] += 1
                if run.status == RunStatus.ACCEPTED:
                    stats[provider]["accepted"] += 1

        return stats


class DjangoInvoiceCommandRepository(InvoiceCommandRepository):
    """Write-side repository for invoice commands."""

    def delete_invoice(self, invoice_id: int) -> None:
        """Delete an invoice."""
        try:
            invoice = Invoice.objects.get(pk=invoice_id)
            invoice.delete()
        except Invoice.DoesNotExist:
            raise InvoiceNotFoundError(f"Invoice {invoice_id} not found")
```

### 1.3 Batch Query Repository

For dashboard/reporting use cases:

```python
class DjangoReanalyzeUsageQueryRepository(IReanalyzeUsageQueryRepository):
    """Repository for re-analyze usage dashboard queries."""

    def get_restaurants_with_reanalyze_enabled(self) -> list[tuple[int, str]]:
        """Get restaurants with re-analyze feature enabled."""
        return list(
            Restaurant.objects.filter(
                featureFlags__enableReanalyzeInvoice=True
            ).values_list("id", "name")
        )

    def iterate_invoices_with_analysis_runs(
        self,
        restaurant_ids: list[int],
        start_date: datetime | None = None,
        end_date: datetime | None = None,
    ) -> Iterator[InvoiceAnalysisData]:
        """Iterate over invoices with analysis runs efficiently."""
        qs = Invoice.objects.filter(
            restaurant_id__in=restaurant_ids,
            metadata__isnull=False,
        ).select_related("restaurant", "supplier")

        if start_date:
            qs = qs.filter(createdTimestamp__gte=start_date)
        if end_date:
            qs = qs.filter(createdTimestamp__lte=end_date)

        # Batch iteration for memory efficiency
        for invoice in qs.iterator(chunk_size=500):
            store = InvoiceAnalysisStore.from_metadata(invoice.metadata)
            if store.analysis_runs:
                yield InvoiceAnalysisData(
                    invoice_id=invoice.pk,
                    restaurant_id=invoice.restaurant_id,
                    restaurant_name=invoice.restaurant.name,
                    supplier_name=invoice.supplier.name if invoice.supplier else None,
                    runs=list(store.iter_runs()),
                )
```

---

## 2. Adapter Patterns

### 2.1 Simple Adapter (Wrapping Existing Service)

```python
class InvoiceAnalysisExecutorAdapter(IInvoiceAnalysisExecutor):
    """Adapter that wraps InvoiceAnalyzer to implement port interface."""

    def __init__(self, analyzer: Any):
        self._analyzer = analyzer

    def execute(
        self,
        invoice: InvoiceLike,
        attachment: Any,
        *,
        create_toast: bool,
        extract_line_items: bool,
        attach_supplier: bool,
    ) -> None:
        """Execute invoice analysis by delegating to wrapped analyzer."""
        self._analyzer.analyze_invoice(
            invoice,
            attachment,
            create_toast=create_toast,
            extract_line_items=extract_line_items,
            attach_supplier=attach_supplier,
        )
```

### 2.2 Two-Layer External Service Adapter

**Layer 1: Direct API Client**

```python
@dataclass
class GithubIssueReporter:
    """Direct GitHub API client with provider-specific exceptions."""
    token: str
    base_url: str = "https://api.github.com"
    timeout: float = 10.0
    _session: requests.Session | None = None

    @property
    def session(self) -> requests.Session:
        if self._session is None:
            self._session = requests.Session()
        return self._session

    def create_issue(self, *, repo: str, payload: IssuePayload) -> IssueReport:
        """Create GitHub issue."""
        url = f"{self.base_url}/repos/{repo}/issues"
        response = self.session.post(
            url,
            json={"title": payload.title, "body": payload.body, "labels": list(payload.labels)},
            headers={"Authorization": f"Bearer {self.token}"},
            timeout=self.timeout,
        )

        if response.status_code not in (200, 201):
            self._handle_error(response)

        data = response.json()
        return IssueReport(url=data["html_url"], number=data["number"])

    def _handle_error(self, response: requests.Response) -> None:
        message = response.json().get("message", "Unknown error")
        status = response.status_code

        if status in (401, 403) and "bad credentials" in message.lower():
            raise GithubIssueAuthenticationError(message)
        if status == 403 and "rate limit" in message.lower():
            raise GithubIssueRateLimitError(message)
        raise GithubIssueUnexpectedError(f"GitHub API error {status}: {message}")
```

**Layer 2: Exception Mapping Adapter**

```python
@dataclass
class GithubIssueReporterAdapter(IssueReporter):
    """Adapter mapping GitHub exceptions to application layer errors."""
    github_reporter: GithubIssueReporter

    def create_issue(self, *, repo: str, payload: IssuePayload) -> IssueReport:
        """Create issue with exception mapping."""
        try:
            return self.github_reporter.create_issue(repo=repo, payload=payload)
        except GithubIssueAuthenticationError as e:
            raise IssueAuthenticationError(str(e)) from e
        except GithubIssueRateLimitError as e:
            raise IssueRateLimitError(str(e)) from e
        except GithubIssueError as e:
            raise IssueReportingError(str(e)) from e
```

### 2.3 Storage Adapter

```python
@dataclass
class S3MetadataUploader(MetadataUploader):
    """Upload metadata to S3 storage."""
    bucket_name: str
    region_name: str | None = None

    def upload_invoice_metadata(self, invoice_id: int, metadata: dict) -> str:
        """Upload metadata JSON and return presigned URL."""
        try:
            s3_client = boto3.client("s3", region_name=self.region_name)
            key = f"ocr-issues/metadata/{invoice_id}/{uuid4()}.json"

            s3_client.put_object(
                Bucket=self.bucket_name,
                Key=key,
                Body=json.dumps(metadata, indent=2, default=str).encode("utf-8"),
                ContentType="application/json",
                ServerSideEncryption="AES256",
            )

            return s3_client.generate_presigned_url(
                "get_object",
                Params={"Bucket": self.bucket_name, "Key": key},
                ExpiresIn=604800,  # 7 days
            )
        except Exception as e:
            raise MetadataUploadError(f"Failed to upload to S3: {e}") from e


@dataclass
class S3AttachmentURLService(AttachmentURLService):
    """Generate URLs to S3-hosted attachments."""
    s3_url_prefix: str

    def invoice_first_attachment_url(self, invoice_id: int) -> str | None:
        """Get URL to first attachment."""
        path = (
            InvoiceAttachment.objects.filter(invoice_id=invoice_id)
            .order_by("id")
            .values_list("attachmentUrl", flat=True)
            .first()
        )
        if not path:
            return None

        prefix = self.s3_url_prefix.rstrip("/")
        return f"{prefix}/{path.lstrip('/')}" if prefix else path
```

---

## 3. DI Container Patterns

### 3.1 Configuration Module

```python
from injector import Module, provider, singleton
from django.conf import settings

class ConfigurationModule(Module):
    """Provide configuration from environment."""

    @singleton
    @provider
    def provide_ocr_issue_config(self) -> ReportOCRIssueConfig:
        return ReportOCRIssueConfig(
            repo=settings.GITHUB_DEFAULT_REPO,
            default_labels=tuple(settings.DEFAULT_INVOICE_ISSUE_LABELS),
        )

    @singleton
    @provider
    def provide_github_token(self) -> str:
        return settings.GITHUB_TOKEN

    @singleton
    @provider
    def provide_s3_config(self) -> dict:
        return {
            "bucket_name": getattr(settings, "AWS_STORAGE_BUCKET_NAME", None),
            "region_name": getattr(settings, "AWS_S3_REGION_NAME", None),
            "url_prefix": getattr(settings, "S3_ATTACHMENT_URL_PREFIX", ""),
        }
```

### 3.2 Repository Module

```python
class RepositoryModule(Module):
    """Provide repository implementations."""

    @singleton
    @provider
    def provide_invoice_repository(self) -> IInvoiceRepository:
        return DjangoInvoiceRepository()

    @singleton
    @provider
    def provide_feature_flag_repository(self) -> IRestaurantFeatureFlagRepository:
        return DjangoRestaurantFeatureFlagRepository()

    @singleton
    @provider
    def provide_attachment_url_service(self, s3_config: dict) -> AttachmentURLService:
        return S3AttachmentURLService(s3_url_prefix=s3_config["url_prefix"])

    @singleton
    @provider
    def provide_metadata_uploader(self, s3_config: dict) -> MetadataUploader:
        return S3MetadataUploader(
            bucket_name=s3_config["bucket_name"],
            region_name=s3_config["region_name"],
        )

    @singleton
    @provider
    def provide_issue_reporter(self, github_token: str) -> IssueReporter:
        github_reporter = GithubIssueReporter(token=github_token)
        return GithubIssueReporterAdapter(github_reporter=github_reporter)
```

### 3.3 Service Module

```python
class ServiceModule(Module):
    """Provide domain services with dependencies."""

    @provider
    def provide_statistics_service(self) -> SimpleProviderStatisticsService:
        default_provider = getattr(settings, "DEFAULT_INVOICE_ANALYSIS_PROVIDER", "textract")
        return SimpleProviderStatisticsService(default_provider=default_provider)

    @provider
    def provide_retry_evaluator(self) -> RetryEvaluator:
        max_runs = getattr(settings, "MAX_AUTOMATED_ANALYSIS_RUNS", 2)
        return RetryEvaluator(max_automated_runs=max_runs)

    @provider
    def provide_provider_resolver(
        self,
        preference_repo: ISupplierPreferenceRepository,
        statistics_service: SimpleProviderStatisticsService,
    ) -> SupplierProviderResolver:
        return SupplierProviderResolver(preference_repo, statistics_service)
```

### 3.4 Use Case Module

```python
class UseCaseModule(Module):
    """Provide application use cases."""

    @provider
    def provide_report_ocr_issue(
        self,
        issue_reporter: IssueReporter,
        config: ReportOCRIssueConfig,
        invoice_repo: InvoiceRepository,
        attachment_urls: AttachmentURLService,
        metadata_uploader: MetadataUploader,
    ) -> ReportOCRIssueUseCase:
        return ReportOCRIssueUseCase(
            reporter=issue_reporter,
            repo_cfg=config,
            invoice_repo=invoice_repo,
            attachment_urls=attachment_urls,
            metadata_uploader=metadata_uploader,
        )

    @provider
    def provide_retry_analysis(
        self,
        invoice_repo: DjangoInvoiceRepository,
        retry_evaluator: RetryEvaluator,
        provider_resolver: SupplierProviderResolver,
        attachment_repo: DjangoInvoiceAttachmentRepository,
        analyzer: InvoicePipelineAnalyzer,
    ) -> RetryInvoiceAnalysis:
        return RetryInvoiceAnalysis(
            invoice_repo=invoice_repo,
            retry_evaluator=retry_evaluator,
            provider_resolver=provider_resolver,
            attachment_repo=attachment_repo,
            analysis_executor=InvoiceAnalysisExecutorAdapter(analyzer),
        )
```

### 3.5 Container Assembly

```python
def build_injector() -> Injector:
    """Build the application DI container."""
    return Injector([
        ConfigurationModule(),
        RepositoryModule(),
        ServiceModule(),
        UseCaseModule(),
    ])

# Global container instance
container = build_injector()
```

---

## 4. Celery Task Patterns

### 4.1 Container-Based Task

```python
from dataclasses import asdict
from celery import shared_task
import logging

logger = logging.getLogger(__name__)

@shared_task(queue="high_priority")
def task_retry_invoice_analysis(invoice_id: int) -> dict:
    """Retry invoice analysis via use case from DI container."""
    from main.containers import container

    logger.info("Retrying invoice analysis", extra={"invoice_id": invoice_id})

    use_case = container.get(RetryInvoiceAnalysis)
    request = RetryInvoiceAnalysisRequest(invoice_id=invoice_id)
    result = use_case.execute(request)

    logger.info("Invoice analysis completed", extra={
        "invoice_id": invoice_id,
        "provider": result.provider_used,
    })

    return asdict(result)
```

### 4.2 Task with Error Handling

```python
@shared_task(
    queue="high_priority",
    autoretry_for=(ConnectionError, TimeoutError),
    retry_backoff=True,
    max_retries=3,
)
def task_report_ocr_issue(invoice_id: int, user_id: int, notes: str) -> dict:
    """Report OCR issue to GitHub."""
    from main.containers import container

    try:
        use_case = container.get(ReportOCRIssueUseCase)
        request = ReportOCRIssueRequest(
            invoice_id=invoice_id,
            user_id=user_id,
            user_notes=notes,
        )
        result = use_case.execute(request)
        return asdict(result)

    except IssueRateLimitError:
        logger.warning("GitHub rate limit hit, task will retry")
        raise  # Let Celery retry

    except IssueAuthenticationError:
        logger.error("GitHub authentication failed")
        return {"success": False, "error_code": "auth_failed"}
```

---

## 5. Exception Hierarchy Patterns

### 5.1 Infrastructure Exceptions

```python
# Base exceptions for a provider
class GithubIssueError(Exception):
    """Base error for GitHub issue reporter."""

class GithubIssueAuthenticationError(GithubIssueError):
    """Raised when GitHub responds with authentication error."""

class GithubIssueRateLimitError(GithubIssueError):
    """Raised when GitHub API rate limit exceeded."""

class GithubIssueUnexpectedError(GithubIssueError):
    """Raised for unexpected GitHub API errors."""
```

### 5.2 Storage Exceptions

```python
class StorageError(Exception):
    """Base exception for storage operations."""

class MetadataUploadError(StorageError):
    """Raised when metadata upload fails."""

class AttachmentNotFoundError(StorageError):
    """Raised when attachment cannot be found."""
```

---

## 6. Repository Export Pattern

Centralize exports for clean imports:

```python
# providers/infrastructure/repositories/__init__.py
"""Infrastructure repositories for invoice analysis."""

from .invoice_analysis_repositories import (
    DjangoInvoiceAttachmentRepository,
    DjangoInvoiceRepository,
    DjangoOrderRepository,
    DjangoRestaurantRepository,
    DjangoRestaurantUserRepository,
    DjangoSupplierPreferenceRepository,
    DjangoSupplierRepository,
    InvoiceAnalysisExecutorAdapter,
)
from .restaurant_feature_flag_repository import DjangoRestaurantFeatureFlagRepository

__all__ = [
    "DjangoInvoiceAttachmentRepository",
    "DjangoInvoiceRepository",
    "DjangoOrderRepository",
    "DjangoRestaurantFeatureFlagRepository",
    "DjangoRestaurantRepository",
    "DjangoRestaurantUserRepository",
    "DjangoSupplierPreferenceRepository",
    "DjangoSupplierRepository",
    "InvoiceAnalysisExecutorAdapter",
]
```

---

## 7. Anti-Patterns

### ❌ Business logic in repository

```python
# Wrong
class DjangoInvoiceRepository:
    def approve_invoice(self, invoice_id: int) -> None:
        invoice = Invoice.objects.get(pk=invoice_id)
        if invoice.total > 1000:  # Business rule!
            raise ValueError("Needs manager approval")
        invoice.approved = True
        invoice.save()
```

### ❌ Manual construction in tasks

```python
# Wrong - bypasses DI container
@shared_task
def task_analyze(invoice_id: int):
    repo = DjangoInvoiceRepository()
    ocr = TextractAdapter(boto3.client("textract"))
    # ... manually wire everything
```

### ❌ Provider exceptions leaking

```python
# Wrong - GithubIssueError leaks to application
class GithubAdapter(IssueReporter):
    def create_issue(self, *, repo: str, payload: IssuePayload) -> IssueReport:
        return self.client.create(...)  # May raise GithubIssueError
```

### ❌ Django model imports in domain

```python
# Wrong - domain imports infrastructure
# domain/services/invoice_service.py
from main.models import Invoice  # Infrastructure leak!
```

---

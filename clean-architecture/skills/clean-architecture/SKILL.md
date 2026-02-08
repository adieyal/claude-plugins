name: django-clean-architecture
description: Clean Architecture standards and review workflows for Django projects. Use when creating/reviewing use cases, DTOs, ports, domain entities, repositories, or any code in application/, domain/, or infrastructure/ directories.
---

# Django Clean Architecture Standards

## Commands

This skill includes review workflows:

| Command | Purpose |
|---------|---------|
| `/ca-plan` | Planning the development of a new feature |
| `/ca-critique` | Multi-judge architecture review with boundary enforcement |
| `/ca-reflect` | Self-refinement with architecture gates |
| `/ca-memorize` | Consolidate learnings into CLAUDE.md |

## Document Map

| Working on... | Read this |
|---------------|-----------|
| Feature design (start here) | `references/feature-design/clean-architecture-feature-design.md` |
| Dependency injection | `references/container-reference.md` |
| Use cases, DTOs, ports | `references/application/standard.md` |
| Use case examples | `references/application/patterns.md` |
| Domain entities, value objects | `references/domain/standard.md` |
| Domain patterns & examples | `references/domain/patterns.md` |
| Domain code review | `references/domain/validation-checklist.md` |
| Infrastructure adapters | `references/infrastructure/standard.md` |
| Infrastructure patterns | `references/infrastructure/patterns.md` |

## Quick Rules

1. **Use cases** return DTOs, never domain entities
2. **DTOs** are frozen dataclasses with primitives (Pydantic `frozen=True` also valid for entities)
3. **Dependencies** use keyword-only constructor args (or dataclass fields)
4. **Domain** is pure — no IO, no frameworks (domain DTOs allowed for shared concepts)
5. **Infrastructure** uses `injector` Module with `@provider`/`@singleton`
6. **Ports** use `@runtime_checkable` decorator; Django models can satisfy protocols directly
7. **Errors** use `(str, Enum)` pattern for type-safe error codes

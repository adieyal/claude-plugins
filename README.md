# Claude Code Plugins

A marketplace of reusable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugins for architecture, code quality, and frontend development.

## Plugins

| Plugin | Description |
|--------|-------------|
| **clean-architecture** | Domain, application, and infrastructure layer standards with feature design patterns, migration guides, and an enforcer agent |
| **business-module** | Bounded context modules with facades, ports & adapters, python-injector DI patterns, and failure pattern catalog |
| **lit-best-practices** | Lit web component performance optimization — 50+ prioritized rules across 6 categories |
| **python-quality** | Python code quality evaluation against 14 strict standards (imports, types, error handling, architecture) |

## Installation

### 1. Add the marketplace

```
/plugin marketplace https://github.com/adieyal/claude-plugins
```

### 2. Install plugins

```
/plugin install clean-architecture@adi-claude-plugins
/plugin install business-module@adi-claude-plugins
/plugin install lit-best-practices@adi-claude-plugins
/plugin install python-quality@adi-claude-plugins
```

### 3. Update plugins

```
/plugin update
```

## Usage

Once installed, skills are available via slash commands:

- `/clean-architecture:clean-architecture` — Clean Architecture standards and feature design
- `/business-module:business-module` — Create bounded context modules
- `/lit-best-practices:lit-best-practices` — Lit component performance guidelines
- `/python-quality:python-quality [files]` — Evaluate Python code quality

## Plugin Details

### clean-architecture

Standards for layered architecture with strict dependency rules. Includes:

- **Skills:** Layer standards (domain, application, infrastructure), feature design guide, migration paths
- **Agents:** `clean-architecture-enforcer` — verifies code adheres to dependency rules
- **References:** Domain object catalog, validation checklist, DI container patterns

### business-module

Create self-contained business modules following ports & adapters. Includes:

- Module structure templates (domain/, application/, facade)
- Dependency injection patterns with python-injector
- 16 documented anti-patterns with symptoms, causes, and fixes
- Complete worked example (table-manager)

### lit-best-practices

Performance optimization for Lit web components, prioritized by impact:

1. **CRITICAL:** Eliminating waterfalls, bundle size optimization
2. **HIGH:** Reactive update patterns
3. **MEDIUM:** Rendering performance
4. **LOW-MEDIUM:** JavaScript micro-optimizations, advanced patterns

### python-quality

Evaluates Python code against 14 categories:

Import hygiene, dynamic attribute access, error handling, code simplicity, assertions, fail-fast principle, composition over inheritance, single responsibility, god objects, package structure, infrastructure modularity, type annotations, data structures, testing standards.

## License

MIT

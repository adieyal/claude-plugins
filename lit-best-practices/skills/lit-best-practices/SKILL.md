---
name: lit-best-practices
description: Lit web component performance optimization guidelines. Use when writing, reviewing, or refactoring Lit components to ensure optimal performance patterns. Triggers on tasks involving Lit elements, reactive properties, templates, or performance improvements.
---

# Lit Best Practices

## Overview

Comprehensive performance optimization guide for Lit web components, containing 50+ rules across 6 categories. Rules are prioritized by impact to guide automated refactoring and code generation. Based on official Lit documentation and cheat sheet.

## When to Apply

Reference these guidelines when:
- Writing new Lit components
- Implementing data fetching in Lit apps
- Reviewing code for performance issues
- Refactoring existing Lit components
- Optimizing bundle size or load times

## Priority-Ordered Guidelines

Rules are prioritized by impact:

| Priority | Category | Impact |
|----------|----------|--------|
| 1 | Eliminating Waterfalls | CRITICAL |
| 2 | Bundle Size Optimization | CRITICAL |
| 3 | Reactive Updates | HIGH |
| 4 | Rendering Performance | MEDIUM |
| 5 | JavaScript Performance | LOW-MEDIUM |
| 6 | Advanced Patterns | LOW |

## Quick Reference

### Critical Patterns (Apply First)

**Eliminate Waterfalls:**
- Defer await until needed (move into branches)
- Use `Promise.all()` for independent async operations
- Start promises early, await late
- Use Lit Tasks for async rendering

**Reduce Bundle Size:**
- Avoid barrel file imports (import directly from source)
- Use dynamic imports for heavy components
- Defer non-critical third-party libraries
- Preload based on user intent

### High-Impact Reactive Patterns

- Use `@lit/context` for cross-tree data sharing (avoids prop drilling)
- Use `hasChanged` option to control when updates trigger
- Use `shouldUpdate()` to skip renders based on changed properties
- Use immutable data patterns for proper change detection
- Batch property updates within the same microtask
- Use `@state` for internal state, `@property` for public API
- Minimize work in `render()` - compute in `willUpdate()`

### Rendering Patterns

- Use `@query('#id', true)` with caching for static elements
- Use `@lit-labs/virtualizer` for very long lists (1000+ items)
- Use CSS Shadow Parts (`part`, `::part()`) for external styling
- Define styles with static `styles` property (not inline)
- Use `classMap()` and `styleMap()` for dynamic styling
- Use `when()` for binary conditions, `choose()` for multi-case
- Use `map()` for simple lists, `repeat()` with keys for reordering
- Use `ref()` directive for DOM element references
- Use `guard()` directive for expensive template sections
- Use `cache()` directive for switching between templates
- Animate SVG wrappers, not SVG elements directly
- Use `content-visibility: auto` for long lists

### Event & Lifecycle Patterns

- Await `updateComplete` before accessing DOM after property changes
- Clean up external listeners in `disconnectedCallback()`
- Use `@eventOptions({ passive: true })` for touch/scroll handlers
- Add external listeners in `connectedCallback()`, not constructor

### JavaScript Patterns

- Batch DOM CSS changes via classes
- Build index maps for repeated lookups
- Cache repeated function calls
- Use `toSorted()` instead of `sort()` for immutability
- Early length check for array comparisons

## References

Full documentation with code examples is available in:

- `references/lit-performance-guidelines.md` - Complete guide with all patterns
- `references/rules/` - Individual rule files organized by category

To look up a specific pattern, grep the rules directory:
```
grep -l "task" references/rules/
grep -l "barrel" references/rules/
grep -l "guard" references/rules/
```

## Rule Categories in `references/rules/`

- `async-*` - Waterfall elimination patterns
- `bundle-*` - Bundle size optimization
- `reactive-*` - Reactive update optimization
- `rendering-*` - DOM rendering performance
- `js-*` - JavaScript micro-optimizations
- `advanced-*` - Advanced patterns (scheduleUpdate, lazy init, event delegation)

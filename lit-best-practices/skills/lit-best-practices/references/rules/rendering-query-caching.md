---
title: Use @query with Caching for Static Elements
impact: MEDIUM
impactDescription: avoids repeated DOM queries
tags: rendering, query, decorator, caching, dom
---

## Use @query with Caching for Static Elements

Use the `@query` decorator with the cache option (`true`) for elements that don't change. This avoids repeated `querySelector` calls.

**Basic @query usage:**

```typescript
import { LitElement, html } from 'lit'
import { query } from 'lit/decorators.js'

@customElement('my-element')
class MyElement extends LitElement {
  // Queries on every access
  @query('#input')
  input!: HTMLInputElement

  render() {
    return html`<input id="input" />`
  }
}
```

**With caching enabled (recommended for static elements):**

```typescript
@customElement('my-element')
class MyElement extends LitElement {
  // Queries once, caches result
  @query('#input', true)
  input!: HTMLInputElement

  render() {
    return html`<input id="input" />`
  }
}
```

**Other query decorators:**

```typescript
// Query all matching elements
@queryAll('button')
buttons!: NodeListOf<HTMLButtonElement>

// Async query - waits for updateComplete
@queryAsync('#dynamic-content')
content!: Promise<HTMLElement>

// Query slotted elements
@queryAssignedElements({ slot: 'items', selector: '.item' })
items!: HTMLElement[]

// Query slotted nodes (includes text nodes)
@queryAssignedNodes({ slot: 'header', flatten: true })
headerNodes!: Node[]
```

**When to use caching:**
- Elements that never change after first render
- Frequently accessed elements
- Performance-critical components

**When NOT to use caching:**
- Elements that may be conditionally rendered
- Elements inside `repeat()` or conditional templates
- Dynamic content that changes structure

**Equivalent manual implementation:**

```typescript
// @query('#input', true) is equivalent to:
private _cachedInput?: HTMLInputElement
get input() {
  if (!this._cachedInput) {
    this._cachedInput = this.renderRoot.querySelector('#input')
  }
  return this._cachedInput
}
```

Reference: https://lit.dev/docs/components/shadow-dom/#query

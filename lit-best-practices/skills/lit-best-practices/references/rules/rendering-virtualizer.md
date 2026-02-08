---
title: Use Lit Virtualizer for Very Long Lists
impact: HIGH
impactDescription: renders only visible items for massive lists
tags: rendering, virtualizer, list, performance, scroll
---

## Use Lit Virtualizer for Very Long Lists

For lists too long to render all items at once (thousands of items), use `@lit-labs/virtualizer` to render only visible items.

**Install:**

```bash
npm i @lit-labs/virtualizer
```

**Using the element:**

```typescript
import { LitElement, html } from 'lit'
import { customElement } from 'lit/decorators.js'
import '@lit-labs/virtualizer'

@customElement('my-element')
class MyElement extends LitElement {
  data = new Array(10000).fill('').map((_, n) => ({ text: `Item ${n}` }))

  render() {
    return html`
      <ul>
        <lit-virtualizer
          .items=${this.data}
          .renderItem=${(item: { text: string }) => html`<li>${item.text}</li>`}
        ></lit-virtualizer>
      </ul>
    `
  }
}
```

**Using the directive (no wrapper element):**

```typescript
import { LitElement, html } from 'lit'
import { virtualize } from '@lit-labs/virtualizer/virtualize.js'

@customElement('my-element')
class MyElement extends LitElement {
  items = new Array(10000).fill('').map((_, n) => `Item ${n}`)

  render() {
    return html`
      <ul>
        ${virtualize({
          items: this.items,
          renderItem: (item) => html`<li>${item}</li>`
        })}
      </ul>
    `
  }
}
```

**When to use:**
- Lists with thousands of items
- Infinite scroll implementations
- Chat/message histories
- Large data tables

**When NOT to use:**
- Lists under 100 items (overhead not worth it)
- Lists that need all items in DOM for accessibility
- Simple static lists

**Note:** `@lit-labs/virtualizer` is in Lit Labs, meaning API may change before stabilization.

Reference: https://github.com/lit/lit/tree/main/packages/labs/virtualizer

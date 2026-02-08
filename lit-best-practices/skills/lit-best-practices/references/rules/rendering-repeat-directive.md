---
title: Use repeat() with Keys for Lists
impact: MEDIUM
impactDescription: efficient DOM updates for reordered lists
tags: rendering, repeat, list, keys, directive
---

## Use repeat() with Keys for Lists

Use the `repeat()` directive with a key function for lists that can be reordered, filtered, or have items inserted/removed.

**Incorrect (map without keys):**

```typescript
@customElement('sortable-list')
class SortableList extends LitElement {
  @property({ type: Array }) items: Item[] = []

  override render() {
    // Without keys, Lit recreates DOM when order changes
    return html`
      <ul>
        ${this.items.map(item => html`
          <li>
            <expensive-item-card .item=${item}></expensive-item-card>
          </li>
        `)}
      </ul>
    `
  }
}
```

**Correct (repeat with key function):**

```typescript
import { repeat } from 'lit/directives/repeat.js'

@customElement('sortable-list')
class SortableList extends LitElement {
  @property({ type: Array }) items: Item[] = []

  override render() {
    // Keys enable efficient DOM reordering
    return html`
      <ul>
        ${repeat(
          this.items,
          item => item.id,  // Key function
          item => html`
            <li>
              <expensive-item-card .item=${item}></expensive-item-card>
            </li>
          `
        )}
      </ul>
    `
  }
}
```

**When to use repeat():**
- Lists that can be sorted/reordered
- Lists where items are inserted/removed in the middle
- Lists with expensive child components
- Lists with stateful child components (form inputs, etc.)

**When map() is sufficient:**
- Static lists that never reorder
- Lists that only append/prepend items
- Simple text content
- Very short lists (< 10 items)

**Performance comparison:**

```typescript
// Scenario: Reverse a list of 100 items

// With map(): 100 DOM updates (recreates all nodes)
${this.items.map(item => html`<item-card .item=${item}></item-card>`)}

// With repeat(): 0 DOM updates (just reorders existing nodes)
${repeat(this.items, i => i.id, item => html`<item-card .item=${item}></item-card>`)}
```

---
title: Choose map() vs repeat() for Lists
impact: MEDIUM
impactDescription: optimal list rendering strategy
tags: rendering, map, repeat, list, performance
---

## Choose map() vs repeat() for Lists

Use `map()` for simple lists and `repeat()` with keys for lists that reorder. From official docs: "map() is smaller and faster than repeat(), so if you don't need diffing and DOM stability, prefer map()."

**Use map() when:**
- List items are only appended/prepended
- List never reorders
- Items don't have expensive initialization
- Items don't maintain internal state

```typescript
import { map } from 'lit/directives/map.js'

@customElement('simple-list')
class SimpleList extends LitElement {
  @property({ type: Array }) items: string[] = []

  override render() {
    return html`
      <ul>
        ${map(this.items, (item, index) => html`
          <li>${index + 1}. ${item}</li>
        `)}
      </ul>
    `
  }
}
```

**Use repeat() with keys when:**
- List can be sorted/reordered
- Items are inserted/removed in the middle
- Items have expensive child components
- Items maintain internal state (form inputs, etc.)

```typescript
import { repeat } from 'lit/directives/repeat.js'

@customElement('sortable-list')
class SortableList extends LitElement {
  @property({ type: Array }) items: Item[] = []

  override render() {
    return html`
      <ul>
        ${repeat(
          this.items,
          (item) => item.id,  // Key function - REQUIRED for efficient updates
          (item, index) => html`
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

**Performance comparison:**

```typescript
// Scenario: Reverse a list of 100 items with stateful children

// With map(): All 100 DOM nodes recreated, state lost
${map(this.items, item => html`<stateful-card .data=${item}></stateful-card>`)}

// With repeat() + keys: DOM nodes reordered, state preserved
${repeat(this.items, i => i.id, item => html`<stateful-card .data=${item}></stateful-card>`)}
```

**Using Array.prototype.map (no import needed):**

```typescript
// Native array map also works - same behavior as map() directive
override render() {
  return html`
    <ul>
      ${this.items.map(item => html`<li>${item}</li>`)}
    </ul>
  `
}
```

**When to use which:**

| Scenario | Recommendation |
|----------|----------------|
| Static list, no reordering | Native `.map()` or `map()` |
| Append/prepend only | Native `.map()` or `map()` |
| Sortable/filterable list | `repeat()` with key function |
| Items with form inputs | `repeat()` with key function |
| Expensive child components | `repeat()` with key function |
| Virtual/windowed list | Consider specialized library |

Reference: https://lit.dev/docs/templates/lists/#when-to-use-map-or-repeat

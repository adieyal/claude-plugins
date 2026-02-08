---
title: Use Set/Map for O(1) Lookups
impact: LOW-MEDIUM
impactDescription: O(1) vs O(n) membership checks
tags: js, set, map, lookup, performance
---

## Use Set/Map for O(1) Lookups

Convert arrays to Set/Map for repeated membership checks.

**Incorrect (O(n) per check):**

```typescript
const allowedIds = ['a', 'b', 'c', ...]
items.filter(item => allowedIds.includes(item.id))
```

**Correct (O(1) per check):**

```typescript
const allowedIds = new Set(['a', 'b', 'c', ...])
items.filter(item => allowedIds.has(item.id))
```

**In a Lit component:**

```typescript
@customElement('filtered-list')
class FilteredList extends LitElement {
  @property({ type: Array }) items: Item[] = []
  @property({ type: Array }) allowedIds: string[] = []

  // Convert to Set for O(1) lookups
  private allowedSet = new Set<string>()

  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('allowedIds')) {
      this.allowedSet = new Set(this.allowedIds)
    }
  }

  private get filteredItems() {
    return this.items.filter(item => this.allowedSet.has(item.id))
  }

  override render() {
    return html`
      <ul>
        ${this.filteredItems.map(item => html`<li>${item.name}</li>`)}
      </ul>
    `
  }
}
```

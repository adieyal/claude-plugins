---
title: Compute Derived State in willUpdate
impact: HIGH
impactDescription: avoids recomputing in render
tags: reactive, willUpdate, derived, computation
---

## Compute Derived State in willUpdate

Move expensive computations from `render()` to `willUpdate()`. This keeps render fast and avoids recomputing unchanged values.

**Incorrect (computes in render):**

```typescript
@customElement('filtered-list')
class FilteredList extends LitElement {
  @property({ type: Array }) items: Item[] = []
  @property() filter = ''

  override render() {
    // Runs on every render, even if items/filter unchanged
    const filtered = this.items.filter(item =>
      item.name.toLowerCase().includes(this.filter.toLowerCase())
    )
    const sorted = filtered.toSorted((a, b) => a.name.localeCompare(b.name))

    return html`
      <ul>
        ${sorted.map(item => html`<li>${item.name}</li>`)}
      </ul>
    `
  }
}
```

**Correct (computes in willUpdate):**

```typescript
@customElement('filtered-list')
class FilteredList extends LitElement {
  @property({ type: Array }) items: Item[] = []
  @property() filter = ''

  private processedItems: Item[] = []

  override willUpdate(changedProps: PropertyValues) {
    // Only recompute when items or filter change
    if (changedProps.has('items') || changedProps.has('filter')) {
      const filtered = this.items.filter(item =>
        item.name.toLowerCase().includes(this.filter.toLowerCase())
      )
      this.processedItems = filtered.toSorted((a, b) =>
        a.name.localeCompare(b.name)
      )
    }
  }

  override render() {
    return html`
      <ul>
        ${this.processedItems.map(item => html`<li>${item.name}</li>`)}
      </ul>
    `
  }
}
```

**Multiple derived values:**

```typescript
@customElement('dashboard')
class Dashboard extends LitElement {
  @property({ type: Array }) users: User[] = []

  private activeUsers: User[] = []
  private adminCount = 0
  private usersByRole = new Map<string, User[]>()

  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('users')) {
      // Compute all derived state in single pass
      this.activeUsers = []
      this.adminCount = 0
      this.usersByRole = new Map()

      for (const user of this.users) {
        if (user.active) this.activeUsers.push(user)
        if (user.role === 'admin') this.adminCount++

        const roleUsers = this.usersByRole.get(user.role) ?? []
        roleUsers.push(user)
        this.usersByRole.set(user.role, roleUsers)
      }
    }
  }
}
```

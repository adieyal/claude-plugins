---
title: Use Immutable Data Patterns
impact: HIGH
impactDescription: enables reliable change detection
tags: reactive, immutable, array, object, mutation
---

## Use Immutable Data Patterns

Mutating objects or arrays doesn't trigger updates because the reference hasn't changed. Use immutable patterns to ensure Lit detects changes.

**Incorrect (mutation doesn't trigger update):**

```typescript
@customElement('todo-list')
class TodoList extends LitElement {
  @property({ type: Array }) items: string[] = []

  addItem(item: string) {
    // This does NOT trigger an update!
    this.items.push(item)
  }

  removeItem(index: number) {
    // This does NOT trigger an update!
    this.items.splice(index, 1)
  }
}
```

**Correct (immutable patterns):**

```typescript
@customElement('todo-list')
class TodoList extends LitElement {
  @property({ type: Array }) items: string[] = []

  addItem(item: string) {
    // Create new array - triggers update
    this.items = [...this.items, item]
  }

  removeItem(index: number) {
    // Create new array without item - triggers update
    this.items = this.items.filter((_, i) => i !== index)
  }

  updateItem(index: number, newValue: string) {
    // Create new array with updated item
    this.items = this.items.map((item, i) =>
      i === index ? newValue : item
    )
  }
}
```

**For objects:**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @property({ type: Object }) user: User = { name: '', email: '' }

  updateName(name: string) {
    // Create new object - triggers update
    this.user = { ...this.user, name }
  }

  // For deeply nested objects, consider Immer
  updateAddress(city: string) {
    this.user = {
      ...this.user,
      address: {
        ...this.user.address,
        city
      }
    }
  }
}
```

**Alternative: Manual requestUpdate():**

```typescript
// Use only when immutable patterns are impractical
addItem(item: string) {
  this.items.push(item)
  this.requestUpdate()  // Manually trigger update
}
```

**Warning from official docs:** When using `requestUpdate()` with mutations:
- Only the current component updates
- Child components receiving the mutated data won't detect changes
- This can lead to stale UI in other parts of the app

**Best practice:** Use top-down data flow with immutable objects. It ensures every component that needs to render a new value does so efficiently.

Reference: https://lit.dev/docs/components/properties/#mutating-properties

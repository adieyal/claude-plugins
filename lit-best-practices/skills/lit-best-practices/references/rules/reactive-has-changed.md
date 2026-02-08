---
title: Use hasChanged for Fine-Grained Updates
impact: HIGH
impactDescription: prevents unnecessary re-renders
tags: reactive, hasChanged, property, optimization
---

## Use hasChanged for Fine-Grained Updates

Use the `hasChanged` option on `@property` and `@state` decorators to control when property changes trigger updates.

**Incorrect (updates on every assignment):**

```typescript
@customElement('user-card')
class UserCard extends LitElement {
  @property({ type: Object }) user?: User

  override render() {
    return html`<div>${this.user?.name}</div>`
  }
}

// Parent assigns new object with same values - triggers update
parent.querySelector('user-card').user = { id: '1', name: 'John' }
```

**Correct (updates only when values differ):**

```typescript
@customElement('user-card')
class UserCard extends LitElement {
  @property({
    type: Object,
    hasChanged: (newVal: User, oldVal: User) => {
      return newVal?.id !== oldVal?.id || newVal?.name !== oldVal?.name
    }
  })
  user?: User

  override render() {
    return html`<div>${this.user?.name}</div>`
  }
}
```

**For arrays - check length and contents:**

```typescript
@customElement('item-list')
class ItemList extends LitElement {
  @property({
    type: Array,
    hasChanged: (newVal: Item[], oldVal: Item[]) => {
      if (newVal?.length !== oldVal?.length) return true
      return newVal?.some((item, i) => item.id !== oldVal[i]?.id)
    }
  })
  items: Item[] = []
}
```

**Create reusable hasChanged functions:**

```typescript
// utils/has-changed.ts
export const shallowArrayEquals = <T extends { id: string }>(
  newVal: T[],
  oldVal: T[]
): boolean => {
  if (newVal?.length !== oldVal?.length) return true
  return newVal?.some((item, i) => item.id !== oldVal[i]?.id) ?? true
}

export const shallowObjectEquals = <T extends Record<string, unknown>>(
  newVal: T,
  oldVal: T,
  keys: (keyof T)[]
): boolean => {
  return keys.some(key => newVal?.[key] !== oldVal?.[key])
}

// Usage
@property({
  type: Array,
  hasChanged: shallowArrayEquals
})
items: Item[] = []
```

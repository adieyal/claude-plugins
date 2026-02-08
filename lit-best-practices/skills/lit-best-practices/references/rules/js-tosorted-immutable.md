---
title: Use toSorted() Instead of sort() for Immutability
impact: LOW-MEDIUM
impactDescription: prevents mutation bugs
tags: js, sort, immutable, array
---

## Use toSorted() Instead of sort() for Immutability

`.sort()` mutates the array in place, which can cause bugs with reactive properties. Use `.toSorted()` to create a new sorted array without mutation.

**Incorrect (mutates original array):**

```typescript
@customElement('user-list')
class UserList extends LitElement {
  @property({ type: Array }) users: User[] = []

  override render() {
    // Mutates the users prop array!
    const sorted = this.users.sort((a, b) => a.name.localeCompare(b.name))
    return html`
      <div>${sorted.map(user => html`<user-card .user=${user}></user-card>`)}</div>
    `
  }
}
```

**Correct (creates new array):**

```typescript
@customElement('user-list')
class UserList extends LitElement {
  @property({ type: Array }) users: User[] = []

  override render() {
    // Creates new sorted array, original unchanged
    const sorted = this.users.toSorted((a, b) => a.name.localeCompare(b.name))
    return html`
      <div>${sorted.map(user => html`<user-card .user=${user}></user-card>`)}</div>
    `
  }
}
```

**Why this matters in Lit:**

Mutating props can cause:
- Parent component's data to be modified unexpectedly
- Change detection to fail (same array reference)
- Hard-to-debug rendering issues

**Browser support fallback:**

```typescript
// Fallback for older browsers
const sorted = [...items].sort((a, b) => a.value - b.value)
```

**Other immutable array methods:**

```typescript
// Instead of splice(), use toSpliced()
const removed = items.toSpliced(index, 1)

// Instead of reverse(), use toReversed()
const reversed = items.toReversed()

// Instead of in-place assignment, use with()
const updated = items.with(index, newValue)
```

---
title: Build Index Maps for Repeated Lookups
impact: LOW-MEDIUM
impactDescription: O(1) vs O(n) per lookup
tags: js, map, lookup, performance, indexing
---

## Build Index Maps for Repeated Lookups

Multiple `.find()` calls by the same key should use a Map.

**Incorrect (O(n) per lookup):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  return orders.map(order => ({
    ...order,
    user: users.find(u => u.id === order.userId)
  }))
}
```

**Correct (O(1) per lookup):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  const userById = new Map(users.map(u => [u.id, u]))

  return orders.map(order => ({
    ...order,
    user: userById.get(order.userId)
  }))
}
```

Build map once (O(n)), then all lookups are O(1).

For 1000 orders × 1000 users: 1M ops → 2K ops.

**In a Lit component:**

```typescript
@customElement('order-list')
class OrderList extends LitElement {
  @property({ type: Array }) orders: Order[] = []
  @property({ type: Array }) users: User[] = []

  // Cache the index map, rebuild when users change
  private userIndex = new Map<string, User>()

  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('users')) {
      this.userIndex = new Map(this.users.map(u => [u.id, u]))
    }
  }

  override render() {
    return html`
      <ul>
        ${this.orders.map(order => html`
          <li>
            Order ${order.id} - ${this.userIndex.get(order.userId)?.name}
          </li>
        `)}
      </ul>
    `
  }
}
```

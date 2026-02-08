---
title: Combine Multiple Array Iterations
impact: LOW-MEDIUM
impactDescription: reduces N iterations to 1
tags: js, array, iteration, loop, performance
---

## Combine Multiple Array Iterations

Multiple `.filter()` or `.map()` calls iterate the array multiple times. Combine into one loop.

**Incorrect (3 iterations):**

```typescript
const admins = users.filter(u => u.isAdmin)
const testers = users.filter(u => u.isTester)
const inactive = users.filter(u => !u.isActive)
```

**Correct (1 iteration):**

```typescript
const admins: User[] = []
const testers: User[] = []
const inactive: User[] = []

for (const user of users) {
  if (user.isAdmin) admins.push(user)
  if (user.isTester) testers.push(user)
  if (!user.isActive) inactive.push(user)
}
```

**In a Lit component - compute in willUpdate:**

```typescript
@customElement('user-dashboard')
class UserDashboard extends LitElement {
  @property({ type: Array }) users: User[] = []

  private admins: User[] = []
  private testers: User[] = []
  private inactive: User[] = []

  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('users')) {
      // Single iteration to categorize users
      this.admins = []
      this.testers = []
      this.inactive = []

      for (const user of this.users) {
        if (user.isAdmin) this.admins.push(user)
        if (user.isTester) this.testers.push(user)
        if (!user.isActive) this.inactive.push(user)
      }
    }
  }

  override render() {
    return html`
      <section>
        <h2>Admins (${this.admins.length})</h2>
        ${this.admins.map(u => html`<user-card .user=${u}></user-card>`)}
      </section>
      <section>
        <h2>Testers (${this.testers.length})</h2>
        ${this.testers.map(u => html`<user-card .user=${u}></user-card>`)}
      </section>
    `
  }
}
```

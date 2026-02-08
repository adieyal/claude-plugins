---
title: Early Return from Functions
impact: LOW-MEDIUM
impactDescription: skips unnecessary processing
tags: js, early-return, guard-clause, performance
---

## Early Return from Functions

Return early when result is determined to skip unnecessary processing.

**Incorrect (processes all items even after finding answer):**

```typescript
function validateUsers(users: User[]) {
  let hasError = false
  let errorMessage = ''

  for (const user of users) {
    if (!user.email) {
      hasError = true
      errorMessage = 'Email required'
    }
    if (!user.name) {
      hasError = true
      errorMessage = 'Name required'
    }
    // Continues checking all users even after error found
  }

  return hasError ? { valid: false, error: errorMessage } : { valid: true }
}
```

**Correct (returns immediately on first error):**

```typescript
function validateUsers(users: User[]) {
  for (const user of users) {
    if (!user.email) {
      return { valid: false, error: 'Email required' }
    }
    if (!user.name) {
      return { valid: false, error: 'Name required' }
    }
  }

  return { valid: true }
}
```

**In a Lit component - guard clauses in render:**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @property({ type: Object }) user?: User
  @property({ type: Boolean }) loading = false

  override render() {
    // Early returns for edge cases
    if (this.loading) {
      return html`<loading-spinner></loading-spinner>`
    }

    if (!this.user) {
      return html`<empty-state>No user selected</empty-state>`
    }

    // Main render path
    return html`
      <div class="profile">
        <h1>${this.user.name}</h1>
        <p>${this.user.email}</p>
      </div>
    `
  }
}
```

---
title: Avoid Side Effects in render()
impact: HIGH
impactDescription: prevents infinite loops and unpredictable behavior
tags: reactive, render, side-effects, purity
---

## Avoid Side Effects in render()

The `render()` method should be a pure function of component state. Never modify state, make network requests, or trigger events from render.

**Incorrect (side effects in render):**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @property() userId = ''
  @state() private user?: User

  override render() {
    // Side effect: fetching data in render
    if (!this.user && this.userId) {
      fetchUser(this.userId).then(user => {
        this.user = user  // Triggers re-render!
      })
    }

    // Side effect: dispatching event in render
    this.dispatchEvent(new CustomEvent('render-count'))

    // Side effect: modifying external state
    window.lastRenderedUser = this.userId

    return html`<div>${this.user?.name}</div>`
  }
}
```

**Correct (side effects in lifecycle methods):**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @property() userId = ''
  @state() private user?: User

  // Fetch data when property changes
  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('userId') && this.userId) {
      this.loadUser()
    }
  }

  private async loadUser() {
    this.user = await fetchUser(this.userId)
  }

  // Dispatch events after render
  override updated() {
    this.dispatchEvent(new CustomEvent('rendered'))
  }

  // Pure render function
  override render() {
    if (!this.user) {
      return html`<loading-spinner></loading-spinner>`
    }
    return html`<div>${this.user.name}</div>`
  }
}
```

**Where to put side effects:**

| Side Effect | Where to Put It |
|-------------|-----------------|
| Fetch data | `willUpdate()`, `connectedCallback()`, or Task |
| Dispatch events | `updated()`, event handlers |
| Focus elements | `firstUpdated()`, `updated()` |
| External subscriptions | `connectedCallback()` / `disconnectedCallback()` |
| Scroll position | `updated()` |

---
title: Use Reactive Controllers for Reusable Logic
impact: HIGH
impactDescription: encapsulates stateful logic, enables composition
tags: reactive, controller, composition, reuse
---

## Use Reactive Controllers for Reusable Logic

Extract reusable stateful logic into reactive controllers instead of duplicating code across components or using mixins.

**Incorrect (duplicated logic in components):**

```typescript
@customElement('user-list')
class UserList extends LitElement {
  @state() private users: User[] = []
  @state() private loading = false

  override async connectedCallback() {
    super.connectedCallback()
    window.addEventListener('online', this.refresh)
    await this.refresh()
  }

  override disconnectedCallback() {
    super.disconnectedCallback()
    window.removeEventListener('online', this.refresh)
  }

  private refresh = async () => {
    this.loading = true
    this.users = await fetchUsers()
    this.loading = false
  }
}

// Same pattern duplicated in other components...
```

**Correct (reactive controller):**

```typescript
// controllers/fetch-controller.ts
export class FetchController<T> implements ReactiveController {
  private host: ReactiveControllerHost
  private fetcher: () => Promise<T>

  data?: T
  loading = false
  error?: Error

  constructor(host: ReactiveControllerHost, fetcher: () => Promise<T>) {
    this.host = host
    this.fetcher = fetcher
    host.addController(this)
  }

  hostConnected() {
    window.addEventListener('online', this.refresh)
    this.refresh()
  }

  hostDisconnected() {
    window.removeEventListener('online', this.refresh)
  }

  refresh = async () => {
    this.loading = true
    this.host.requestUpdate()

    try {
      this.data = await this.fetcher()
      this.error = undefined
    } catch (e) {
      this.error = e as Error
    } finally {
      this.loading = false
      this.host.requestUpdate()
    }
  }
}

// Usage in component
@customElement('user-list')
class UserList extends LitElement {
  private users = new FetchController(this, fetchUsers)

  override render() {
    if (this.users.loading) return html`<loading-spinner></loading-spinner>`
    if (this.users.error) return html`<error-message></error-message>`

    return html`
      <ul>
        ${this.users.data?.map(user => html`<li>${user.name}</li>`)}
      </ul>
    `
  }
}
```

**Common controller patterns:**
- Data fetching (like above)
- Form validation
- Intersection observer
- Resize observer
- Media queries
- WebSocket connections
- Keyboard shortcuts

Reference: https://lit.dev/docs/composition/controllers/

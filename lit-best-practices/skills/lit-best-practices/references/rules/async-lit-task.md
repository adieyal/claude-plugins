---
title: Use Lit Task for Async Rendering
impact: CRITICAL
impactDescription: handles loading/error states declaratively
tags: async, task, lit-task, loading
---

## Use Lit Task for Async Rendering

Use `@lit/task` to handle async data fetching with automatic loading, error, and success states in templates.

**Incorrect (manual state management):**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @property() userId!: string
  @state() private user?: User
  @state() private loading = true
  @state() private error?: Error

  override async connectedCallback() {
    super.connectedCallback()
    try {
      this.loading = true
      this.user = await fetchUser(this.userId)
    } catch (e) {
      this.error = e as Error
    } finally {
      this.loading = false
    }
  }

  override render() {
    if (this.loading) return html`<loading-spinner></loading-spinner>`
    if (this.error) return html`<error-message>${this.error.message}</error-message>`
    return html`<div>${this.user?.name}</div>`
  }
}
```

**Correct (declarative with Task):**

```typescript
import { Task } from '@lit/task'

@customElement('user-profile')
class UserProfile extends LitElement {
  @property() userId!: string

  private _userTask = new Task(this, {
    args: () => [this.userId] as const,
    task: async ([userId]) => fetchUser(userId)
  })

  override render() {
    return this._userTask.render({
      pending: () => html`<loading-spinner></loading-spinner>`,
      error: (e) => html`<error-message>${e.message}</error-message>`,
      complete: (user) => html`<div>${user.name}</div>`
    })
  }
}
```

**Task auto-reruns when dependencies change:**

```typescript
@customElement('search-results')
class SearchResults extends LitElement {
  @property() query = ''
  @property() filters?: Filters

  private _searchTask = new Task(this, {
    // Task reruns when query or filters change
    args: () => [this.query, this.filters] as const,
    task: async ([query, filters]) => searchApi(query, filters)
  })

  override render() {
    return this._searchTask.render({
      pending: () => html`<p>Searching...</p>`,
      complete: (results) => html`
        <ul>
          ${results.map(r => html`<li>${r.title}</li>`)}
        </ul>
      `
    })
  }
}
```

**Parallel tasks with Promise.all:**

```typescript
@customElement('dashboard-view')
class DashboardView extends LitElement {
  private _dataTask = new Task(this, {
    task: async () => {
      const [user, stats, notifications] = await Promise.all([
        fetchUser(),
        fetchStats(),
        fetchNotifications()
      ])
      return { user, stats, notifications }
    }
  })

  override render() {
    return this._dataTask.render({
      pending: () => html`<dashboard-skeleton></dashboard-skeleton>`,
      complete: ({ user, stats, notifications }) => html`
        <user-header .user=${user}></user-header>
        <stats-panel .stats=${stats}></stats-panel>
        <notifications-list .items=${notifications}></notifications-list>
      `
    })
  }
}
```

Reference: https://lit.dev/docs/data/task/

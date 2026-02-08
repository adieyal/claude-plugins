---
title: Promise.all() for Independent Operations
impact: CRITICAL
impactDescription: reduces N round trips to 1
tags: async, waterfall, promise, parallel
---

## Promise.all() for Independent Operations

When async operations have no interdependencies, execute them concurrently using `Promise.all()`.

**Incorrect (sequential execution, 3 round trips):**

```typescript
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
```

**Correct (parallel execution, 1 round trip):**

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
])
```

**In a Lit component:**

```typescript
@customElement('user-dashboard')
class UserDashboard extends LitElement {
  @state() private user?: User
  @state() private posts?: Post[]
  @state() private comments?: Comment[]

  override async connectedCallback() {
    super.connectedCallback()

    // Incorrect: sequential
    // this.user = await fetchUser()
    // this.posts = await fetchPosts()
    // this.comments = await fetchComments()

    // Correct: parallel
    const [user, posts, comments] = await Promise.all([
      fetchUser(),
      fetchPosts(),
      fetchComments()
    ])

    this.user = user
    this.posts = posts
    this.comments = comments
  }
}
```

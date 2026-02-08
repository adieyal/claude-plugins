---
title: Dependency-Based Parallelization
impact: CRITICAL
impactDescription: maximizes parallelism with partial dependencies
tags: async, waterfall, dependencies, better-all
---

## Dependency-Based Parallelization

For operations with partial dependencies, use `better-all` to maximize parallelism. It automatically starts each task at the earliest possible moment.

**Incorrect (profile waits for config unnecessarily):**

```typescript
const [user, config] = await Promise.all([
  fetchUser(),
  fetchConfig()
])
const profile = await fetchProfile(user.id)
```

**Correct (config and profile run in parallel):**

```typescript
import { all } from 'better-all'

const { user, config, profile } = await all({
  async user() { return fetchUser() },
  async config() { return fetchConfig() },
  async profile() {
    return fetchProfile((await this.$.user).id)
  }
})
```

**In a Lit component:**

```typescript
@customElement('user-profile')
class UserProfile extends LitElement {
  @state() private data?: { user: User; config: Config; profile: Profile }

  override async connectedCallback() {
    super.connectedCallback()

    this.data = await all({
      async user() { return fetchUser() },
      async config() { return fetchConfig() },
      async profile() {
        // profile depends on user, but config runs in parallel
        return fetchProfile((await this.$.user).id)
      }
    })
  }
}
```

Reference: https://github.com/shuding/better-all

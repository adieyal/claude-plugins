---
title: Prevent Waterfall Chains in Data Fetching
impact: CRITICAL
impactDescription: eliminates sequential network requests
tags: async, waterfall, api, fetch
---

## Prevent Waterfall Chains in Data Fetching

In data fetching functions, start independent operations immediately, even if you don't await them yet.

**Incorrect (config waits for auth, data waits for both):**

```typescript
async function loadDashboardData() {
  const session = await auth()
  const config = await fetchConfig()
  const data = await fetchData(session.user.id)
  return { data, config }
}
```

**Correct (auth and config start immediately):**

```typescript
async function loadDashboardData() {
  const sessionPromise = auth()
  const configPromise = fetchConfig()
  const session = await sessionPromise
  const [config, data] = await Promise.all([
    configPromise,
    fetchData(session.user.id)
  ])
  return { data, config }
}
```

**In a Lit component:**

```typescript
@customElement('dashboard-view')
class DashboardView extends LitElement {
  @state() private dashboardData?: DashboardData

  override async connectedCallback() {
    super.connectedCallback()

    // Start both immediately
    const sessionPromise = auth()
    const configPromise = fetchConfig()

    // Wait for session first (needed for data fetch)
    const session = await sessionPromise

    // Then parallelize config (already started) with data fetch
    const [config, data] = await Promise.all([
      configPromise,
      fetchData(session.user.id)
    ])

    this.dashboardData = { data, config }
  }
}
```

For operations with more complex dependency chains, use `better-all` to automatically maximize parallelism (see Dependency-Based Parallelization).

---
title: Defer Non-Critical Third-Party Libraries
impact: CRITICAL
impactDescription: reduces initial bundle size
tags: bundle, third-party, analytics, defer
---

## Defer Non-Critical Third-Party Libraries

Analytics, logging, and error tracking don't block user interaction. Load them after the component is connected.

**Incorrect (blocks initial bundle):**

```typescript
import { Analytics } from '@vercel/analytics'
import * as Sentry from '@sentry/browser'

// These load immediately even if not needed right away
Sentry.init({ dsn: '...' })
```

**Correct (loads after component mounts):**

```typescript
@customElement('app-root')
class AppRoot extends LitElement {
  override async firstUpdated() {
    // Load analytics after first render
    if (typeof window !== 'undefined') {
      const { Analytics } = await import('@vercel/analytics')
      // Initialize analytics

      const Sentry = await import('@sentry/browser')
      Sentry.init({ dsn: '...' })
    }
  }
}
```

**For app-level initialization, use a dedicated loader:**

```typescript
// analytics-loader.ts
export async function initAnalytics() {
  if (typeof window === 'undefined') return

  const [analytics, sentry] = await Promise.all([
    import('@vercel/analytics'),
    import('@sentry/browser')
  ])

  analytics.inject()
  sentry.init({ dsn: '...' })
}

// main.ts
import { initAnalytics } from './analytics-loader.js'

// Load after critical path
requestIdleCallback(() => {
  initAnalytics()
})
```

The `typeof window !== 'undefined'` check prevents bundling these modules for SSR, optimizing server bundle size.

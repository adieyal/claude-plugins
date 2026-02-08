---
title: Cache Storage API Calls
impact: LOW-MEDIUM
impactDescription: avoids synchronous storage reads
tags: js, localStorage, sessionStorage, cache, performance
---

## Cache Storage API Calls

`localStorage`, `sessionStorage`, and `document.cookie` are synchronous and expensive. Cache reads in memory.

**Incorrect (reads storage on every call):**

```typescript
function getTheme() {
  return localStorage.getItem('theme') ?? 'light'
}
// Called 10 times = 10 storage reads
```

**Correct (Map cache):**

```typescript
const storageCache = new Map<string, string | null>()

function getLocalStorage(key: string) {
  if (!storageCache.has(key)) {
    storageCache.set(key, localStorage.getItem(key))
  }
  return storageCache.get(key)
}

function setLocalStorage(key: string, value: string) {
  localStorage.setItem(key, value)
  storageCache.set(key, value)  // keep cache in sync
}
```

**Invalidate cache on external changes:**

```typescript
window.addEventListener('storage', (e) => {
  if (e.key) storageCache.delete(e.key)
})

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') {
    storageCache.clear()
  }
})
```

**In a Lit component - use a reactive controller:**

```typescript
class StorageController implements ReactiveController {
  private host: ReactiveControllerHost
  private cache = new Map<string, string | null>()

  constructor(host: ReactiveControllerHost) {
    this.host = host
    host.addController(this)
  }

  hostConnected() {
    window.addEventListener('storage', this.handleStorage)
  }

  hostDisconnected() {
    window.removeEventListener('storage', this.handleStorage)
  }

  private handleStorage = (e: StorageEvent) => {
    if (e.key) {
      this.cache.delete(e.key)
      this.host.requestUpdate()
    }
  }

  get(key: string): string | null {
    if (!this.cache.has(key)) {
      this.cache.set(key, localStorage.getItem(key))
    }
    return this.cache.get(key) ?? null
  }

  set(key: string, value: string) {
    localStorage.setItem(key, value)
    this.cache.set(key, value)
    this.host.requestUpdate()
  }
}
```

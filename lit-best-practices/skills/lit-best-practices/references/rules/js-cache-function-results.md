---
title: Cache Repeated Function Calls
impact: LOW-MEDIUM
impactDescription: avoids redundant computation
tags: js, cache, memoization, performance
---

## Cache Repeated Function Calls

Use a module-level Map to cache function results when the same function is called repeatedly with the same inputs during render.

**Incorrect (redundant computation):**

```typescript
@customElement('project-list')
class ProjectList extends LitElement {
  @property({ type: Array }) projects: Project[] = []

  override render() {
    return html`
      <div>
        ${this.projects.map(project => {
          // slugify() called 100+ times for same project names
          const slug = slugify(project.name)
          return html`<project-card .slug=${slug}></project-card>`
        })}
      </div>
    `
  }
}
```

**Correct (cached results):**

```typescript
// Module-level cache
const slugCache = new Map<string, string>()

function cachedSlugify(text: string): string {
  if (slugCache.has(text)) {
    return slugCache.get(text)!
  }
  const result = slugify(text)
  slugCache.set(text, result)
  return result
}

@customElement('project-list')
class ProjectList extends LitElement {
  @property({ type: Array }) projects: Project[] = []

  override render() {
    return html`
      <div>
        ${this.projects.map(project => {
          // Computed only once per unique project name
          const slug = cachedSlugify(project.name)
          return html`<project-card .slug=${slug}></project-card>`
        })}
      </div>
    `
  }
}
```

**Simpler pattern for single-value functions:**

```typescript
let isLoggedInCache: boolean | null = null

function isLoggedIn(): boolean {
  if (isLoggedInCache !== null) {
    return isLoggedInCache
  }

  isLoggedInCache = document.cookie.includes('auth=')
  return isLoggedInCache
}

// Clear cache when auth changes
function onAuthChange() {
  isLoggedInCache = null
}
```

Use a Map (not reactive properties) so it works everywhere: utilities, event handlers, not just component methods.

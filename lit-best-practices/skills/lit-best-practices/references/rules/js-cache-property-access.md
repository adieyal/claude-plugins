---
title: Cache Property Access in Loops
impact: LOW-MEDIUM
impactDescription: reduces repeated property lookups
tags: js, cache, loop, property, performance
---

## Cache Property Access in Loops

Cache object property lookups in hot paths.

**Incorrect (3 lookups × N iterations):**

```typescript
for (let i = 0; i < arr.length; i++) {
  process(obj.config.settings.value)
}
```

**Correct (1 lookup total):**

```typescript
const value = obj.config.settings.value
const len = arr.length
for (let i = 0; i < len; i++) {
  process(value)
}
```

**In a Lit component:**

```typescript
@customElement('data-processor')
class DataProcessor extends LitElement {
  @property({ type: Array }) items: Item[] = []
  @property({ type: Object }) config?: Config

  private processItems() {
    // Cache deeply nested value
    const threshold = this.config?.settings?.threshold ?? 0
    const len = this.items.length
    const results: ProcessedItem[] = []

    for (let i = 0; i < len; i++) {
      if (this.items[i].value > threshold) {
        results.push(this.processItem(this.items[i]))
      }
    }

    return results
  }
}
```

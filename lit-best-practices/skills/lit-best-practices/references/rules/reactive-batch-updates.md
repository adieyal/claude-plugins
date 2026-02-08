---
title: Batch Property Updates
impact: HIGH
impactDescription: single update cycle for multiple changes
tags: reactive, batch, update, performance
---

## Batch Property Updates

Lit batches property updates within the same microtask. Leverage this by setting multiple properties together.

**Incorrect (may trigger multiple updates in edge cases):**

```typescript
@customElement('data-view')
class DataView extends LitElement {
  @state() private data?: Data
  @state() private loading = false
  @state() private error?: Error

  async loadData() {
    this.loading = true
    this.error = undefined
    // These are batched, but setting them in sequence is clearer

    try {
      const data = await fetchData()
      this.data = data
      this.loading = false
    } catch (e) {
      this.error = e as Error
      this.loading = false
    }
  }
}
```

**Correct (explicit batching with Object.assign):**

```typescript
@customElement('data-view')
class DataView extends LitElement {
  @state() private state = {
    data: undefined as Data | undefined,
    loading: false,
    error: undefined as Error | undefined
  }

  async loadData() {
    // Single state object - always one update
    this.state = { ...this.state, loading: true, error: undefined }

    try {
      const data = await fetchData()
      this.state = { ...this.state, data, loading: false }
    } catch (e) {
      this.state = { ...this.state, error: e as Error, loading: false }
    }
  }

  override render() {
    const { data, loading, error } = this.state
    if (loading) return html`<loading-spinner></loading-spinner>`
    if (error) return html`<error-message>${error.message}</error-message>`
    return html`<data-display .data=${data}></data-display>`
  }
}
```

**Using requestUpdate for manual batching:**

```typescript
@customElement('complex-form')
class ComplexForm extends LitElement {
  @state() private values: FormValues = {}

  updateMultipleFields(updates: Partial<FormValues>) {
    // Modify internal state without triggering updates
    Object.assign(this.values, updates)
    // Manually trigger single update
    this.requestUpdate()
  }
}
```

**Note:** Lit's default batching handles most cases. Use explicit batching patterns when:
- You have complex interdependent state
- You want clearer code structure
- You need to ensure atomic updates

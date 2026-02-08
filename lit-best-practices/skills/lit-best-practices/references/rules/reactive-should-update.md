---
title: Use shouldUpdate() to Skip Unnecessary Renders
impact: HIGH
impactDescription: prevents entire update cycle
tags: reactive, shouldUpdate, optimization, lifecycle
---

## Use shouldUpdate() to Skip Unnecessary Renders

Override `shouldUpdate()` to prevent the entire update cycle when you know certain property changes don't require re-rendering.

**When to use:**

```typescript
@customElement('data-display')
class DataDisplay extends LitElement {
  @property({ type: Object }) data?: Data
  @property({ type: String }) highlightId = ''

  // Skip update if only highlightId changed and we don't use it
  override shouldUpdate(changedProperties: PropertyValues): boolean {
    // Only update if data changed
    return changedProperties.has('data')
  }

  override render() {
    return html`<div>${this.data?.name}</div>`
  }
}
```

**Selective updates based on property:**

```typescript
@customElement('user-card')
class UserCard extends LitElement {
  @property({ type: Object }) user?: User
  @property({ type: Boolean }) debug = false

  override shouldUpdate(changedProperties: PropertyValues): boolean {
    // Always update for user changes
    if (changedProperties.has('user')) {
      return true
    }
    // Skip updates for debug flag in production
    if (changedProperties.has('debug') && !this.debug) {
      return false
    }
    return true
  }
}
```

**Important notes from official docs:**
- If `shouldUpdate()` returns `false`, the rest of the update cycle is skipped
- The `updateComplete` promise still resolves even when updates are skipped
- Use the `changedProperties` map to compare current vs previous values
- Property changes inside `shouldUpdate()` do NOT trigger additional updates

**When NOT to use:**
- When all properties affect rendering (the default behavior is correct)
- When you can use `hasChanged` on individual properties instead
- For simple components where the overhead isn't worth it

Reference: https://lit.dev/docs/components/lifecycle/#shouldupdate

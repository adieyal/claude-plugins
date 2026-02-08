---
title: Use when() and choose() for Conditional Rendering
impact: MEDIUM
impactDescription: cleaner conditional templates
tags: rendering, when, choose, conditional, directive
---

## Use when() and choose() for Conditional Rendering

Use `when()` for binary conditions and `choose()` for multi-case switching. These directives make conditional rendering more readable.

**when() for binary conditions:**

```typescript
import { when } from 'lit/directives/when.js'

@customElement('user-greeting')
class UserGreeting extends LitElement {
  @property({ type: Object }) user?: User

  override render() {
    return html`
      ${when(
        this.user,
        () => html`<p>Welcome, ${this.user!.name}!</p>`,
        () => html`<p>Please sign in</p>`
      )}
    `
  }
}
```

**when() without else case:**

```typescript
// Renders nothing when condition is false
html`${when(this.showDetails, () => html`<details-panel></details-panel>`)}`
```

**choose() for multi-case switching:**

```typescript
import { choose } from 'lit/directives/choose.js'

@customElement('status-badge')
class StatusBadge extends LitElement {
  @property({ type: String }) status: 'pending' | 'active' | 'completed' | 'error' = 'pending'

  override render() {
    return html`
      ${choose(this.status, [
        ['pending', () => html`<span class="badge pending">Pending</span>`],
        ['active', () => html`<span class="badge active">Active</span>`],
        ['completed', () => html`<span class="badge completed">Done</span>`],
        ['error', () => html`<span class="badge error">Error</span>`]
      ], () => html`<span class="badge">Unknown</span>`)}
    `
  }
}
```

**choose() with complex matching:**

```typescript
@customElement('content-viewer')
class ContentViewer extends LitElement {
  @property({ type: String }) contentType = ''

  override render() {
    return html`
      ${choose(this.contentType, [
        ['image', () => html`<image-viewer .src=${this.src}></image-viewer>`],
        ['video', () => html`<video-player .src=${this.src}></video-player>`],
        ['audio', () => html`<audio-player .src=${this.src}></audio-player>`],
        ['pdf', () => html`<pdf-viewer .src=${this.src}></pdf-viewer>`]
      ], () => html`<p>Unsupported content type</p>`)}
    `
  }
}
```

**Comparison with ternary/switch:**

```typescript
// Ternary is fine for simple cases
html`${this.isActive ? html`<active-view></active-view>` : html`<inactive-view></inactive-view>`}`

// when() is cleaner for longer templates
html`${when(this.isActive,
  () => html`
    <div class="active-container">
      <h2>Active State</h2>
      <active-content></active-content>
    </div>
  `,
  () => html`
    <div class="inactive-container">
      <h2>Inactive State</h2>
      <inactive-content></inactive-content>
    </div>
  `
)}`
```

**When to use which:**
- Simple true/false with short templates → ternary operator
- Binary condition with longer templates → `when()`
- Multiple conditions (3+) → `choose()`
- Need DOM caching between switches → combine with `cache()`

Reference: https://lit.dev/docs/templates/directives/#when

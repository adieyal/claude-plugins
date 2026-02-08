---
title: Use @state for Internal State
impact: HIGH
impactDescription: clearer API, no attribute reflection overhead
tags: reactive, state, property, internal
---

## Use @state for Internal State

Use `@state` for internal component state and `@property` only for the public API. This provides clearer intent and avoids unnecessary attribute reflection.

**Incorrect (using @property for internal state):**

```typescript
@customElement('expandable-panel')
class ExpandablePanel extends LitElement {
  // Internal state exposed as public property
  @property({ type: Boolean }) isExpanded = false
  // Loading state shouldn't be settable externally
  @property({ type: Boolean }) loading = false
  // Fetched data is internal
  @property({ type: Object }) data?: Data

  override render() {
    return html`
      <div class=${this.isExpanded ? 'expanded' : ''}>
        <slot></slot>
      </div>
    `
  }
}
```

**Correct (clear separation):**

```typescript
@customElement('expandable-panel')
class ExpandablePanel extends LitElement {
  // Public API - can be set by parent
  @property({ type: String }) title = ''
  @property({ type: Boolean, reflect: true }) disabled = false

  // Internal state - managed by component
  @state() private isExpanded = false
  @state() private loading = false
  @state() private data?: Data

  toggle() {
    if (!this.disabled) {
      this.isExpanded = !this.isExpanded
    }
  }

  override render() {
    return html`
      <div class=${this.isExpanded ? 'expanded' : ''}>
        <button @click=${this.toggle} ?disabled=${this.disabled}>
          ${this.title}
        </button>
        <div class="content">
          <slot></slot>
        </div>
      </div>
    `
  }
}
```

**When to use @property:**
- Values set via HTML attributes or JavaScript properties
- Data passed from parent components
- Configuration that consumers need to control

**When to use @state:**
- UI state (expanded, selected, focused)
- Fetched data
- Computed/derived values
- Any internal implementation detail

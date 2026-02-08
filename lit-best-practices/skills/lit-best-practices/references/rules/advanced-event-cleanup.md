---
title: Clean Up External Event Listeners
impact: HIGH
impactDescription: prevents memory leaks
tags: advanced, events, memory, lifecycle, cleanup
---

## Clean Up External Event Listeners

Add external event listeners (window, document, etc.) in `connectedCallback` and remove them in `disconnectedCallback`. This prevents memory leaks and ensures proper cleanup.

**Correct pattern:**

```typescript
@customElement('resize-aware')
class ResizeAware extends LitElement {
  private _handleResize = () => {
    this.width = window.innerWidth
  }

  connectedCallback() {
    super.connectedCallback()
    window.addEventListener('resize', this._handleResize)
  }

  disconnectedCallback() {
    window.removeEventListener('resize', this._handleResize)
    super.disconnectedCallback()
  }
}
```

**Incorrect - memory leak:**

```typescript
// DON'T do this - listener never removed
@customElement('resize-aware')
class ResizeAware extends LitElement {
  constructor() {
    super()
    // Memory leak! Listener persists after element removed
    window.addEventListener('resize', this._handleResize)
  }
}
```

**Use arrow functions for correct `this` binding:**

```typescript
class MyElement extends LitElement {
  // Arrow function preserves `this` context
  private _handleScroll = () => {
    console.log(this.scrollPosition)  // `this` works correctly
  }

  connectedCallback() {
    super.connectedCallback()
    document.addEventListener('scroll', this._handleScroll)
  }

  disconnectedCallback() {
    document.removeEventListener('scroll', this._handleScroll)
    super.disconnectedCallback()
  }
}
```

**For template-bound listeners, no cleanup needed:**

```typescript
// Lit automatically handles these
render() {
  return html`<button @click=${this._handleClick}>Click</button>`
}
```

**When cleanup is required:**
- `window` event listeners
- `document` event listeners
- Listeners on elements outside shadow DOM
- Any `addEventListener` call you make manually

**When cleanup is NOT required:**
- Template event bindings (`@click`, `@input`, etc.)
- Listeners on elements in your template

Reference: https://lit.dev/docs/components/events/#adding-event-listeners-to-other-elements

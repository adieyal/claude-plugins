---
title: Use ref() for DOM Element References
impact: LOW
impactDescription: cleaner element access than @query
tags: rendering, ref, directive, dom, reference
---

## Use ref() for DOM Element References

Use the `ref()` directive to get references to rendered elements. This is useful when you need to interact with DOM elements directly.

**Basic usage:**

```typescript
import { ref, createRef, Ref } from 'lit/directives/ref.js'

@customElement('focus-input')
class FocusInput extends LitElement {
  private inputRef: Ref<HTMLInputElement> = createRef()

  override render() {
    return html`
      <input ${ref(this.inputRef)} type="text" />
      <button @click=${this.focusInput}>Focus</button>
    `
  }

  private focusInput() {
    this.inputRef.value?.focus()
  }
}
```

**With callback function:**

```typescript
@customElement('canvas-element')
class CanvasElement extends LitElement {
  private ctx?: CanvasRenderingContext2D

  private canvasCallback = (canvas?: Element) => {
    if (canvas instanceof HTMLCanvasElement) {
      this.ctx = canvas.getContext('2d')!
      this.drawInitial()
    }
  }

  override render() {
    return html`<canvas ${ref(this.canvasCallback)} width="400" height="300"></canvas>`
  }

  private drawInitial() {
    if (this.ctx) {
      this.ctx.fillStyle = 'blue'
      this.ctx.fillRect(0, 0, 100, 100)
    }
  }
}
```

**Comparison with @query decorator:**

```typescript
// Using @query decorator
@customElement('my-element')
class MyElement extends LitElement {
  @query('#my-input') input!: HTMLInputElement

  override firstUpdated() {
    this.input.focus()  // Available after first render
  }

  override render() {
    return html`<input id="my-input" />`
  }
}

// Using ref() directive
@customElement('my-element')
class MyElement extends LitElement {
  private inputRef: Ref<HTMLInputElement> = createRef()

  override updated() {
    this.inputRef.value?.focus()  // Available immediately in callback
  }

  override render() {
    return html`<input ${ref(this.inputRef)} />`
  }
}
```

**When to use ref() vs @query:**

| Scenario | Recommendation |
|----------|----------------|
| Need element after render | Either works |
| Multiple elements with same ref | `ref()` with callback |
| Dynamic element creation | `ref()` directive |
| Need caching for performance | `@query({ cache: true })` |
| Conditional rendering | `ref()` directive |

**Important notes:**
- `ref()` callback is called with `undefined` when the element is removed
- Always check if `value` exists before using it
- Don't modify `Ref` objects - they're managed by Lit

Reference: https://lit.dev/docs/templates/directives/#ref

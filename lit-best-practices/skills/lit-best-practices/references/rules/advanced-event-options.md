---
title: Use @eventOptions for Passive and Capture Listeners
impact: LOW
impactDescription: improves scroll performance with passive listeners
tags: advanced, events, passive, capture, performance
---

## Use @eventOptions for Passive and Capture Listeners

Use the `@eventOptions` decorator to set event listener options like `passive` and `capture`. Passive listeners improve scroll performance.

**Using @eventOptions decorator:**

```typescript
import { LitElement, html } from 'lit'
import { eventOptions } from 'lit/decorators.js'

@customElement('scroll-handler')
class ScrollHandler extends LitElement {
  @eventOptions({ passive: true })
  private _handleTouchStart(e: TouchEvent) {
    // Passive listener - cannot call preventDefault()
    // Better scroll performance on mobile
    console.log('Touch started')
  }

  @eventOptions({ capture: true })
  private _handleClick(e: Event) {
    // Capture phase - fires before bubbling
    console.log('Captured click')
  }

  render() {
    return html`
      <div @touchstart=${this._handleTouchStart}>
        <button @click=${this._handleClick}>Click</button>
      </div>
    `
  }
}
```

**Without decorators (object with handleEvent):**

```typescript
render() {
  return html`
    <div @touchstart=${{ handleEvent: () => this.onTouch(), passive: true }}>
      Touch me
    </div>
    <button @click=${{ handleEvent: () => this.onClick(), once: true }}>
      Click once
    </button>
  `
}
```

**Available options:**
- `passive: true` - Cannot call `preventDefault()`, improves scroll perf
- `capture: true` - Listen in capture phase instead of bubble
- `once: true` - Remove listener after first invocation

**When to use passive listeners:**
- Touch event handlers (`touchstart`, `touchmove`)
- Wheel event handlers (`wheel`)
- Any handler that doesn't need `preventDefault()`

**Performance benefit:**
Passive listeners tell the browser the handler won't call `preventDefault()`, allowing it to scroll without waiting for JavaScript execution.

Reference: https://lit.dev/docs/components/events/#event-options-decorator

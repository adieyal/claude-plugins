---
title: Override scheduleUpdate() for Custom Update Timing
impact: LOW
impactDescription: defers expensive updates
tags: advanced, scheduleUpdate, timing, performance
---

## Override scheduleUpdate() for Custom Update Timing

Override `scheduleUpdate()` to customize when updates occur. This can reduce jank for expensive updates by deferring them to after the current frame.

**Defer update to next frame (reduce jank):**

```typescript
@customElement('expensive-component')
class ExpensiveComponent extends LitElement {
  protected override async scheduleUpdate(): Promise<void> {
    // Wait for next frame before updating
    await new Promise((resolve) => requestAnimationFrame(resolve))
    super.scheduleUpdate()
  }
}
```

**Defer update using setTimeout:**

```typescript
@customElement('low-priority-component')
class LowPriorityComponent extends LitElement {
  protected override async scheduleUpdate(): Promise<void> {
    // Defer to next macrotask - lowest priority
    await new Promise((resolve) => setTimeout(resolve))
    super.scheduleUpdate()
  }
}
```

**Throttle updates:**

```typescript
@customElement('throttled-component')
class ThrottledComponent extends LitElement {
  private lastUpdateTime = 0
  private readonly minUpdateInterval = 100 // ms

  protected override async scheduleUpdate(): Promise<void> {
    const now = Date.now()
    const timeSinceLastUpdate = now - this.lastUpdateTime

    if (timeSinceLastUpdate < this.minUpdateInterval) {
      await new Promise(resolve =>
        setTimeout(resolve, this.minUpdateInterval - timeSinceLastUpdate)
      )
    }

    this.lastUpdateTime = Date.now()
    super.scheduleUpdate()
  }
}
```

**When to use:**
- Components with expensive render operations
- Animations that shouldn't block main thread
- Low-priority UI updates
- Rate-limiting frequent updates

**When NOT to use:**
- Most components (default microtask timing is optimal)
- When immediate visual feedback is needed
- For input handling (causes perceived lag)

**Important:** Always call `super.scheduleUpdate()` to actually perform the update.

**Default behavior from official docs:**
> "Lit performs updates asynchronously so property changes are batched—if more properties change after an update is requested, but before the update starts, all of the changes are captured in the same update."
> "Updates happen at microtask timing, which means they occur before the browser paints the next frame to the screen."

Reference: https://lit.dev/docs/components/lifecycle/#scheduleupdate

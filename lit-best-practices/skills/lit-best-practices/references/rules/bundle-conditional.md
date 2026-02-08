---
title: Conditional Module Loading
impact: CRITICAL
impactDescription: loads large modules only when activated
tags: bundle, conditional, feature-flag, lazy
---

## Conditional Module Loading

Load large data or modules only when a feature is activated.

**Example - lazy-load animation frames:**

```typescript
@customElement('animation-player')
class AnimationPlayer extends LitElement {
  @property({ type: Boolean }) enabled = false
  @state() private frames?: Frame[]

  override updated(changedProps: PropertyValues) {
    if (changedProps.has('enabled') && this.enabled && !this.frames) {
      this.loadFrames()
    }
  }

  private async loadFrames() {
    if (typeof window !== 'undefined') {
      try {
        const mod = await import('./animation-frames.js')
        this.frames = mod.frames
      } catch {
        this.enabled = false
      }
    }
  }

  override render() {
    if (!this.frames) {
      return html`<div class="skeleton"></div>`
    }
    return html`<canvas-renderer .frames=${this.frames}></canvas-renderer>`
  }
}
```

**Example - feature flag controlled loading:**

```typescript
@customElement('feature-panel')
class FeaturePanel extends LitElement {
  @property({ type: Object }) flags?: FeatureFlags

  override updated(changedProps: PropertyValues) {
    if (changedProps.has('flags') && this.flags?.advancedEditor) {
      this.preloadEditor()
    }
  }

  private async preloadEditor() {
    if (typeof window !== 'undefined') {
      const mod = await import('./advanced-editor.js')
      mod.init()
    }
  }
}
```

The `typeof window !== 'undefined'` check prevents bundling this module for SSR, optimizing server bundle size and build speed.

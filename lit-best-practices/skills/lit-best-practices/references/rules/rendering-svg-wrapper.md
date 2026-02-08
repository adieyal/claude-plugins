---
title: Animate SVG Wrapper Instead of SVG Element
impact: MEDIUM
impactDescription: enables hardware acceleration
tags: rendering, svg, animation, css, performance
---

## Animate SVG Wrapper Instead of SVG Element

Many browsers don't have hardware acceleration for CSS3 animations on SVG elements. Wrap SVG in a `<div>` and animate the wrapper instead.

**Incorrect (animating SVG directly - no hardware acceleration):**

```typescript
@customElement('loading-spinner')
class LoadingSpinner extends LitElement {
  static override styles = css`
    svg {
      animation: spin 1s linear infinite;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
  `

  override render() {
    return html`
      <svg width="24" height="24" viewBox="0 0 24 24">
        <circle cx="12" cy="12" r="10" stroke="currentColor" fill="none" />
      </svg>
    `
  }
}
```

**Correct (animating wrapper div - hardware accelerated):**

```typescript
@customElement('loading-spinner')
class LoadingSpinner extends LitElement {
  static override styles = css`
    .spinner-wrapper {
      animation: spin 1s linear infinite;
      display: inline-block;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
  `

  override render() {
    return html`
      <div class="spinner-wrapper">
        <svg width="24" height="24" viewBox="0 0 24 24">
          <circle cx="12" cy="12" r="10" stroke="currentColor" fill="none" />
        </svg>
      </div>
    `
  }
}
```

This applies to all CSS transforms and transitions (`transform`, `opacity`, `translate`, `scale`, `rotate`). The wrapper div allows browsers to use GPU acceleration for smoother animations.

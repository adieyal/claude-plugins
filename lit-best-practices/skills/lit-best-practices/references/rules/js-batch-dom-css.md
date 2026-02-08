---
title: Batch DOM CSS Changes
impact: LOW-MEDIUM
impactDescription: minimizes browser reflows
tags: js, dom, css, reflow, performance
---

## Batch DOM CSS Changes

Avoid changing styles one property at a time. Group multiple CSS changes together via classes or `cssText` to minimize browser reflows.

**Incorrect (multiple reflows):**

```typescript
function updateElementStyles(element: HTMLElement) {
  // Each line triggers a reflow
  element.style.width = '100px'
  element.style.height = '200px'
  element.style.backgroundColor = 'blue'
  element.style.border = '1px solid black'
}
```

**Correct (add class - single reflow):**

```css
/* In your component styles */
.highlighted-box {
  width: 100px;
  height: 200px;
  background-color: blue;
  border: 1px solid black;
}
```

```typescript
function updateElementStyles(element: HTMLElement) {
  element.classList.add('highlighted-box')
}
```

**In a Lit component - prefer class toggling:**

```typescript
@customElement('highlight-box')
class HighlightBox extends LitElement {
  @property({ type: Boolean }) highlighted = false

  static override styles = css`
    :host {
      display: block;
    }
    .highlighted {
      width: 100px;
      height: 200px;
      background-color: blue;
      border: 1px solid black;
    }
  `

  override render() {
    return html`
      <div class=${this.highlighted ? 'highlighted' : ''}>
        <slot></slot>
      </div>
    `
  }
}
```

Prefer CSS classes over inline styles when possible. Classes are cached by the browser and provide better separation of concerns. In Lit, use the `classMap` directive for multiple conditional classes.

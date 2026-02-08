---
title: Use classMap and styleMap for Dynamic Styling
impact: MEDIUM
impactDescription: efficient class and style updates
tags: rendering, classMap, styleMap, directive, css
---

## Use classMap and styleMap for Dynamic Styling

Use `classMap` and `styleMap` directives to efficiently apply dynamic classes and inline styles. They use the browser's `classList` and `style` APIs for optimal performance.

**classMap for conditional classes:**

```typescript
import { classMap } from 'lit/directives/class-map.js'

@customElement('alert-box')
class AlertBox extends LitElement {
  @property({ type: String }) type: 'info' | 'warning' | 'error' = 'info'
  @property({ type: Boolean }) dismissable = false

  override render() {
    const classes = {
      alert: true,
      'alert-info': this.type === 'info',
      'alert-warning': this.type === 'warning',
      'alert-error': this.type === 'error',
      dismissable: this.dismissable
    }

    return html`
      <div class=${classMap(classes)}>
        <slot></slot>
      </div>
    `
  }
}
```

**Combining static and dynamic classes:**

```typescript
// Static class + dynamic classes
html`<div class="base-class ${classMap(dynamicClasses)}">...</div>`
```

**styleMap for conditional inline styles:**

```typescript
import { styleMap } from 'lit/directives/style-map.js'

@customElement('progress-bar')
class ProgressBar extends LitElement {
  @property({ type: Number }) value = 0
  @property({ type: String }) color = 'blue'

  override render() {
    const barStyles = {
      width: `${Math.min(100, Math.max(0, this.value))}%`,
      backgroundColor: this.color,
      transition: 'width 0.3s ease'
    }

    return html`
      <div class="track">
        <div class="bar" style=${styleMap(barStyles)}></div>
      </div>
    `
  }
}
```

**CSS custom properties with styleMap:**

```typescript
@customElement('themed-box')
class ThemedBox extends LitElement {
  @property({ type: String }) themeColor = '#007bff'

  override render() {
    const styles = {
      '--theme-color': this.themeColor,
      '--theme-color-light': `${this.themeColor}33`
    }

    return html`
      <div style=${styleMap(styles)}>
        <slot></slot>
      </div>
    `
  }
}
```

**Important notes:**
- `classMap` must be the only expression in the `class` attribute
- `styleMap` must be the only expression in the `style` attribute
- For CSS properties with dashes, use camelCase or quotes: `fontFamily` or `'font-family'`
- For CSS custom properties, use quotes: `'--custom-color'`

**When NOT to use:**
- For static styles - use static `styles` instead
- When only one class/style changes - direct attribute binding is simpler

```typescript
// Simple case - direct binding is fine
html`<div class=${this.isActive ? 'active' : ''}></div>`
```

Reference: https://lit.dev/docs/templates/directives/#classmap

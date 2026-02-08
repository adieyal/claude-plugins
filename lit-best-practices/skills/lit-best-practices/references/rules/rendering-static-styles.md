---
title: Use Static Styles for Optimal Performance
impact: MEDIUM
impactDescription: styles evaluated once, reused for all instances
tags: rendering, styles, css, performance
---

## Use Static Styles for Optimal Performance

Define styles in the static `styles` class field using `css` tagged template literals. This is the most performant way to add styles because they're evaluated once and shared across all instances.

**Correct (optimal performance):**

```typescript
import { css, LitElement, html } from 'lit'
import { customElement, property } from 'lit/decorators.js'

@customElement('my-button')
class MyButton extends LitElement {
  // Static styles - evaluated once, shared by all instances
  static override styles = css`
    :host {
      display: inline-block;
    }

    button {
      padding: 8px 16px;
      border-radius: 4px;
      background: var(--button-bg, blue);
      color: white;
    }

    button:hover {
      opacity: 0.9;
    }
  `

  @property({ type: Boolean }) disabled = false

  override render() {
    return html`<button ?disabled=${this.disabled}><slot></slot></button>`
  }
}
```

**Incorrect (styles re-evaluated per instance):**

```typescript
@customElement('my-button')
class MyButton extends LitElement {
  override render() {
    // Styles in template - re-parsed on every render!
    return html`
      <style>
        button { padding: 8px 16px; }
      </style>
      <button><slot></slot></button>
    `
  }
}
```

**Sharing styles between components:**

```typescript
// shared-styles.ts
import { css } from 'lit'

export const buttonStyles = css`
  .btn {
    padding: 8px 16px;
    border-radius: 4px;
  }
  .btn-primary { background: blue; color: white; }
  .btn-secondary { background: gray; color: white; }
`

// my-component.ts
import { buttonStyles } from './shared-styles.js'

@customElement('my-component')
class MyComponent extends LitElement {
  static override styles = [
    buttonStyles,
    css`
      :host { display: block; }
    `
  ]
}
```

**Inheriting styles from superclass:**

```typescript
class BaseElement extends LitElement {
  static override styles = css`
    :host { display: block; }
  `
}

@customElement('my-element')
class MyElement extends BaseElement {
  static override styles = [
    BaseElement.styles,
    css`
      .custom { color: blue; }
    `
  ]
}
```

**Per-instance theming with CSS custom properties:**

```typescript
@customElement('themed-card')
class ThemedCard extends LitElement {
  static override styles = css`
    :host {
      display: block;
      background: var(--card-bg, white);
      color: var(--card-color, black);
      border-radius: var(--card-radius, 8px);
    }
  `
}
```

```html
<!-- Consumers customize via CSS custom properties -->
<style>
  themed-card.dark {
    --card-bg: #333;
    --card-color: white;
  }
</style>
<themed-card class="dark"></themed-card>
```

Reference: https://lit.dev/docs/components/styles/

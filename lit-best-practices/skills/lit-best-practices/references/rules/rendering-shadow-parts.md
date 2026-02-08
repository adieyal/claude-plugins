---
title: Use CSS Shadow Parts for External Styling
impact: MEDIUM
impactDescription: enables external style customization
tags: rendering, shadow-parts, css, styling, encapsulation
---

## Use CSS Shadow Parts for External Styling

Use `part` attribute to expose elements for external styling via `::part()` pseudo-element. This allows consumers to style internal elements without breaking encapsulation.

**Exposing a part:**

```typescript
@customElement('fancy-button')
class FancyButton extends LitElement {
  static styles = css`
    button {
      padding: 8px 16px;
      border: none;
    }
  `

  render() {
    return html`
      <button part="button">
        <span part="label"><slot></slot></span>
      </button>
    `
  }
}
```

**Styling from outside:**

```css
/* Consumer's CSS */
fancy-button::part(button) {
  background: blue;
  color: white;
  border-radius: 4px;
}

fancy-button::part(label) {
  font-weight: bold;
}
```

**Exporting parts from nested shadow roots:**

```typescript
@customElement('card-component')
class CardComponent extends LitElement {
  render() {
    return html`
      <div part="card">
        <!-- Export nested component's parts -->
        <fancy-button exportparts="button: card-button, label: card-label">
          Click me
        </fancy-button>
      </div>
    `
  }
}
```

**Consumer can now style:**

```css
card-component::part(card) { ... }
card-component::part(card-button) { ... }
card-component::part(card-label) { ... }
```

**Renaming exported parts:**

```html
<!-- Original part name : Exported part name -->
<fancy-button exportparts="button: action-button"></fancy-button>
```

**When to use:**
- Design system components that need customization
- Third-party components consumed by others
- When CSS custom properties aren't flexible enough

**When NOT to use:**
- Internal implementation details
- Frequently changing DOM structure
- Simple components with few styling needs

Reference: https://developer.mozilla.org/en-US/docs/Web/CSS/::part

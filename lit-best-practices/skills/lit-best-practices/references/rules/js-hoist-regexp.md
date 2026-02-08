---
title: Hoist RegExp Creation
impact: LOW-MEDIUM
impactDescription: avoids recreating RegExp on every render
tags: js, regexp, hoist, performance
---

## Hoist RegExp Creation

Don't create RegExp inside render. Hoist to module scope or compute in willUpdate.

**Incorrect (new RegExp every render):**

```typescript
@customElement('text-highlighter')
class TextHighlighter extends LitElement {
  @property() text = ''
  @property() query = ''

  override render() {
    // Creates new RegExp on every render
    const regex = new RegExp(`(${this.query})`, 'gi')
    const parts = this.text.split(regex)
    return html`${parts.map((part, i) =>
      i % 2 === 1 ? html`<mark>${part}</mark>` : part
    )}`
  }
}
```

**Correct (compute in willUpdate):**

```typescript
@customElement('text-highlighter')
class TextHighlighter extends LitElement {
  @property() text = ''
  @property() query = ''

  private regex?: RegExp
  private parts: string[] = []

  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('query') || changedProps.has('text')) {
      if (this.query) {
        this.regex = new RegExp(`(${this.escapeRegex(this.query)})`, 'gi')
        this.parts = this.text.split(this.regex)
      } else {
        this.parts = [this.text]
      }
    }
  }

  private escapeRegex(str: string) {
    return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
  }

  override render() {
    return html`${this.parts.map((part, i) =>
      i % 2 === 1 ? html`<mark>${part}</mark>` : part
    )}`
  }
}
```

**For static patterns, hoist to module scope:**

```typescript
// Module scope - created once
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
const PHONE_REGEX = /^\+?[\d\s-]{10,}$/

@customElement('contact-form')
class ContactForm extends LitElement {
  private validateEmail(email: string) {
    return EMAIL_REGEX.test(email)
  }

  private validatePhone(phone: string) {
    return PHONE_REGEX.test(phone)
  }
}
```

**Warning about stateful RegExp:**

RegExp with the `g` flag maintains state via `lastIndex`:

```typescript
const regex = /foo/g
regex.test('foo')  // true, lastIndex = 3
regex.test('foo')  // false, lastIndex = 0
```

Reset `lastIndex` before reusing, or create new instances when needed.

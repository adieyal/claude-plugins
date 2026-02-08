---
title: Use staticHtml for Static Template Parts
impact: MEDIUM
impactDescription: avoids template re-parsing
tags: rendering, static, template, optimization
---

## Use staticHtml for Static Template Parts

Use `staticHtml` and `unsafeStatic` for template parts that are truly static and won't change. This avoids template re-parsing.

**Standard usage (template parsed on changes):**

```typescript
@customElement('icon-button')
class IconButton extends LitElement {
  @property() icon = 'check'

  override render() {
    // Template changes when icon changes
    return html`
      <button>
        <${unsafeStatic(`icon-${this.icon}`)}></${unsafeStatic(`icon-${this.icon}`)}>
        <slot></slot>
      </button>
    `
  }
}
```

**Better: lift static tag names:**

```typescript
import { html, LitElement } from 'lit'
import { unsafeStatic, html as staticHtml } from 'lit/static-html.js'

@customElement('dynamic-heading')
class DynamicHeading extends LitElement {
  @property({ type: Number }) level = 1

  private get tag() {
    return unsafeStatic(`h${Math.min(Math.max(this.level, 1), 6)}`)
  }

  override render() {
    return staticHtml`
      <${this.tag}><slot></slot></${this.tag}>
    `
  }
}
```

**When to use staticHtml:**
- Dynamic tag names (`h1`-`h6`, custom element names)
- Dynamic attribute names
- Embedding trusted static strings in templates

**When NOT to use:**
- User-provided content (security risk!)
- Frequently changing values
- Standard dynamic bindings (use regular `html`)

**Security warning:**

```typescript
// NEVER do this with user input!
const userTag = getUserInput() // Could be "<script>alert('xss')</script>"
return staticHtml`<${unsafeStatic(userTag)}></${unsafeStatic(userTag)}>`

// Always sanitize and validate
const ALLOWED_TAGS = ['h1', 'h2', 'h3', 'h4', 'h5', 'h6']
const safeTag = ALLOWED_TAGS.includes(userTag) ? userTag : 'span'
```

Reference: https://lit.dev/docs/templates/expressions/#static-expressions

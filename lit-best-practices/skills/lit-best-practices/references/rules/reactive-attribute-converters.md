---
title: Use Custom Attribute Converters for Complex Types
impact: LOW
impactDescription: handles non-standard attribute serialization
tags: reactive, properties, attributes, converter, serialization
---

## Use Custom Attribute Converters for Complex Types

Use custom converters when property types don't serialize to attributes naturally (dates, objects, etc.).

**Custom converter for Date:**

```typescript
import { LitElement } from 'lit'
import { customElement, property } from 'lit/decorators.js'
import type { ComplexAttributeConverter } from 'lit'

const dateConverter: ComplexAttributeConverter<Date> = {
  fromAttribute(value: string | null): Date {
    return value ? new Date(value) : new Date()
  },
  toAttribute(value: Date): string {
    return value.toISOString()
  }
}

@customElement('date-display')
class DateDisplay extends LitElement {
  @property({ converter: dateConverter, reflect: true })
  date = new Date()

  render() {
    return html`<time datetime=${this.date.toISOString()}>
      ${this.date.toLocaleDateString()}
    </time>`
  }
}
```

**Usage in HTML:**

```html
<date-display date="2024-01-15T00:00:00.000Z"></date-display>
```

**Converter for JSON objects:**

```typescript
const jsonConverter: ComplexAttributeConverter<object> = {
  fromAttribute(value: string | null): object {
    return value ? JSON.parse(value) : {}
  },
  toAttribute(value: object): string {
    return JSON.stringify(value)
  }
}

@customElement('config-display')
class ConfigDisplay extends LitElement {
  @property({ converter: jsonConverter })
  config: Record<string, unknown> = {}
}
```

**Built-in type converters:**

```typescript
// String (default)
@property() name = ''

// Number
@property({ type: Number }) count = 0

// Boolean (presence = true, absence = false)
@property({ type: Boolean }) disabled = false

// Array/Object (JSON.parse/stringify)
@property({ type: Array }) items: string[] = []
@property({ type: Object }) data = {}
```

**When to use custom converters:**
- Date/time values
- Complex objects with custom serialization
- Enum-like string mappings
- Values with validation on conversion

**When NOT to use:**
- Simple strings, numbers, booleans (use built-in)
- Objects only passed via properties (set `attribute: false`)

Reference: https://lit.dev/docs/components/properties/#conversion-converter

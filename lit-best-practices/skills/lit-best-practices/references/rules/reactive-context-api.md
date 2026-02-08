---
title: Use Context for Cross-Tree Data Sharing
impact: HIGH
impactDescription: avoids prop drilling in large component trees
tags: reactive, context, provide, consume, data
---

## Use Context for Cross-Tree Data Sharing

Use `@lit/context` to share data across component subtrees without prop drilling. Context is ideal for app-wide data like themes, user state, or services.

**Install:**

```bash
npm i @lit/context
```

**Define a context:**

```typescript
// logger-context.ts
import { createContext } from '@lit/context'
import type { Logger } from 'my-logging-library'

export const loggerContext = createContext<Logger>('logger')
```

**Provide context with @provide decorator:**

```typescript
import { LitElement, html } from 'lit'
import { provide } from '@lit/context'
import { loggerContext } from './logger-context.js'

@customElement('my-app')
class MyApp extends LitElement {
  @provide({ context: loggerContext })
  logger = new Logger()

  render() {
    return html`<child-component></child-component>`
  }
}
```

**Consume context with @consume decorator:**

```typescript
import { LitElement } from 'lit'
import { consume } from '@lit/context'
import { loggerContext, type Logger } from './logger-context.js'

@customElement('child-component')
class ChildComponent extends LitElement {
  @consume({ context: loggerContext })
  logger?: Logger

  private doThing() {
    this.logger?.log('A thing was done')
  }
}
```

**Subscribe to context updates:**

```typescript
// Consumer will update when provider value changes
@consume({ context: myContext, subscribe: true })
myData: MyData
```

**When to use context:**
- App-wide data (current user, theme, locale)
- Services (loggers, analytics, data stores)
- Data needed by many components at different tree levels
- When prop drilling becomes unwieldy

**When NOT to use context:**
- Data only needed by direct children (use properties)
- Frequently changing data (consider signals instead)
- Simple parent-child communication

Reference: https://lit.dev/docs/data/context/

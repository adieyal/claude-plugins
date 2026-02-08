---
title: Dynamic Imports for Heavy Components
impact: CRITICAL
impactDescription: removes heavy code from initial bundle
tags: bundle, dynamic-import, lazy-load, code-splitting
---

## Dynamic Imports for Heavy Components

Use dynamic imports to lazy-load large components not needed on initial render.

**Incorrect (Monaco bundles with main chunk ~300KB):**

```typescript
import './monaco-editor.js'

@customElement('code-panel')
class CodePanel extends LitElement {
  @property() code = ''

  override render() {
    return html`<monaco-editor .value=${this.code}></monaco-editor>`
  }
}
```

**Correct (Monaco loads on demand):**

```typescript
@customElement('code-panel')
class CodePanel extends LitElement {
  @property() code = ''
  @state() private editorLoaded = false

  override async connectedCallback() {
    super.connectedCallback()
    await import('./monaco-editor.js')
    this.editorLoaded = true
  }

  override render() {
    if (!this.editorLoaded) {
      return html`<div class="skeleton">Loading editor...</div>`
    }
    return html`<monaco-editor .value=${this.code}></monaco-editor>`
  }
}
```

**With loading state handled by Task:**

```typescript
import { Task } from '@lit/task'

@customElement('code-panel')
class CodePanel extends LitElement {
  @property() code = ''

  private _loadEditor = new Task(this, {
    task: async () => {
      await import('./monaco-editor.js')
      return true
    }
  })

  override render() {
    return this._loadEditor.render({
      pending: () => html`<div class="skeleton">Loading editor...</div>`,
      complete: () => html`<monaco-editor .value=${this.code}></monaco-editor>`
    })
  }
}
```

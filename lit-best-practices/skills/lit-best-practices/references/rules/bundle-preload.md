---
title: Preload Based on User Intent
impact: CRITICAL
impactDescription: reduces perceived latency
tags: bundle, preload, hover, focus, intent
---

## Preload Based on User Intent

Preload heavy bundles before they're needed to reduce perceived latency.

**Example - preload on hover/focus:**

```typescript
@customElement('editor-button')
class EditorButton extends LitElement {
  private preload() {
    if (typeof window !== 'undefined') {
      void import('./monaco-editor.js')
    }
  }

  override render() {
    return html`
      <button
        @mouseenter=${this.preload}
        @focus=${this.preload}
        @click=${this.handleClick}
      >
        Open Editor
      </button>
    `
  }

  private handleClick() {
    this.dispatchEvent(new CustomEvent('open-editor'))
  }
}
```

**Example - preload when feature flag is enabled:**

```typescript
@customElement('feature-provider')
class FeatureProvider extends LitElement {
  @property({ type: Object }) flags?: FeatureFlags

  override updated(changedProps: PropertyValues) {
    if (changedProps.has('flags') && this.flags?.editorEnabled) {
      if (typeof window !== 'undefined') {
        void import('./monaco-editor.js').then(mod => mod.init())
      }
    }
  }

  override render() {
    return html`<slot></slot>`
  }
}
```

**Example - preload on route match (with router):**

```typescript
@customElement('app-router')
class AppRouter extends LitElement {
  override connectedCallback() {
    super.connectedCallback()

    // Preload editor chunk when approaching the edit route
    if (location.pathname.startsWith('/project')) {
      void import('./views/editor-view.js')
    }
  }
}
```

The `typeof window !== 'undefined'` check prevents bundling preloaded modules for SSR, optimizing server bundle size and build speed.

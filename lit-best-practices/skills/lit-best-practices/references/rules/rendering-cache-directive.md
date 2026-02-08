---
title: Use cache() for Switching Between Templates
impact: MEDIUM
impactDescription: preserves DOM when switching views
tags: rendering, cache, directive, conditional
---

## Use cache() for Switching Between Templates

Use the `cache()` directive to preserve DOM nodes when switching between templates, avoiding expensive re-creation.

**Incorrect (recreates DOM on each switch):**

```typescript
@customElement('tab-panel')
class TabPanel extends LitElement {
  @property() activeTab: 'users' | 'settings' | 'logs' = 'users'

  override render() {
    // DOM destroyed and recreated when switching tabs
    switch (this.activeTab) {
      case 'users':
        return html`<user-list></user-list>`
      case 'settings':
        return html`<settings-form></settings-form>`
      case 'logs':
        return html`<log-viewer></log-viewer>`
    }
  }
}
```

**Correct (caches DOM between switches):**

```typescript
import { cache } from 'lit/directives/cache.js'

@customElement('tab-panel')
class TabPanel extends LitElement {
  @property() activeTab: 'users' | 'settings' | 'logs' = 'users'

  override render() {
    // DOM preserved when switching tabs
    return cache(this.renderTab())
  }

  private renderTab() {
    switch (this.activeTab) {
      case 'users':
        return html`<user-list></user-list>`
      case 'settings':
        return html`<settings-form></settings-form>`
      case 'logs':
        return html`<log-viewer></log-viewer>`
    }
  }
}
```

**When to use cache():**
- Tab panels
- Multi-step wizards
- View switching (list/grid toggle)
- Components with expensive initialization

**When NOT to use:**
- Templates that are rarely switched
- Simple/cheap templates
- When you want fresh state on each switch

**Memory consideration:** cache() keeps DOM nodes in memory. For many large templates, this trades memory for performance.

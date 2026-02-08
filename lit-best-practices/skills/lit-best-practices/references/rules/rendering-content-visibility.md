---
title: CSS content-visibility for Long Lists
impact: MEDIUM
impactDescription: defers off-screen rendering
tags: rendering, css, content-visibility, virtualization
---

## CSS content-visibility for Long Lists

Apply `content-visibility: auto` to defer off-screen rendering.

**CSS:**

```css
.message-item {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px;
}
```

**In a Lit component:**

```typescript
@customElement('message-list')
class MessageList extends LitElement {
  @property({ type: Array }) messages: Message[] = []

  static override styles = css`
    :host {
      display: block;
      overflow-y: auto;
      height: 100vh;
    }

    .message-item {
      content-visibility: auto;
      contain-intrinsic-size: 0 80px;
    }
  `

  override render() {
    return html`
      ${this.messages.map(msg => html`
        <div class="message-item">
          <user-avatar .user=${msg.author}></user-avatar>
          <div>${msg.content}</div>
        </div>
      `)}
    `
  }
}
```

For 1000 messages, browser skips layout/paint for ~990 off-screen items (10× faster initial render).

**Important:** Set `contain-intrinsic-size` to the approximate height to prevent layout shifts during scrolling.

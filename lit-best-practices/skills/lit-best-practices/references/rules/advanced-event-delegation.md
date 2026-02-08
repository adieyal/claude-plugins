---
title: Event Delegation for List Items
impact: LOW
impactDescription: reduces event listener count
tags: advanced, events, delegation, performance
---

## Event Delegation for List Items

Instead of attaching event listeners to each list item, use event delegation on the parent.

**Incorrect (one listener per item):**

```typescript
@customElement('item-list')
class ItemList extends LitElement {
  @property({ type: Array }) items: Item[] = []

  override render() {
    return html`
      <ul>
        ${this.items.map(item => html`
          <li @click=${() => this.handleClick(item.id)}>
            ${item.name}
          </li>
        `)}
      </ul>
    `
  }

  private handleClick(id: string) {
    this.dispatchEvent(new CustomEvent('item-select', { detail: { id } }))
  }
}
```

**Correct (single delegated listener):**

```typescript
@customElement('item-list')
class ItemList extends LitElement {
  @property({ type: Array }) items: Item[] = []

  override render() {
    return html`
      <ul @click=${this.handleClick}>
        ${this.items.map(item => html`
          <li data-id=${item.id}>
            ${item.name}
          </li>
        `)}
      </ul>
    `
  }

  private handleClick(e: Event) {
    const target = e.target as HTMLElement
    const li = target.closest('li')
    if (li) {
      const id = li.dataset.id
      this.dispatchEvent(new CustomEvent('item-select', { detail: { id } }))
    }
  }
}
```

**Benefits:**
- One listener vs N listeners
- Works with dynamically added items
- Lower memory footprint
- Faster initial render

**When to use:**
- Lists with many items (100+)
- Items that are frequently added/removed
- Simple click/tap handlers

**When NOT to use:**
- Complex event handling per item
- Need to prevent event bubbling per item
- Very short lists where overhead isn't worth it

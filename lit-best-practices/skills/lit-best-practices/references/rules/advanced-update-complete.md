---
title: Await updateComplete for DOM Access
impact: MEDIUM
impactDescription: ensures DOM is ready before access
tags: advanced, lifecycle, async, dom, updateComplete
---

## Await updateComplete for DOM Access

Use `updateComplete` promise to wait for component's DOM to be ready after property changes. Essential for accessing rendered elements programmatically.

**Basic usage:**

```typescript
@customElement('my-element')
class MyElement extends LitElement {
  @state() items: string[] = []

  async addItem(item: string) {
    this.items = [...this.items, item]

    // Wait for DOM to update
    await this.updateComplete

    // Now safe to access rendered elements
    const lastItem = this.renderRoot.querySelector('.item:last-child')
    lastItem?.scrollIntoView()
  }
}
```

**In tests:**

```typescript
const el = document.createElement('my-element')
document.body.appendChild(el)

el.someProperty = 'new value'
await el.updateComplete

// DOM now reflects the change
expect(el.shadowRoot?.querySelector('.result')?.textContent).toBe('new value')
```

**Chaining updates:**

```typescript
async performMultipleUpdates() {
  this.step = 1
  await this.updateComplete

  this.step = 2
  await this.updateComplete

  this.step = 3
  await this.updateComplete

  // All three renders complete
}
```

**Override getUpdateComplete for async work:**

```typescript
@customElement('my-element')
class MyElement extends LitElement {
  @query('child-element') child!: ChildElement

  protected override async getUpdateComplete() {
    const result = await super.getUpdateComplete()
    // Wait for child to also complete
    await this.child.updateComplete
    return result
  }
}
```

**When to use:**
- Accessing DOM after property changes
- Writing component tests
- Coordinating animations after render
- Scrolling to newly rendered elements

**When NOT to use:**
- In `render()` - use lifecycle methods instead
- For simple property access - just read the property
- When `firstUpdated` or `updated` callbacks suffice

Reference: https://lit.dev/docs/components/lifecycle/#updatecomplete

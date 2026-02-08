---
title: Use guard() for Expensive Template Sections
impact: MEDIUM
impactDescription: skips re-rendering unchanged sections
tags: rendering, guard, directive, optimization
---

## Use guard() for Expensive Template Sections

Use the `guard()` directive to prevent re-rendering expensive template sections when their dependencies haven't changed.

**Incorrect (recalculates on every render):**

```typescript
@customElement('chart-panel')
class ChartPanel extends LitElement {
  @property({ type: Array }) data: DataPoint[] = []
  @property() title = ''

  override render() {
    // Chart SVG regenerated on every render, even when only title changes
    return html`
      <h2>${this.title}</h2>
      <svg>
        ${this.data.map(point => html`
          <circle cx=${point.x} cy=${point.y} r="5"></circle>
        `)}
      </svg>
    `
  }
}
```

**Correct (guards expensive section):**

```typescript
import { guard } from 'lit/directives/guard.js'

@customElement('chart-panel')
class ChartPanel extends LitElement {
  @property({ type: Array }) data: DataPoint[] = []
  @property() title = ''

  override render() {
    return html`
      <h2>${this.title}</h2>
      ${guard([this.data], () => html`
        <svg>
          ${this.data.map(point => html`
            <circle cx=${point.x} cy=${point.y} r="5"></circle>
          `)}
        </svg>
      `)}
    `
  }
}
```

**Guard multiple dependencies:**

```typescript
@customElement('filtered-table')
class FilteredTable extends LitElement {
  @property({ type: Array }) rows: Row[] = []
  @property() sortColumn = ''
  @property() sortDirection: 'asc' | 'desc' = 'asc'
  @property() highlightedId = ''

  override render() {
    return html`
      ${guard([this.rows, this.sortColumn, this.sortDirection], () => {
        const sorted = this.getSortedRows()
        return html`
          <table>
            ${sorted.map(row => html`
              <tr class=${row.id === this.highlightedId ? 'highlighted' : ''}>
                ${Object.values(row).map(cell => html`<td>${cell}</td>`)}
              </tr>
            `)}
          </table>
        `
      })}
    `
  }
}
```

**When to use guard():**
- Complex SVG generation
- Large list rendering
- Expensive string processing
- Template sections that rarely change

**When NOT to use guard():**
- Simple templates (overhead not worth it)
- Frequently changing data
- When `willUpdate()` computation is more appropriate

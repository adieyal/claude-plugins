---
title: Lazy Property Initialization
impact: LOW
impactDescription: defers expensive computation until needed
tags: advanced, lazy, initialization, performance
---

## Lazy Property Initialization

Defer expensive initialization until the value is actually needed.

**Incorrect (initializes immediately):**

```typescript
@customElement('search-panel')
class SearchPanel extends LitElement {
  // Search index built immediately, even if search never used
  private searchIndex = buildSearchIndex(this.items)

  @property({ type: Array }) items: Item[] = []
}
```

**Correct (lazy initialization):**

```typescript
@customElement('search-panel')
class SearchPanel extends LitElement {
  @property({ type: Array }) items: Item[] = []
  @state() private query = ''

  private _searchIndex?: SearchIndex

  private get searchIndex(): SearchIndex {
    if (!this._searchIndex) {
      this._searchIndex = buildSearchIndex(this.items)
    }
    return this._searchIndex
  }

  // Invalidate when items change
  override willUpdate(changedProps: PropertyValues) {
    if (changedProps.has('items')) {
      this._searchIndex = undefined
    }
  }

  private search() {
    // Index only built when search is performed
    return this.searchIndex.search(this.query)
  }
}
```

**For async initialization:**

```typescript
@customElement('editor-panel')
class EditorPanel extends LitElement {
  private editorPromise?: Promise<Editor>

  private async getEditor(): Promise<Editor> {
    if (!this.editorPromise) {
      this.editorPromise = import('./heavy-editor.js')
        .then(mod => mod.createEditor(this.shadowRoot!))
    }
    return this.editorPromise
  }

  private async handleEdit() {
    const editor = await this.getEditor()
    editor.open()
  }
}
```

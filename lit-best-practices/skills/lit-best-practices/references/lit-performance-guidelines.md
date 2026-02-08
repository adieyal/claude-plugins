# Lit Best Practices

**Version 0.1.0**
January 2026

> **Note:**
> This document is mainly for agents and LLMs to follow when maintaining,
> generating, or refactoring Lit web component codebases. Humans
> may also find it useful, but guidance here is optimized for automation
> and consistency by AI-assisted workflows.

---

## Abstract

Comprehensive performance optimization guide for Lit web components, designed for AI agents and LLMs. Contains 50+ rules across 6 categories, prioritized by impact from critical (eliminating waterfalls, reducing bundle size) to incremental (advanced patterns). Based on official Lit documentation and cheat sheet with detailed explanations, real-world examples, and specific impact metrics to guide automated refactoring and code generation.

---

## Table of Contents

1. [Eliminating Waterfalls](#1-eliminating-waterfalls) — **CRITICAL**
   - 1.1 [Defer Await Until Needed](#11-defer-await-until-needed)
   - 1.2 [Promise.all() for Independent Operations](#12-promiseall-for-independent-operations)
   - 1.3 [Dependency-Based Parallelization](#13-dependency-based-parallelization)
   - 1.4 [Prevent Waterfall Chains in Data Fetching](#14-prevent-waterfall-chains-in-data-fetching)
   - 1.5 [Use Lit Task for Async Rendering](#15-use-lit-task-for-async-rendering)
2. [Bundle Size Optimization](#2-bundle-size-optimization) — **CRITICAL**
   - 2.1 [Avoid Barrel File Imports](#21-avoid-barrel-file-imports)
   - 2.2 [Dynamic Imports for Heavy Components](#22-dynamic-imports-for-heavy-components)
   - 2.3 [Defer Non-Critical Third-Party Libraries](#23-defer-non-critical-third-party-libraries)
   - 2.4 [Conditional Module Loading](#24-conditional-module-loading)
   - 2.5 [Preload Based on User Intent](#25-preload-based-on-user-intent)
3. [Reactive Updates](#3-reactive-updates) — **HIGH**
   - 3.1 [Use Context for Cross-Tree Data Sharing](#31-use-context-for-cross-tree-data-sharing)
   - 3.2 [Use hasChanged for Fine-Grained Updates](#32-use-haschanged-for-fine-grained-updates)
   - 3.3 [Use shouldUpdate() to Skip Renders](#33-use-shouldupdate-to-skip-renders)
   - 3.4 [Use Immutable Data Patterns](#34-use-immutable-data-patterns)
   - 3.5 [Batch Property Updates](#35-batch-property-updates)
   - 3.6 [Compute Derived State in willUpdate](#36-compute-derived-state-in-willupdate)
   - 3.7 [Use @state for Internal State](#37-use-state-for-internal-state)
   - 3.8 [Use Reactive Controllers for Reusable Logic](#38-use-reactive-controllers-for-reusable-logic)
   - 3.9 [Avoid Side Effects in render()](#39-avoid-side-effects-in-render)
4. [Rendering Performance](#4-rendering-performance) — **MEDIUM**
   - 4.1 [Use @query with Caching for Static Elements](#41-use-query-with-caching-for-static-elements)
   - 4.2 [Use Lit Virtualizer for Very Long Lists](#42-use-lit-virtualizer-for-very-long-lists)
   - 4.3 [Use CSS Shadow Parts for External Styling](#43-use-css-shadow-parts-for-external-styling)
   - 4.4 [Define Styles with Static styles Property](#44-define-styles-with-static-styles-property)
   - 4.5 [Use classMap and styleMap for Dynamic Styling](#45-use-classmap-and-stylemap-for-dynamic-styling)
   - 4.6 [Use when() and choose() for Conditionals](#46-use-when-and-choose-for-conditionals)
   - 4.7 [Choose map() vs repeat() for Lists](#47-choose-map-vs-repeat-for-lists)
   - 4.8 [Use ref() for DOM Element References](#48-use-ref-for-dom-element-references)
   - 4.9 [Use guard() for Expensive Template Sections](#49-use-guard-for-expensive-template-sections)
   - 4.10 [Use cache() for Switching Between Templates](#410-use-cache-for-switching-between-templates)
   - 4.11 [Use staticHtml for Static Template Parts](#411-use-statichtml-for-static-template-parts)
   - 4.12 [CSS content-visibility for Long Lists](#412-css-content-visibility-for-long-lists)
   - 4.13 [Animate SVG Wrapper Instead of SVG Element](#413-animate-svg-wrapper-instead-of-svg-element)
5. [JavaScript Performance](#5-javascript-performance) — **LOW-MEDIUM**
   - 5.1 [Batch DOM CSS Changes](#51-batch-dom-css-changes)
   - 5.2 [Build Index Maps for Repeated Lookups](#52-build-index-maps-for-repeated-lookups)
   - 5.3 [Cache Repeated Function Calls](#53-cache-repeated-function-calls)
   - 5.4 [Use Set/Map for O(1) Lookups](#54-use-setmap-for-o1-lookups)
   - 5.5 [Use toSorted() Instead of sort()](#55-use-tosorted-instead-of-sort)
   - 5.6 [Early Return from Functions](#56-early-return-from-functions)
   - 5.7 [Combine Multiple Array Iterations](#57-combine-multiple-array-iterations)
   - 5.8 [Cache Property Access in Loops](#58-cache-property-access-in-loops)
   - 5.9 [Cache Storage API Calls](#59-cache-storage-api-calls)
   - 5.10 [Hoist RegExp Creation](#510-hoist-regexp-creation)
6. [Advanced Patterns](#6-advanced-patterns) — **LOW**
   - 6.1 [Await updateComplete for DOM Access](#61-await-updatecomplete-for-dom-access)
   - 6.2 [Clean Up External Event Listeners](#62-clean-up-external-event-listeners)
   - 6.3 [Use @eventOptions for Passive Listeners](#63-use-eventoptions-for-passive-listeners)
   - 6.4 [Override scheduleUpdate() for Custom Timing](#64-override-scheduleupdate-for-custom-timing)
   - 6.5 [Lazy Property Initialization](#65-lazy-property-initialization)
   - 6.6 [Event Delegation for List Items](#66-event-delegation-for-list-items)

---

## 1. Eliminating Waterfalls

**Impact: CRITICAL**

Waterfalls are the #1 performance killer. Each sequential await adds full network latency. Eliminating them yields the largest gains.

### 1.1 Defer Await Until Needed

Move `await` operations into the branches where they're actually used to avoid blocking code paths that don't need them.

**Incorrect:**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId)

  if (skipProcessing) {
    return { skipped: true }
  }

  return processUserData(userData)
}
```

**Correct:**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) {
    return { skipped: true }
  }

  const userData = await fetchUserData(userId)
  return processUserData(userData)
}
```

### 1.2 Promise.all() for Independent Operations

When async operations have no interdependencies, execute them concurrently using `Promise.all()`.

**Incorrect (sequential, 3 round trips):**

```typescript
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
```

**Correct (parallel, 1 round trip):**

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
])
```

### 1.3 Dependency-Based Parallelization

For operations with partial dependencies, use `better-all` to maximize parallelism.

```typescript
import { all } from 'better-all'

const { user, config, profile } = await all({
  async user() { return fetchUser() },
  async config() { return fetchConfig() },
  async profile() {
    return fetchProfile((await this.$.user).id)
  }
})
```

### 1.4 Prevent Waterfall Chains in Data Fetching

Start independent operations immediately, even if you don't await them yet.

```typescript
async function loadDashboardData() {
  const sessionPromise = auth()
  const configPromise = fetchConfig()
  const session = await sessionPromise
  const [config, data] = await Promise.all([
    configPromise,
    fetchData(session.user.id)
  ])
  return { data, config }
}
```

### 1.5 Use Lit Task for Async Rendering

Use `@lit/task` to handle async data fetching with automatic loading, error, and success states.

```typescript
import { Task } from '@lit/task'

@customElement('user-profile')
class UserProfile extends LitElement {
  @property() userId!: string

  private _userTask = new Task(this, {
    args: () => [this.userId] as const,
    task: async ([userId]) => fetchUser(userId)
  })

  override render() {
    return this._userTask.render({
      pending: () => html`<loading-spinner></loading-spinner>`,
      error: (e) => html`<error-message>${e.message}</error-message>`,
      complete: (user) => html`<div>${user.name}</div>`
    })
  }
}
```

---

## 2. Bundle Size Optimization

**Impact: CRITICAL**

Reducing initial bundle size improves Time to Interactive and Largest Contentful Paint.

### 2.1 Avoid Barrel File Imports

Import directly from source files instead of barrel files.

**Incorrect:**

```typescript
import { Check, X, Menu } from 'lucide-react'
```

**Correct:**

```typescript
import Check from 'lucide-react/dist/esm/icons/check'
import X from 'lucide-react/dist/esm/icons/x'
```

### 2.2 Dynamic Imports for Heavy Components

Use dynamic imports to lazy-load large components.

```typescript
@customElement('code-panel')
class CodePanel extends LitElement {
  private _loadEditor = new Task(this, {
    task: async () => {
      await import('./monaco-editor.js')
      return true
    }
  })

  override render() {
    return this._loadEditor.render({
      pending: () => html`<div class="skeleton">Loading...</div>`,
      complete: () => html`<monaco-editor></monaco-editor>`
    })
  }
}
```

### 2.3 Defer Non-Critical Third-Party Libraries

Load analytics, logging, and error tracking after initial render.

```typescript
override async firstUpdated() {
  if (typeof window !== 'undefined') {
    const { Analytics } = await import('@vercel/analytics')
    const Sentry = await import('@sentry/browser')
    Sentry.init({ dsn: '...' })
  }
}
```

### 2.4 Conditional Module Loading

Load large modules only when a feature is activated.

```typescript
override updated(changedProps: PropertyValues) {
  if (changedProps.has('enabled') && this.enabled) {
    import('./heavy-feature.js').then(mod => mod.init())
  }
}
```

### 2.5 Preload Based on User Intent

Preload heavy bundles on hover/focus.

```typescript
private preload() {
  if (typeof window !== 'undefined') {
    void import('./monaco-editor.js')
  }
}

override render() {
  return html`
    <button @mouseenter=${this.preload} @focus=${this.preload}>
      Open Editor
    </button>
  `
}
```

---

## 3. Reactive Updates

**Impact: HIGH**

Optimizing when and how Lit components update reduces unnecessary re-renders.

### 3.1 Use Context for Cross-Tree Data Sharing

Use `@lit/context` to share data across component trees without prop drilling.

```typescript
import { createContext } from '@lit/context'
import { provide, consume } from '@lit/context'

// Define context
const themeContext = createContext<Theme>('theme')

// Provider
@customElement('my-app')
class MyApp extends LitElement {
  @provide({ context: themeContext })
  theme = new Theme()
}

// Consumer (any descendant)
@customElement('themed-button')
class ThemedButton extends LitElement {
  @consume({ context: themeContext, subscribe: true })
  theme?: Theme
}
```

### 3.2 Use hasChanged for Fine-Grained Updates

Control when property changes trigger updates.

```typescript
@property({
  type: Object,
  hasChanged: (newVal: User, oldVal: User) => {
    return newVal?.id !== oldVal?.id || newVal?.name !== oldVal?.name
  }
})
user?: User
```

### 3.3 Use shouldUpdate() to Skip Renders

Override `shouldUpdate()` to prevent renders when certain properties change.

```typescript
override shouldUpdate(changedProperties: PropertyValues): boolean {
  // Skip updates when only timestamp changes
  if (changedProperties.has('timestamp') && changedProperties.size === 1) {
    return false
  }
  return true
}
```

### 3.4 Use Immutable Data Patterns

Lit uses strict equality (`===`) by default. Always create new object/array references when updating.

```typescript
// Incorrect - mutation not detected
this.items.push(newItem)
this.requestUpdate()  // Must manually trigger

// Correct - new reference triggers update
this.items = [...this.items, newItem]
```

### 3.5 Batch Property Updates

Lit batches updates within the same microtask. Use a single state object for atomic updates.

```typescript
@state() private state = {
  data: undefined as Data | undefined,
  loading: false,
  error: undefined as Error | undefined
}

async loadData() {
  this.state = { ...this.state, loading: true }
  try {
    const data = await fetchData()
    this.state = { ...this.state, data, loading: false }
  } catch (e) {
    this.state = { ...this.state, error: e as Error, loading: false }
  }
}
```

### 3.6 Compute Derived State in willUpdate

Move expensive computations from `render()` to `willUpdate()`.

```typescript
private processedItems: Item[] = []

override willUpdate(changedProps: PropertyValues) {
  if (changedProps.has('items') || changedProps.has('filter')) {
    this.processedItems = this.items
      .filter(item => item.name.includes(this.filter))
      .toSorted((a, b) => a.name.localeCompare(b.name))
  }
}

override render() {
  return html`${this.processedItems.map(item => html`<li>${item.name}</li>`)}`
}
```

### 3.7 Use @state for Internal State

Use `@state` for internal component state and `@property` only for the public API.

```typescript
// Public API
@property({ type: String }) title = ''

// Internal state
@state() private isExpanded = false
@state() private loading = false
```

### 3.8 Use Reactive Controllers for Reusable Logic

Extract reusable stateful logic into reactive controllers.

```typescript
class FetchController<T> implements ReactiveController {
  data?: T
  loading = false

  constructor(host: ReactiveControllerHost, private fetcher: () => Promise<T>) {
    host.addController(this)
  }

  hostConnected() { this.refresh() }

  async refresh() {
    this.loading = true
    this.data = await this.fetcher()
    this.loading = false
  }
}

// Usage
private users = new FetchController(this, fetchUsers)
```

### 3.9 Avoid Side Effects in render()

The `render()` method should be a pure function. Put side effects in lifecycle methods.

| Side Effect | Where to Put It |
|-------------|-----------------|
| Fetch data | `willUpdate()`, `connectedCallback()`, Task |
| Dispatch events | `updated()`, event handlers |
| Focus elements | `firstUpdated()`, `updated()` |

---

## 4. Rendering Performance

**Impact: MEDIUM**

Optimizing the rendering process reduces the work the browser needs to do.

### 4.1 Use @query with Caching for Static Elements

Use the `@query` decorator with caching for elements that don't change.

```typescript
import { query } from 'lit/decorators.js'

@customElement('my-element')
class MyElement extends LitElement {
  // Caches result after first query
  @query('#input', true)
  input!: HTMLInputElement

  // Other query decorators
  @queryAll('button')
  buttons!: NodeListOf<HTMLButtonElement>

  @queryAsync('#dynamic')
  dynamicEl!: Promise<HTMLElement>
}
```

### 4.2 Use Lit Virtualizer for Very Long Lists

For lists with thousands of items, use `@lit-labs/virtualizer` to render only visible items.

```typescript
import '@lit-labs/virtualizer'

@customElement('my-element')
class MyElement extends LitElement {
  data = new Array(10000).fill('').map((_, n) => ({ text: `Item ${n}` }))

  render() {
    return html`
      <lit-virtualizer
        .items=${this.data}
        .renderItem=${(item: { text: string }) => html`<li>${item.text}</li>`}
      ></lit-virtualizer>
    `
  }
}
```

### 4.3 Use CSS Shadow Parts for External Styling

Expose elements for external styling with `part` attribute.

```typescript
// Component exposes parts
render() {
  return html`<button part="button"><slot></slot></button>`
}

// Consumer styles with ::part()
// fancy-button::part(button) { background: blue; }
```

### 4.4 Define Styles with Static styles Property

Use the static `styles` property for optimal CSS handling. Styles are processed once per class, not per instance.

```typescript
import { css, LitElement } from 'lit'

class MyElement extends LitElement {
  static styles = css`
    :host { display: block; }
    .container { padding: 16px; }
  `
}
```

### 4.5 Use classMap and styleMap for Dynamic Styling

Use `classMap` and `styleMap` directives for efficient dynamic styling.

```typescript
import { classMap } from 'lit/directives/class-map.js'
import { styleMap } from 'lit/directives/style-map.js'

override render() {
  const classes = { active: this.isActive, disabled: this.isDisabled }
  const styles = { width: `${this.progress}%`, backgroundColor: this.color }

  return html`
    <div class=${classMap(classes)} style=${styleMap(styles)}>
      <slot></slot>
    </div>
  `
}
```

### 4.6 Use when() and choose() for Conditionals

Use `when()` for binary conditions and `choose()` for multi-case switching.

```typescript
import { when } from 'lit/directives/when.js'
import { choose } from 'lit/directives/choose.js'

override render() {
  return html`
    ${when(this.user,
      () => html`<p>Welcome, ${this.user.name}!</p>`,
      () => html`<p>Please sign in</p>`
    )}

    ${choose(this.status, [
      ['pending', () => html`<span class="pending">Pending</span>`],
      ['active', () => html`<span class="active">Active</span>`],
      ['completed', () => html`<span class="done">Done</span>`]
    ], () => html`<span>Unknown</span>`)}
  `
}
```

### 4.7 Choose map() vs repeat() for Lists

Use `map()` for simple lists and `repeat()` with keys for lists that reorder.

```typescript
import { map } from 'lit/directives/map.js'
import { repeat } from 'lit/directives/repeat.js'

// Simple list (no reordering) - use map()
html`${map(this.items, item => html`<li>${item}</li>`)}`

// List with reordering/keying - use repeat()
html`${repeat(this.items, item => item.id, item => html`<li>${item.name}</li>`)}`
```

### 4.8 Use ref() for DOM Element References

Use `ref()` directive to get references to rendered elements.

```typescript
import { ref, createRef, Ref } from 'lit/directives/ref.js'

@customElement('focus-input')
class FocusInput extends LitElement {
  private inputRef: Ref<HTMLInputElement> = createRef()

  override render() {
    return html`<input ${ref(this.inputRef)} type="text" />`
  }

  private focusInput() {
    this.inputRef.value?.focus()
  }
}
```

### 4.9 Use guard() for Expensive Template Sections

```typescript
import { guard } from 'lit/directives/guard.js'

override render() {
  return html`
    <h2>${this.title}</h2>
    ${guard([this.data], () => html`
      <svg>${this.data.map(point => html`<circle cx=${point.x} cy=${point.y}></circle>`)}</svg>
    `)}
  `
}
```

### 4.10 Use cache() for Switching Between Templates

```typescript
import { cache } from 'lit/directives/cache.js'

override render() {
  return cache(this.activeTab === 'users'
    ? html`<user-list></user-list>`
    : html`<settings-form></settings-form>`
  )
}
```

### 4.11 Use staticHtml for Static Template Parts

```typescript
import { unsafeStatic, html as staticHtml } from 'lit/static-html.js'

private get tag() {
  return unsafeStatic(`h${this.level}`)
}

override render() {
  return staticHtml`<${this.tag}><slot></slot></${this.tag}>`
}
```

### 4.12 CSS content-visibility for Long Lists

```css
.message-item {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px;
}
```

### 4.13 Animate SVG Wrapper Instead of SVG Element

Wrap SVG in a `<div>` and animate the wrapper for hardware acceleration.

```typescript
override render() {
  return html`
    <div class="spinner-wrapper">
      <svg>...</svg>
    </div>
  `
}
```

---

## 5. JavaScript Performance

**Impact: LOW-MEDIUM**

Micro-optimizations for hot paths can add up to meaningful improvements.

### 5.1 Batch DOM CSS Changes

Use classes instead of individual style property changes.

### 5.2 Build Index Maps for Repeated Lookups

```typescript
const userById = new Map(users.map(u => [u.id, u]))
```

### 5.3 Cache Repeated Function Calls

Use module-level Maps for expensive pure functions.

### 5.4 Use Set/Map for O(1) Lookups

```typescript
const allowedIds = new Set(['a', 'b', 'c'])
items.filter(item => allowedIds.has(item.id))
```

### 5.5 Use toSorted() Instead of sort()

Avoid mutating arrays, especially reactive properties.

### 5.6 Early Return from Functions

Return early when result is determined.

### 5.7 Combine Multiple Array Iterations

Use single loop instead of multiple filter/map calls.

### 5.8 Cache Property Access in Loops

Cache deeply nested values before loops.

### 5.9 Cache Storage API Calls

Cache localStorage/sessionStorage reads in memory.

### 5.10 Hoist RegExp Creation

Create RegExp at module scope, not in render.

---

## 6. Advanced Patterns

**Impact: LOW**

### 6.1 Await updateComplete for DOM Access

Wait for `updateComplete` promise before accessing DOM after property changes.

```typescript
async addItem(item: string) {
  this.items = [...this.items, item]
  await this.updateComplete  // Wait for render
  const lastItem = this.renderRoot.querySelector('.item:last-child')
  lastItem?.scrollIntoView()
}
```

### 6.2 Clean Up External Event Listeners

Add external listeners in `connectedCallback`, remove in `disconnectedCallback` to prevent memory leaks.

```typescript
@customElement('resize-aware')
class ResizeAware extends LitElement {
  private _handleResize = () => {
    this.width = window.innerWidth
  }

  connectedCallback() {
    super.connectedCallback()
    window.addEventListener('resize', this._handleResize)
  }

  disconnectedCallback() {
    window.removeEventListener('resize', this._handleResize)
    super.disconnectedCallback()
  }
}
```

### 6.3 Use @eventOptions for Passive Listeners

Use passive listeners for scroll/touch handlers to improve performance.

```typescript
import { eventOptions } from 'lit/decorators.js'

@customElement('scroll-handler')
class ScrollHandler extends LitElement {
  @eventOptions({ passive: true })
  private _handleTouchStart(e: TouchEvent) {
    // Cannot call preventDefault() but better scroll perf
    console.log('Touch started')
  }

  render() {
    return html`<div @touchstart=${this._handleTouchStart}>...</div>`
  }
}
```

### 6.4 Override scheduleUpdate() for Custom Timing

Override `scheduleUpdate()` to customize when updates occur. Useful for deferring expensive updates.

```typescript
@customElement('expensive-component')
class ExpensiveComponent extends LitElement {
  protected override async scheduleUpdate(): Promise<void> {
    // Wait for next frame before updating
    await new Promise((resolve) => requestAnimationFrame(resolve))
    super.scheduleUpdate()
  }
}
```

**Use cases:**
- Expensive render operations
- Low-priority UI updates
- Rate-limiting frequent updates

### 6.5 Lazy Property Initialization

Defer expensive initialization with getters.

```typescript
private _expensiveValue?: ExpensiveType

get expensiveValue() {
  if (!this._expensiveValue) {
    this._expensiveValue = computeExpensiveValue()
  }
  return this._expensiveValue
}
```

### 6.6 Event Delegation for List Items

Use single delegated listener on parent instead of per-item listeners.

```typescript
override render() {
  return html`
    <ul @click=${this.handleClick}>
      ${this.items.map(item => html`<li data-id=${item.id}>${item.name}</li>`)}
    </ul>
  `
}

private handleClick(e: Event) {
  const target = e.target as HTMLElement
  const id = target.closest('li')?.dataset.id
  if (id) this.selectItem(id)
}
```

---

## References

1. https://lit.dev/docs/
2. https://lit.dev/docs/components/lifecycle/
3. https://lit.dev/docs/components/properties/
4. https://lit.dev/docs/components/styles/
5. https://lit.dev/docs/components/events/
6. https://lit.dev/docs/components/shadow-dom/
7. https://lit.dev/docs/templates/directives/
8. https://lit.dev/docs/data/context/
9. https://lit.dev/docs/data/task/
10. https://lit.dev/docs/composition/controllers/
11. https://lit.dev/blog/2025-02-03-lit-cheat-sheet/
12. https://github.com/lit/lit/tree/main/packages/labs/virtualizer
13. https://github.com/shuding/better-all

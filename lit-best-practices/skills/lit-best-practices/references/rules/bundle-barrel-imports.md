---
title: Avoid Barrel File Imports
impact: CRITICAL
impactDescription: 15-70% faster dev boot, 28% faster builds
tags: bundle, imports, barrel, tree-shaking
---

## Avoid Barrel File Imports

Import directly from source files instead of barrel files to avoid loading thousands of unused modules. **Barrel files** are entry points that re-export multiple modules (e.g., `index.js` that does `export * from './module'`).

Popular icon and component libraries can have **up to 10,000 re-exports** in their entry file. For many packages, **it takes 200-800ms just to import them**, affecting both development speed and production cold starts.

**Incorrect (imports entire library):**

```typescript
import { Check, X, Menu } from 'lucide-react'
// Loads 1,583 modules, takes ~2.8s extra in dev
// Runtime cost: 200-800ms on every cold start

import { Button, TextField } from '@vaadin/vaadin'
// Loads thousands of modules
```

**Correct (imports only what you need):**

```typescript
import Check from 'lucide-react/dist/esm/icons/check'
import X from 'lucide-react/dist/esm/icons/x'
import Menu from 'lucide-react/dist/esm/icons/menu'
// Loads only 3 modules (~2KB vs ~1MB)

import '@vaadin/button'
import '@vaadin/text-field'
// Loads only what you use
```

**For Lit icon libraries:**

```typescript
// Incorrect: barrel import
import { iconCheck, iconClose } from '@lion/icon/icons'

// Correct: direct imports
import '@lion/icon/define'
import { iconCheck } from '@lion/icon/icons/iconCheck.js'
import { iconClose } from '@lion/icon/icons/iconClose.js'
```

Direct imports provide 15-70% faster dev boot, 28% faster builds, 40% faster cold starts, and significantly faster HMR.

Libraries commonly affected: `lucide-react`, `@vaadin/*`, `@lion/*`, `@shoelace-style/shoelace`, `lodash`, `ramda`, `date-fns`, `rxjs`.

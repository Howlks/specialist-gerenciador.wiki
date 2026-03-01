# Framework Packs

7 framework-specific packs, each with specialized agents, lite agents, and skills tailored to the framework's patterns and conventions.

## Available Packs

| Pack | Stack | Key Patterns |
|------|-------|-------------|
| **Next.js** | App Router + TypeScript + Zustand | Server Components, RSC, Route Groups |
| **React** | React 18 + TypeScript + React Query | Functional components, TanStack Query, Zustand |
| **Vue 3** | Vue 3 + TypeScript + Pinia | Composition API, Pinia stores, Vue Router |
| **SvelteKit** | SvelteKit 2 + TypeScript | Runes, load functions, form actions |
| **Angular** | Angular 17+ Standalone + Signals | Standalone components, Signals, inject() |
| **Astro** | Astro 4+ Islands + Content Collections | Island architecture, content collections |
| **Nuxt** | Nuxt 3 + Auto-imports + Nitro | Auto-imports, Nitro server, useFetch |

## What Each Pack Includes

```
packs/[framework]/
├── agents/           # 4 full agents (builder, reviewer, doctor, migrator)
├── agents-lite/      # 4 lite agents (Haiku model)
├── skills/           # 12 framework-specific skills
├── ARCHITECTURE.md   # Architecture patterns and conventions
└── CLAUDE.md         # Framework-specific configuration
```

## Pack Detection

The CLI auto-detects your framework from `package.json`:

```bash
npx specialist-agent init
# Detects: "next" → installs Next.js pack
# Detects: "vue" → installs Vue 3 pack
# Detects: "svelte" → installs SvelteKit pack
```

## Architecture Patterns

Each pack enforces framework-specific architecture:

### Next.js
- App Router with Route Groups
- Server Components by default
- Server Actions for mutations
- Zustand for client state

### React
- Feature-based modules (`src/modules/`)
- TanStack Query for server state
- Zustand for client state
- Adapters for API transformation

### Vue 3
- Composition API (`<script setup>`)
- Pinia stores (no Vuex)
- Composables for shared logic
- TypeScript interfaces for props

### SvelteKit
- Load functions for data fetching
- Form actions for mutations
- Runes for reactivity
- TypeScript strict mode

### Angular
- Standalone components (no NgModules)
- Signals for state management
- inject() instead of constructor injection
- Typed reactive forms

### Astro
- Island architecture
- Content collections for structured content
- Minimal client-side JavaScript
- Framework-agnostic components

### Nuxt
- Auto-imports (no manual imports)
- Nitro server engine
- useFetch/useAsyncData for data
- Pinia for state management

---

**Next:** [[Agents]] | [[Skills]] | [[Configuration]]

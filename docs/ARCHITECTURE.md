# Architecture Reference — Create Website Canvas

Companion technical guide to [README.md](../README.md) detailing internal stores, layout resolution, pointer state management, and code export modules.

---

## 1. Canonical State Model (`src/store/canvasStore.ts`)

- **Flat Node Graph (`NodesById`):** Canvas elements live in a normalized `Record<string, CanvasNode>` dictionary; tree hierarchy uses `parentId` references and `children` arrays.
- **Multi-Page Router (`PagesById`):** Indexes per-page node graphs, metadata, and slugs cleanly.
- **Viewport & Breakpoints:** Tracks `panX`, `panY`, `zoom` (`10%–500%`), and responsive overrides across `desktop` (`1440px`), `tablet` (`768px`), and `mobile` (`375px`).
- **Bounded History (`HistoryStack`):** Coalesces continuous drag/resize ticks into discrete undoable steps with cyclic parent guards.

## 2. Persistence & Relative Geometry Solver

- **Storage Isolation (`src/services/editorPersistence.ts`):** Strips transient UI state (hover previews, menus), validates incoming schemas, runs sequential migrations, and isolates `localStorage` access.
- **Layout Fidelity (`src/utils/nodeResolver.ts`):**
  - `resolveNodeBox()` computes parent-relative coordinates (`isChildOfGroup`) to prevent nested double-offset rendering bugs.
  - `resolveNodeStyle()` and `resolveNodeContent()` normalize fills, strokes, borders, shadows, and media props per active breakpoint.
  - `getRenderTree()` constructs deterministic z-indexed render trees.

## 3. Auxiliary Zustand Stores

| Store File | Responsibility |
| :--- | :--- |
| `projectStore.ts` | Project CRUD, workspace switching, export metadata |
| `designTokenStore.ts` | Global color palettes, type scales, spacing, radii & shadows |
| `assetStore.ts` | Media upload, data-URL caching, asset selection |
| `componentStore.ts` | Reusable component master templates & instances |
| `commentStore.ts` | Canvas coordinate comment pins & resolution threads |
| `seoStore.ts` | Open Graph meta, canonical URLs, JSON-LD schema |
| `cmsStore.ts` | Content collections & dynamic node bindings |
| `ecommerceStore.ts` | Product catalog & shopping cart drawer state |
| `motionStore.ts` | Keyframe animation timelines & scroll/hover triggers |
| `localizationStore.ts` | Locale dictionaries (`en`, `es`, `fr`, `de`, `ja`) |
| `pluginStore.ts` | Plugin registry & webhook event handlers |
| `collaborationStore.ts` | Simulated multiplayer peer cursors & share modal state |
| `versionStore.ts` | Immutable project checkpoint snapshots & restore |

## 4. Pointer Machine, Exporters & Feature Flags

- **Pointer & Keyboard (`src/hooks/useCanvasPointer.ts`, `useKeyboard.ts`, `src/utils/snapping.ts`):** Handles `select`, `pan`, `draw-rect`, `draw-line`, `drag-node`, `resize-node`, and `rotate-node` with centerlines/edge snapping.
- **Export Pipeline (`src/utils/export*.ts`):** `exportSite.ts` (HTML5/CSS3), `exportReact.ts` (React 19 JSX), `exportNextjs.ts` (App Router), `exportTailwind.ts` (utility classes), and `exportZip.ts` (`JSZip`).
- **Scope Control (`src/config/productScope.ts`):** `getEnabledFeatures()` enables core MVP canvas tools while isolating extended Phase 2/3 modules (see [solid-product-roadmap.md](solid-product-roadmap.md)).

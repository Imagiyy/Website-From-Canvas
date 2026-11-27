# 🎨 Create Website Canvas

Browser-first visual website builder and canvas editor built with **React 19**, **TypeScript**, **Vite**, and **Zustand** — exporting zero-dependency **HTML5/CSS3**, **React 19**, **Next.js (App Router)**, and **Tailwind CSS** codebases.

[![Live Demo](https://img.shields.io/badge/Demo-Vercel%20Live-15803d?style=for-the-badge&logo=vercel)](https://website-from-canvas.vercel.app)
[![Stack](https://img.shields.io/badge/React%2019-TypeScript%20%7C%20Zustand-2563eb?style=for-the-badge&logo=react)](package.json)
[![Exporters](https://img.shields.io/badge/Export-HTML%20%7C%20React%20%7C%20Next.js%20%7C%20Tailwind-0f766e?style=for-the-badge)](#key-features)
[![License](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](#license--contact)

```mermaid
flowchart LR
    UI["Toolbar, Interactive Canvas<br/>Layers & Inspector"] <--> Pointer["Pointer Machine<br/>(useCanvasPointer.ts)"]
    Pointer <--> Store["Canonical Zustand Store<br/>(canvasStore.ts)"]
    Store <--> Solver["Relative Geometry Solver<br/>(nodeResolver.ts)"]
    Store --> Export["Code Exporters<br/>HTML · React · Next.js · Tailwind · ZIP"]
```

---

## ⚡ Quickstart

Prerequisites: **Node.js >= 18** and **npm >= 9**.

```bash
git clone https://github.com/Imagiyy/Website-From-Canvas.git
cd Website-From-Canvas
npm install
npm run dev      # Starts Vite dev server at http://localhost:5173
```

---

## 🌟 Key Features

- **Infinite Visual Canvas & Breakpoints:** Smooth pan/zoom (`10%–500%`), Desktop (`1440px`) / Tablet (`768px`) / Mobile (`375px`) frames, pixel rulers, alignment guides, and nested layer tree management.
- **20+ Modular Node Types:** Shapes/vectors (`RectNode`, `StarNode`, `PathNode`, boolean ops), rich text/media, grouped containers/sections, form controls, navigation bars, data displays, and overlays.
- **Zero-Dropped-Property Exporters:** Compile canvas trees directly into semantic **HTML5/CSS3**, **React 19 + TS**, **Next.js App Router**, **Tailwind CSS**, JSON project backups, SVG/PNG snapshots, or full **JSZip** archives.
- **Canonical State & Geometry Parity:** Single source of truth in `canvasStore.ts` paired with pure parent-relative box math (`nodeResolver.ts`) preventing nested offset drift during export.
- **Design System & Extensions:** Global design tokens, reusable master components, asset manager, SEO metadata editor, pin comments, and bounded undo/redo snapshots.

---

## 📜 Scripts & Verification

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start local Vite dev server with HMR (`http://localhost:5173`) |
| `npm run build` | Type-check (`tsc -b`) and build production bundle into `dist/` |
| `npm run preview` | Preview built production bundle locally |
| `npm run lint` | Run fast static lint checks via `oxlint` |
| `npx tsx src/utils/runFidelityTest.ts` | Verify parent-child relative coordinate export parity |

<details>
<summary>⌨️ Canvas shortcuts, node catalog, and repository layout</summary>

### Keyboard Shortcuts
- `Space + Drag` / `Middle Click`: Pan canvas · `Cmd/Ctrl + Wheel`: Zoom (`10%–500%`)
- `Cmd/Ctrl + Z` / `Cmd/Ctrl + Shift + Z`: Undo / Redo
- `Cmd/Ctrl + G` / `Cmd/Ctrl + Shift + G`: Group / Ungroup nodes
- `Arrow Keys` / `Shift + Arrow`: Nudge `1px` / `10px` · `Delete`: Remove selection · `Esc`: Clear selection

### Supported Node Families
- **Vectors & Shapes:** `RectNode`, `CircleNode`, `StarNode`, `PolygonNode`, `LineNode`, `CurveNode`, `PathNode`, `Shape3DNode`
- **Text & Media:** `TextNode`, `ImageNode`, `EmbedNode`, `IconNode`
- **Containers & UI:** `GroupNode`, `LayoutActionNode`, `PageSectionNode`, `FormControlsNode`, `NavWayfindingNode`, `DataDisplayNode`, `FeedbackOverlayNode`

### Repository Layout
```text
Website-From-Canvas/
├── docs/
│   ├── ARCHITECTURE.md            # Canonical state, stores, pointer machine & exporters
│   └── solid-product-roadmap.md   # Layered product scope & MVP remediation plan
├── public/                        # Static favicon & icons
├── src/
│   ├── components/                # Canvas, Toolbar, LayerPanel, PropertyPanel, ExportModal, nodes/
│   ├── config/productScope.ts     # MVP feature flags
│   ├── hooks/                     # useCanvasPointer.ts & useKeyboard.ts
│   ├── services/                  # editorPersistence.ts & editorState.ts
│   ├── store/                     # canvasStore.ts + auxiliary Zustand stores
│   ├── types/canvas.ts            # Node, geometry, style & page contracts
│   └── utils/                     # nodeResolver.ts, export{Site,React,Nextjs,Tailwind,Zip}.ts
├── package.json
└── vite.config.ts
```

</details>

> 📖 **Deep Technical Reference:** For full details on the canonical Zustand state graph, auxiliary store ecosystem, relative layout solver, and roadmap phases, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/solid-product-roadmap.md`](docs/solid-product-roadmap.md).

---

## 📄 License & Contact

Open-source under the **MIT License**.

- **Live Web App:** [website-from-canvas.vercel.app](https://website-from-canvas.vercel.app)
- **Issues & Feedback:** [GitHub Issues](https://github.com/Imagiyy/Website-From-Canvas/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)

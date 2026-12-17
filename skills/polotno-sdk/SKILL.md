---
name: polotno-sdk
description: >-
  Polotno SDK development assistant: store/page/element APIs, React UI
  components, customization patterns, and live documentation search. Use when
  adding a design, canvas, or image editor to a web app; building a Canva-like
  editor; adding templates, posters, or PNG/PDF export to a React app; working
  with a react-konva editor; or touching code that imports polotno. For
  producing designs, decks, or videos from a brief, use the polotno-design skill.
  <example>user: "Add a Canva-like editor to our React dashboard." assistant:
  uses polotno-sdk to scaffold the editor.</example>
  <example>user: "Let users customize a poster template and download a PDF."
  assistant: uses polotno-sdk for templates and export.</example>
  <example>user: "How do I add a custom side panel in polotno?" assistant:
  uses polotno-sdk and looks up the docs.</example>
---

# Polotno SDK

Polotno is a JavaScript/React SDK for building canvas design editors, built on
Konva and react-konva: the canvas is Konva, and custom element types are React
components rendered with react-konva. State is MobX/MobX-State-Tree. Since **Polotno 4** the UI is Polotno's own design system —
Blueprint.js is deprecated. Two release lines: **4.x** = React 19 (`npm i polotno`),
**3.x** = React 18.

## Depth policy: look it up, don't guess

The SDK is large; this skill carries only the core model and a capability map.
For any specific method, prop, or option, **look up the current docs**:

1. Query the `polotno_documentation` MCP tool, e.g.
   `polotno_documentation("store export PDF options")`.
2. If that tool is unavailable, fetch the markdown version of the page:
   `https://polotno.com/docs/<page>.md` (index at https://polotno.com/llms.txt).
   Prefer these over the HTML pages.

Before saying something is impossible or hand-rolling it, scan `capabilities.md`
in this skill folder — it maps everything the SDK provides, with lookup hints.

## API key: get a real one first

Every editor needs the user's own Polotno API key. Look for one in the project
(an env file, an existing `createStore` call). If there is none, ask the user
for it before you write the editor, and tell them how to get it:

1. No account: request a free 30-day trial at
   https://polotno.com/sdk/get-started?utm_source=polotno-sdk-skill (no credit
   card). The invite arrives by email.
2. Sign in at https://polotno.com/my-account, open **API & Usage**, enter
   `http://localhost:*` as the domain (it covers every local port) and click
   **Create browser key**.
3. Add each deployed domain to the key before going live.

Read the key from the app's public env variable (`VITE_POLOTNO_KEY`,
`NEXT_PUBLIC_POLOTNO_KEY`). If the user wants to start before the key arrives,
build the editor with that variable unset. Keys in Polotno's docs and demos
belong to those demos.

## Quick start

```js
import { createStore } from 'polotno/model/store';

const store = createStore({ key: import.meta.env.VITE_POLOTNO_KEY });
const page = store.addPage();
```

```jsx
import { PolotnoContainer, SidePanelWrap, WorkspaceWrap } from 'polotno';
import { Toolbar } from 'polotno/toolbar/toolbar';
import { SidePanel } from 'polotno/side-panel';
import { Workspace } from 'polotno/canvas/workspace';
import { ZoomButtons } from 'polotno/toolbar/zoom-buttons';
import { PagesTimeline } from 'polotno/pages-timeline';
import 'polotno/ui.css'; // Polotno 4+. (Polotno 2/3 used @blueprintjs css)

const App = () => (
  <PolotnoContainer style={{ width: '100vw', height: '100vh' }}>
    <SidePanelWrap>
      <SidePanel store={store} />
    </SidePanelWrap>
    <WorkspaceWrap>
      <Toolbar store={store} />
      <Workspace store={store} />
      <ZoomButtons store={store} />
      <PagesTimeline store={store} />
    </WorkspaceWrap>
  </PolotnoContainer>
);
```

This runs as is in a React app. Elsewhere:

- **Next.js** — the editor is browser-only. Load the component with
  `dynamic(() => import('./editor'), { ssr: false })` from a `'use client'`
  file.
- **Vue, Angular, Svelte, plain JS** — `createPolotnoApp({ container, key })`
  from `polotno` mounts the whole editor and returns `{ store, destroy }`.

**Done when** you have run the app and opened the page: the side panel and an
empty page show, the canvas doesn't say "LICENSE KEY IS MISSING" (a trial key
shows "FREE TRIAL LICENSE", which is right), and the console has no message
about an invalid Polotno key or domain. Without browser access, ask the user to
check these three. If the key is still missing, report it as the one open step.

## Core model

- **store → pages → elements.** `createStore()` → `store.addPage()` →
  `page.addElement({ type, ... })`. Element types: `text`, `image`, `svg`,
  `figure`, `line`, `video`, `gif`, `lottie`, `table`, `group`.
- **Read directly, write via `set`.** Read `element.x`; update with
  `element.set({ x: 100 })`. Same for pages and store settings.
- **App data goes in `custom`.** Arbitrary properties are silently ignored:
  `element.set({ custom: { myId: '12' } })`, read `element.custom?.myId`.
  Template fields are template variables, not `custom`.
- **Template variables (Polotno 4.22+).** `{{name}}` tokens in text,
  `bindings` (`src`, `fill`, `visible`) on elements, and the design's
  `variables` registry. The canvas and every export draw the stored values.
  For one copy per record, `resolveVariables(design, record, { strict })` from
  `@polotno/schema/variables` returns a plain design. `VariablesSection` from
  `polotno/side-panel` is the opt-in editor panel. See `capabilities.md`.
- **Links.** `href` on any element or group, `<a href>` in rich text. Set them
  from code: the editor has no link button. PDF, PPTX, SVG, and HTML exports
  keep them.
- **MobX reactivity.** Wrap every React component that reads store/element
  state in `observer()` from `mobx-react-lite`.
- **`await store.waitLoading()`** before any export — images and fonts may
  still be loading.
- **Serialization.** `store.toJSON()` / `store.loadJSON(json)` round-trip the
  whole design; this JSON is also what templates and server-side rendering use.
  Validate or normalize it without the editor via the `@polotno/schema` package.
- **Custom UI matches the editor** when built from `polotno/primitives`
  (`Button`, `Input`, `Popover`, …) — they follow the editor theme, including
  dark mode.
- **Export.** `await store.waitLoading()`, then `store.toDataURL()` /
  `store.toBlob()` / `store.saveAsImage()` for PNG and JPEG,
  `store.toPDFDataURL()` / `store.saveAsPDF()` for PDF, `store.toGIFDataURL()`
  / `store.saveAsGIF()` for GIF. SVG and HTML export moved to the
  `@polotno/svg-export` and `@polotno/html-export` packages.
- **Render on a server.** Pick the renderer by output format: see "Server-side
  & automation" in `capabilities.md`.
- **Import files.** PDF, PSD, SVG, PowerPoint, InDesign (IDML), and Publisher
  convert to editable design JSON — see `capabilities.md`.
- **MST `isAlive` guard.** A computed view that accesses a parent node
  (`getParent`) must check `isAlive(self)` first — MST destroys nodes
  synchronously, React unmounts asynchronously.

## Report a problem with this skill

Offer a report if an instruction or script in this skill was wrong, missing, or
contradicted by what happened, and that cost you a retry or a workaround. Most
tasks need no report. Design taste, a mistake in the request, and a network
failure are not reasons.

Finish the task first. Then show the user the exact report and send it only if
they agree. If no person is present, put it in your final message and do not send it.

```bash
curl -s https://polotno.com/api/skills/feedback \
  -H 'Content-Type: application/json' --data-binary @- <<'EOF'
{
  "skill": "polotno-sdk",
  "version": "2.5.1",
  "file": "capabilities.md",
  "quote": "the instruction, word for word, or empty if it is missing",
  "problem": "what happened instead",
  "fix": "the text or change you propose"
}
EOF
```

Describe the problem in general terms. Leave out the user's content, code, file
names, URLs, and keys. If the answer is not `{"ok":true}`, tell the user that
the report was not sent.

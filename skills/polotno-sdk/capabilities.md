# Polotno SDK — capability map

What the SDK provides, area by area. Breadth, not depth: use this to know a
feature exists, then look up details via the `polotno_documentation` MCP tool
(or https://polotno.com/docs). Each section ends with an example lookup query.

## Editor UI components

`PolotnoContainer` + `SidePanelWrap`/`WorkspaceWrap` layout; `Workspace`
(canvas), `Toolbar`, `SidePanel`, `PagesTimeline`, `ZoomButtons`. Each is
independently replaceable — you can use only the canvas and build the rest.
*Ask: "Workspace component props".*

## Side panel customization

- Compose `sections` from `DEFAULT_SECTIONS` plus your own `{ name, Tab, Panel }`
  sections; `SectionTab` for tabs, `defaultSection` to control the initial one.
- `ImagesGrid` + `useInfiniteAPI` for image/template lists from your backend;
  custom images panel, upload panel (default upload is base64-only — production
  apps should implement their own), background panel, resize panel.
- Hide/remove default sections; built-in hidden panels: `effects`, `animation`,
  `image-clip` (`store.openSidePanel(name)`).
*Ask: "custom side panel section" or "upload panel backend".*

## Toolbar, tooltip, workspace chrome

Override or add toolbar controls per element type via the `components` prop;
customize the floating tooltip; style canvas chrome (selection rect, snap/
distance guides, transformer, page controls) via `Workspace` props. The
`PagesTimeline` is not customizable — remove it and build your own if needed.
*Ask: "toolbar components override" or "workspace canvas styling props".*

## Theming

`import 'polotno/ui.css'`; recolor via CSS variables (`--primary`, `--radius`, …
or `--pn-*` to scope to the editor only); dark mode via `dark` class or
`data-polotno-theme="dark"`; prebuilt themes (`polotno/themes/*.css`); stable
`polotno-*` CSS selectors; `setIcons()` to swap any editor icon;
`polotno/primitives` for building matching custom UI.
*Ask: "theme CSS variables dark mode".*

## Store & data

- Pages: add, clone, select, reorder, delete; per-page size, background,
  `duration` (for video), bleed with per-side overrides.
- Canvas size: `store.setSize(w, h, useMagicResize)` — magic resize rescales
  content; units (`px/pt/mm/cm/in`) + dpi for print UI.
- Selection (`selectedElements`, `selectElements`), grouping, z-order,
  `getElementById`, `deleteElements`.
- History: `store.history.undo()/redo()`, `canUndo/canRedo`.
- Roles: `store.setRole('user' | 'admin' | 'viewer')` for read-only or admin UIs.
- Tools: `store.setTool('draw')` freehand drawing with stroke options.
- UI state: open side panels, zoom (`setScale`), rulers, bleed, distance guides.
*Ask: "store API <topic>".*

## Elements

Common: position/size/rotation/opacity, effects (shadow, blur, brightness),
locking flags (`draggable`, `contentEditable`, `styleEditable`, `resizable`,
`removable` → computed `element.locked`), `alwaysOnTop`, `showInExport`.

- **text** — fonts, align, spacing, stroke, background; rich text (Polotno 4):
  font family/size/style per fragment; `toggleEditMode()`; per-element sizing
  (`textOverflow: 'fit'`, `maxLines`, `minFontSize`, `maxFontSize`). Note:
  `placeholder` text renders in exports too — fill or remove before exporting.
- **image** — smart crop (`cropX/Y/Width/Height`), `fit`/`focus` auto-crop
  (see Template variables), `clipSrc` masks/frames, borders, corner radius,
  flips, filters; `toggleCropMode()`.
- **svg** — recolor via `replaceColor()` / `colorsReplace`, `resetColors()`.
- **figure** — shapes via `subType` (rect, circle, star, …), fill/stroke/radius.
- **line** — dash patterns, arrow heads.
- **video** — trim (start/end), behaves as a normal layer.
- **lottie** — plays a Lottie animation; `src` is a URL or data URL of a
  `.json` Lottie or a `.lottie` file. Image element properties, `keepRatio:
  true` by default, no `duration`: it loops from the moment the element enters.
  Plays in the editor preview and renders in GIF/MP4 export (browser,
  polotno-node, Cloud Render API). `@polotno/image-export` does not draw it.
- **gif**, **table**, **group** (groups can own animations in Polotno 4).
*Ask: "text element properties" or "image crop clipSrc".*

## Template variables & links

Polotno 4.22+ and `@polotno/schema` 0.14+. `custom` stays for the app's own
data.

- **Tokens** — `{{name}}` in plain or rich text and in table cells; the value
  takes the token's style. A dotted name reads nested data (`{{user.city}}`).
- **Bindings** — `bindings: { src }` on image, video, svg, gif; `{ fill }` on
  text, figure; `{ visible }` on any element or group. `bindings: {}` unbinds.
- **Registry** — `design.variables`, `store.variables`,
  `store.setVariables([...])` (undoable): `name`, `label`, `description`,
  `required`, `default`, and `value`, which the canvas and every export draw.
  The type comes from usage.
- **Fit** — `fit: 'cover' | 'contain'` and `focus: { x, y }` (0–1) on image,
  gif, video, lottie: every renderer crops each new source when it draws.
  Setting a crop removes `fit`.
- **Editor UI** — `VariablesSection` from `polotno/side-panel` is opt-in:
  `sections={[...DEFAULT_SECTIONS, VariablesSection]}`. Once the design
  declares a variable, a selected text's tooltip inserts tokens
  (`TextVariables`).
- **Fill from data** — `@polotno/schema/variables`, browser and Node.
  `resolveVariables(design, record, { strict })` returns `{ design, issues }`:
  a plain design (values in place, no bindings, no registry) and
  `missing-required`, `type-mismatch`, or `unknown-key` issues; `strict: true`
  throws `VARIABLES_INVALID`. A missing value keeps its token. Pass the filled
  design to any renderer; a Cloud Render job takes `variables` and `strict`
  instead. `getVariables(design)` lists each variable with `type`, `declared`,
  and `usages`, for forms and CSV headers, with `orphan` and `mixed-types`
  issues.
- **Links** — `href` on any element or group: `https:`, `mailto:`, `tel:`, or
  `#<pageId>`. `<a href>` links words in rich text, and a token inside it
  resolves. Set links from code: the editor has no link button. PDF, PPTX,
  SVG, HTML, and email exports keep them; images and video have none.
*Ask: "template variables resolveVariables" or "links href export".*

## AI image tools

The image toolbar's **AI edit** menu runs Expand, Generative fill (replace or
remove an object) and Upscale on the selected image, next to Remove background.
The SDK does the canvas work: frames, selections, pixel preparation, progress,
one undo step, cancellation. Two ways to power them, mixable per tool:

- **Polotno AI**, Polotno's optional paid API, runs the models and charges each
  image to a prepaid balance. The app's server mints short-lived tokens with a
  server key. In `polotno/config`, `setTokenFunc` returns a token and
  `setAiTools([...])` lists the tools that show (none by default);
  `'ai.image.generate'` adds the side panel's AI tab (`AiSection`, part of
  `DEFAULT_SECTIONS`). `setAiModels(tool, ids)` picks models. Results go
  through `setUploadFunc`; refusals reject with `FETCH_FAILED` and
  `details.apiCode`.
- **Your own provider**: `setExpandFunc`, `setReplaceObjectFunc`,
  `setRemoveObjectFunc`, `setUpscaleFunc`, `setRemoveBackgroundFunc`. A handler
  wins over Polotno AI.
*Ask: "polotno ai setup" or "ai image tools own provider".*

## Import

`store.loadJSON()`; SVG import, PDF import, PSD import, PPTX import (convert
files into editable designs).

- **PPTX (PowerPoint)** — `@polotno/pptx-import`, browser and Node.js 22.13+:
  `await pptxToJson({ pptx, onWarning })` takes an `ArrayBuffer` or
  `Uint8Array` and returns design JSON for `store.loadJSON()`. One page per
  slide (px at 96 dpi); shapes, text, pictures, tables, and 2-D charts arrive
  as separate editable elements. Media and embedded fonts are inlined as data
  URLs, so designs can get large.
- Limits: animations, transitions, and speaker notes are not imported; other
  chart types become a picture or placeholder; fonts may be substituted. No
  size limits or zip-bomb guard — cap untrusted uploads yourself.
- The import succeeds when a feature is approximated or dropped: each one is
  reported to `onWarning` as `{ code, message, details }` (`FONT_SUBSTITUTED`,
  `MEDIA_EXTERNAL`, …). A file that cannot be read rejects with
  `IMPORT_FAILED` and `details.reason`: `corrupt`, `truncated`, `unsupported`
  (includes a legacy `.ppt`), or `password-required`.
*Ask: "PPTX import warnings" or "PSD import".*

## Export

- Images: `toDataURL()`, `toBlob()` (faster), `saveAsImage()`; `pixelRatio`
  for resolution, `pageId` for one page, JPEG/PNG.
- PDF: `toPDFDataURL()`, `saveAsPDF()` — dpi, bleed + crop marks, units.
- Animation/video: GIF export, MP4 video export in the browser
  (`@polotno/video-export`) and in polotno-node, audio mixed in.
- Also HTML, SVG, PPTX (PowerPoint) export (`@polotno/pptx-export`; the
  reverse direction is `@polotno/pptx-import`, see Import).
- Outside the browser editor: see "Server-side & automation" for which
  renderer to use.
*Ask: "export PDF bleed crop marks" or "video export mp4".*

## Design format & validation

Every design is plain JSON (`store.toJSON()` ⇄ `store.loadJSON()`) — the Design
Format, currently schemaVersion 5. A missing `schemaVersion` means the oldest
format, so `loadJSON` migrates the file and rewrites values. The
**`@polotno/schema`** package works with
it without the editor (DOM-free — servers, edge functions, LLM pipelines):
`validateDesign(json, { mode: 'partial' | 'canonical' })` returns
`{ valid, errors: [{ path, message }] }`; `normalizeDesign(partial)` fills
defaults; TypeScript types (`Design`, `TextElement`, …); and a published
`design.schema.json` to use as an LLM structured-output schema, validating
generated designs before `loadJSON` or server rendering.
*Ask: "schema package validate design".*

## Server-side & automation

Which renderer, by output:

- PNG or JPEG → `@polotno/image-export`.
- PNG or JPEG that must show video frames or Lottie → `polotno-node`.
- Raster PDF, GIF, or MP4 → `polotno-node`.
- Vector PDF → `@polotno/pdf-export`. PPTX → `@polotno/pptx-export`. Neither
  needs a browser.
- No servers to run → Cloud Render API.

- **`@polotno/image-export`** — PNG/JPEG from design JSON with no headless
  browser (draws with Skia), Node.js 22.13+ and browser:
  `jsonToImage(json, 'page.png', { key })`, `jsonToImageBytes(json)`,
  `jsonToImageBlob(json)`. One call renders one page (`pageId`, default first).
  Faster than polotno-node for stills, with less memory. Needs outbound network
  (assets, Google Fonts). Does not draw video frames (border only) or Lottie
  (left out); both are reported through `onWarning`. For user-supplied JSON
  set `blockPrivateNetwork: true` or a `fetchGuard`.
- **polotno-node** — headless Chromium rendering in Node.js: PNG, JPEG,
  raster PDF, GIF, MP4, with video and Lottie drawn. `createInstance({ key })`,
  `jsonToImageBase64(json)`, `jsonToGIFBase64`, `jsonToVideoFile` (MP4),
  `instance.run()` for arbitrary store code; errors carry structured codes
  (`IMAGE_FAILED`, `FONT_FAILED`, `DESIGN_INVALID`).
- **Cloud Render API** — managed HTTP rendering of Polotno JSON to PNG, JPEG,
  PDF, GIF, MP4, PPTX; no infrastructure, batch-friendly. Lottie renders in
  GIF and MP4 output.
- **Templates library pattern** — designs are just JSON: save `store.toJSON()`
  as templates, render previews server-side, list them in a custom side panel,
  `loadJSON()` on click.
*Ask: "image-export options", "polotno-node options" or "cloud render api".*

## Animations, video & audio

Schema-driven enter, exit, and loop animations on any element, including text
presets by letter, word, or line (duration, delay, easing, per-preset options);
group animations, page `duration`, playback control (`store.play()`,
`setCurrentTime`), global timeline UI, audio tracks
(`store.addAudio({ src, volume, delay, startTime, endTime })`). A `lottie`
element plays in the preview and in GIF and video export, looping from the
moment it enters, as a video does.
*Ask: "animations api" or "audio support".*

## Fonts

Google Fonts built in (list is customizable); design fonts (stored in JSON) vs
global fonts (`addGlobalFont`) for app-wide brand fonts; font upload config;
server-side font notes for rendering consistency.
*Ask: "custom fonts global vs design".*

## Configuration & assets

Editor configuration: upload handling, translations/localization, color
presets, Google Fonts list; asset loading behavior (timeouts, error handling,
CORS); image downscaling quality.
*Ask: "editor configuration" or "asset loading".*

## Frameworks & environments

React 19 (4.x) / React 18 (3.x); Next.js (client components), Vue, Angular,
frameworkless/non-React usage, iOS Swift (WebView), drop-in `createDemoApp`
/ Polotno Button; Polotno 4 migration guide (Blueprint → new UI).
*Ask: "next.js integration" or "polotno 4 migration".*

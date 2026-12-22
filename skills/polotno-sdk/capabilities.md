# Polotno SDK — capability map

What the SDK provides, area by area. Breadth, not depth: use this to know a
feature exists, then look up details via the Polotno MCP server's `search_docs` and `get_doc`
(or https://polotno.com/docs). Each section ends with an example lookup query.

## Editor UI components

`PolotnoContainer` + `SidePanelWrap`/`WorkspaceWrap` layout; `Workspace`
(canvas), `Toolbar`, `SidePanel`, `PagesTimeline`, `ZoomButtons`. Each is
independently replaceable — you can use only the canvas and build the rest.
For custom React controls that read store or element state, use `observer()`
from `mobx-react-lite` so the controls update with the design.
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
- **Canvas size.** `store.setSize(w, h, true)` rescales the current layout.
  For format presets, test a round trip. Repeated resizes can shrink the
  artwork. Keep an editable master or position each format separately.
  For print, set units (`px/pt/mm/cm/in`) and dpi.
- Selection (`selectedElements`, `selectElements`), grouping, z-order,
  `getElementById`, `deleteElements`.
- History: `store.history.undo()/redo()`, `canUndo/canRedo`.
- **New project.** When reusing a store, verify that old audio, metadata
  and undo history are gone. `store.clear()` can leave audio behind.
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
  a plain design for any renderer, and what was missing or mistyped. Each
  record replaces stored variable values. Include required fields on every
  row, even if they have defaults. Defaults can cover omitted optional
  fields such as a shared brand color. With `strict: true`, missing required
  fields or type mismatches throw `VARIABLES_INVALID`. A Cloud
  Render job takes `variables` and `strict` instead.
- **Forms and CSV headers.** `getVariables(design).variables` can include
  unused entries. To show only active fields, filter by `usages.length > 0`.
  Strict mode still checks unused required fields. If checkout should ignore
  them, filter the registry on a copy of the design before resolving.
- **Links** — `href` on any element or group: `https:`, `mailto:`, `tel:`, or
  `#<pageId>`. `<a href>` links words in rich text, and a token inside it
  resolves. Set links from code: the editor has no link button. PDF, PPTX,
  SVG, HTML, and email exports keep them; images and video have none.
*Ask: "template variables resolveVariables" or "links href export".*

## AI tools

The SDK has the UI for these and does the canvas work: selections, pixel
preparation, progress, cancellation, one undo step.

- **AI edit** menu, on a selected image: Edit objects (move, rewrite, recolor,
  remove, or extract text and objects), Generative fill (replace or remove),
  Expand, Upscale, Vectorize, Separate layers (a flat image becomes editable
  layers), Remove background.
- **AI tab** in the side panel (`AiSection`, part of `DEFAULT_SECTIONS`):
  Image; with `setAnimationsEnabled(true)` from `polotno/config` also Video,
  Audio (music, voice-over, sound scenes), and Animate (animates the page).
- **AI write** for text: free, needs only a valid key.

Two ways to power them, mixable per tool, all set in `polotno/config`:

- **Polotno AI**, Polotno's paid API, charges a prepaid balance. The app's
  server mints short-lived tokens with a server key, and `setTokenFunc` gives
  them to the editor; a browser key can't pay. Without tokens a click answers
  "not set up yet". The tools show while the account has Polotno AI on (My
  account → **Polotno AI**); `setAiTools([...ids])` picks them in code instead
  (`AI_PRODUCTS` lists the ids, `[]` hides all). `setAiModels(tool, ids)` picks
  models. Results go through `setUploadFunc`. Refusals reject with
  `FETCH_FAILED` and `details.apiCode`.
- **Your own provider**: one handler per tool, such as `setExpandFunc`,
  `setGenerateImageFunc`, `setSeparateLayersFunc`, or `setRemoveBackgroundFunc`.
  A handler shows its tool and wins over Polotno AI.
*Ask: "polotno ai setup" or "ai image tools own provider".*

## Import

Each importer turns a file into editable design JSON for `store.loadJSON()`:

| Source | Package | Function |
| --- | --- | --- |
| PowerPoint `.pptx` | `@polotno/pptx-import` | `pptxToJson({ pptx })` |
| InDesign `.idml` | `@polotno/idml-import` | `idmlToJson({ idml })` |
| Publisher `.pub` | `@polotno/pub-import` | `pubToJson({ pub })` |
| PDF | `@polotno/pdf-import` | `pdfToJson({ pdf })` |
| Photoshop `.psd` | `@polotno/psd-import` | `psdToJson({ psd })` |
| SVG, Figma via SVG | `@polotno/svg-import` | `svgToJson({ svg })` |

An import succeeds when a feature is approximated or dropped and reports each
one to `onWarning` as `{ code, message, details }`; show these to the user.
Fonts may be substituted. Media can arrive as data URLs, so designs get large.
Cap the size of untrusted uploads yourself.
*Ask: "PPTX import warnings" or "PSD import".*

## Export

- From the editor: `toDataURL()`, `toBlob()` (faster), `saveAsImage()` for PNG
  and JPEG (`pixelRatio` for resolution, `pageId` for one page);
  `toPDFDataURL()`, `saveAsPDF()` for raster PDF; GIF.
- From design JSON, in the browser or Node.js: the packages in "Server-side &
  automation".
- **Print PDF**: `@polotno/pdf-export` writes vector PDF, PDF/X-4 and PDF/X-1a
  with an ICC `outputIntent`, exact CMYK (`device-cmyk(...)` colors), spot inks
  with overprint for foil and varnish, cut lines, bleed, and crop marks.
*Ask: "export PDF bleed crop marks", "PDF/X spot colors" or "video export".*

## Design format & validation

Every design is plain JSON (`store.toJSON()` ⇄ `store.loadJSON()`) — the Design
Format. Set `schemaVersion` to `CURRENT_SCHEMA_VERSION` from `@polotno/schema`
in JSON you write: a missing one means the oldest format, so `loadJSON`
migrates the file and rewrites values. Every page and element needs a unique
string `id`. Every element needs a `type`. `normalizeDesign()` cannot supply
these fields. Both validation modes can accept duplicates. On import,
check uniqueness with one set of IDs for all pages, groups and children.

**`@polotno/schema`** works without the editor on servers and edge functions.
`validateDesign(json, { mode: 'partial' | 'canonical' })` returns
`{ valid, errors: [{ path, message }] }`. `normalizeDesign(partial)` fills
defaults. The package includes TypeScript types (`Design`, `TextElement`, …)
and `design.schema.json` for structured LLM output. Validate generated
designs before `loadJSON` or server rendering.
*Ask: "schema package validate design".*

## Server-side & automation

Which renderer, by output:

- PNG or JPEG → `@polotno/image-export`.
- PNG or JPEG that must show video frames or Lottie → `polotno-node`.
- MP4 or WebM → `@polotno/video-export`, if the server has FFmpeg; else
  `polotno-node`.
- Raster PDF or GIF → `polotno-node`.
- Vector or print PDF → `@polotno/pdf-export`. PPTX → `@polotno/pptx-export`.
  SVG → `@polotno/svg-export`. HTML → `@polotno/html-export`. Email HTML →
  `@polotno/email-export`.
- No servers to run → Cloud Render API.

Only `polotno-node` starts a headless browser.

- **`@polotno/image-export`** — PNG/JPEG from design JSON with no headless
  browser (draws with Skia), Node.js 22.13+ and browser:
  `jsonToImage(json, 'page.png', { key })`, `jsonToImageBytes(json)`,
  `jsonToImageBlob(json)`. One call renders one page (`pageId`, default first).
  Faster than polotno-node for stills, with less memory. Needs outbound network
  (assets, Google Fonts). Does not draw video frames (border only) or Lottie
  (left out); both are reported through `onWarning`. For user-supplied JSON
  set `blockPrivateNetwork: true` or a `fetchGuard`.
- **`@polotno/video-export`** — `jsonToVideo(json, 'video.mp4', { key })`, in
  the browser (WebCodecs) or in Node.js with `ffmpeg` and `ffprobe` on the
  `PATH`. Draws video, GIFs, Lottie, animations, and audio;
  `format: 'webm'` can be transparent. In Node.js it loads only embedded assets
  until you pass a `fetchGuard`.
- **polotno-node** — headless Chromium rendering in Node.js: PNG, JPEG,
  raster PDF, GIF, MP4, WebM, with video and Lottie drawn.
  `createInstance({ key })`, `jsonToImageBase64(json)`, `jsonToGIFBase64`,
  `jsonToVideoFile`,
  `instance.run()` for arbitrary store code; errors carry structured codes
  (`IMAGE_FAILED`, `FONT_FAILED`, `DESIGN_INVALID`).
- **Cloud Render API** — managed HTTP rendering of Polotno JSON to PNG, JPEG,
  PDF (raster, vector, PDF/X), SVG, HTML, PPTX, GIF, MP4;
  no infrastructure, batch-friendly. Lottie renders in GIF and MP4 output.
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

Mount with `createPolotnoApp` in Angular, Vue, Svelte or plain JavaScript.
For React apps, compose the editor components directly. For upgrades, check
the installed package's peer dependencies and the relevant migration guide.
Also see Next.js, Electron, mobile WebViews (iOS, Android, React Native and
Flutter) and Polotno Button.
*Ask: "non-React integration", "next.js integration" or "polotno 4 migration".*

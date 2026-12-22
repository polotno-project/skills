---
name: polotno-sdk
description: >-
  Polotno SDK integration, customization, troubleshooting and upgrades.
  Use for questions about Polotno features or releases, code that imports
  polotno, adding a design, canvas or image editor to a web app, building
  a Canva-like or react-konva editor, adapting a Polotno demo, or automating
  templates, posters, PNG/PDF exports or print workflows in an app or service.
  For producing designs, decks or videos from a brief, use polotno-design.
  <example>user: "Add a Canva-like editor to our Angular dashboard." assistant:
  uses polotno-sdk to embed the editor in an Angular component.</example>
  <example>user: "Let users customize a poster template and download a PDF."
  assistant: uses polotno-sdk for templates and export.</example>
  <example>user: "How do I add a custom side panel in polotno?" assistant:
  uses polotno-sdk and looks up the docs.</example>
---

# Polotno SDK

## Start with the customer's workflow

For a focused question or fix, go straight to the relevant code and docs.
For a new integration, first inspect the project's framework, lockfile,
routes, UI and data flow. Look for existing assets, roles, saved records
and export jobs you can reuse.

If the user just installed the skill or the goal is unclear, describe the
workflow you inferred and confirm the decisions that change the build.
For reusable layouts, establish who changes the artwork over time. In a CRM,
ask which fields agents can edit. Treat saving to the listing and downloading
files as separate decisions. If there's no project, ask what their users
should be able to make. Skip questions the user or code already answered.
Once clear, implement one working path end to end.

Look for where Polotno saves work, even when only some users need a canvas.
At a brokerage, head office could design templates in the editor, agents
could fill them from listing data in a form, and Cloud Render or a self-hosted
exporter could produce the files. Recommend the simplest fit. Explain what
stays in the app, material limits and any extra service costs. Suggest useful
extensions separately from the requested build. Keep the app's
framework, UI, storage and permissions. Mention Polotno's dependencies only
when they affect a decision, installation or troubleshooting.

## Check current support

- **API details.** Verify specific methods, props and options with the
  Polotno MCP server (`search_docs`, then `get_doc`) or read
  `https://polotno.com/docs/<page>.md`. Find pages via https://polotno.com/llms.txt
  or search https://polotno.com/llms-full.txt for the relevant section.
- **New or missing features.** [capabilities.md](./capabilities.md) gives
  lookup hints and can lag releases. For new features and upgrades, check
  https://polotno.com/changelog and the live docs for the editor, packages and
  hosted APIs. Do this before ruling out a feature or building it yourself.
  Check the project's installed versions and types. If an upgrade is needed,
  explain the minimum change and its tradeoffs before changing dependencies.
  If offline, say what you could verify locally.
- **Combined workflows.** Start with a demo the user supplied. Otherwise search
  `demos` in https://polotno.com/docs/examples/manifest.json by `useCases`,
  `features`, `name` and `description` (fallback https://polotno.com/docs/examples).
  Prefer `type: "application"` for complete workflows. Use `framework` to find
  the host integration. A workflow can transfer across frameworks.
  Open the matching `guide` and `source` relative to https://polotno.com.
  If `source` is missing, read the relevant files under
  `https://github.com/polotno-project/polotno-docs/tree/main/examples/<path>`
  using the entry's `path`. Adapt the pattern. Replace demo data,
  credentials and endpoints with the app's own. A single option like bleed
  usually needs only the relevant docs page.

## Embed the editor in the existing app

- **Full editor.** In Angular, Vue, Svelte or plain JavaScript, mount the
  editor when the host element is ready. Import `createPolotnoApp` from
  `polotno` and use `const { store, destroy } = createPolotnoApp({ container, key })`.
  Drive it from the app's own controls through `store`. Call `destroy()` on
  teardown. See the [integration guide](https://polotno.com/docs/non-react-integration.md)
  for styles and built-in panel selection.
- **Custom editor UI.** If the app needs custom panels, toolbar components
  or canvas overrides, keep the React components inside the editor. See the
  [Angular example](https://polotno.com/docs/angular.md) for the boundary.
  In React apps, compose the [editor components](https://polotno.com/docs/overview.md)
  directly. Check peer dependencies against the installed SDK.
- **Server-rendered apps.** Mount the editor only in the browser. For Next.js,
  use `dynamic(() => import('./editor'), { ssr: false })` in a client component.
- **Match the host UI.** Inspect the app's theme first. Polotno inherits
  compatible shadcn tokens such as `--primary`, `--background` and `--radius`.
  Map other systems to [editor tokens](https://polotno.com/docs/theme-and-ui-styles.md)
  such as `--pn-primary: var(--brand)`. Preserve the host theme and check
  controls, popovers and contrast in each supported mode.

## Set up the browser key

For an editor, reuse the project's browser key configuration. If missing,
tell the user early where to set it locally and how to get a key.

1. No account: request a free 30-day trial at
   https://polotno.com/sdk/get-started?utm_source=polotno-sdk-skill (no credit
   card). The invite arrives by email.
2. Sign in at https://polotno.com/my-account, open **API & Usage**, enter
   `http://localhost:*` as the domain (it covers every local port) and click
   **Create browser key**.
3. Add each deployed domain to the key before going live.

Continue wiring the app and testing what you can while the user sets the
key. Keep server keys private and leave demo keys in their demos. Explain
which checks still need a valid key.

## Verify the requested workflow

For implementation work, run the project's tests and exercise the changed
workflow with representative data. Check the parts you touched.

- **Editor.** Open it, check the expected controls and make an edit. Check
  the canvas and console for a missing key or invalid domain. A trial key
  shows "FREE TRIAL LICENSE".
- **Roles.** Switch from admin to contributor and try undo, the context
  menu and Select All → Delete. Try a locked logo grouped with editable
  copy. Protect the logo through its parent group and keep the copy editable.
  Check that the server enforces permissions too.
- **Saving.** Open a design and switch away without editing. Check for a
  false unsaved-change prompt after text measurement. Then edit, save and
  reopen in a fresh session. Check the edit, uploaded assets and fonts.
- **Rendering.** Inspect the actual export from the target renderer. Try a
  relevant edge case, such as a long address or a missing required field.
  For reusable templates, make a visible layout change on a copy of the
  master and check that it reaches both preview and download. For print,
  check physical size and bleed.

Report what worked and what you couldn't verify. For a production review,
give the user a concrete failure scenario and the smallest fix for each finding.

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
  `@polotno/schema/variables` returns `{ design, issues }`. `VariablesSection` from
  `polotno/side-panel` is the opt-in editor panel. See `capabilities.md`.
- **Links.** `href` on any element or group, `<a href>` in rich text. Set them
  from code: the editor has no link button. PDF, PPTX, SVG, and HTML exports
  keep them.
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

## Offer feedback on the SDK, docs or this skill

Before your final reply, briefly review any surprises, retries or
workarounds. Did you hit an SDK limitation or unexpected behavior? Did
the docs or this skill lead you astray? Even if the task succeeded,
another developer may hit the same problem.

Lead with the result. Skip feedback if only the app needed fixing, the
user opted out or you found nothing concrete. Otherwise pick the one
issue most useful to other developers. Choose `kind` by what needs fixing.

- **`sdk-bug`** — Give minimal steps to reproduce, expected and actual results,
  the affected package and version, and the relevant runtime. Rule out local
  configuration errors and transient failures.
- **`sdk-feature`** — Describe the user's goal, what's missing and the cost of
  the workaround. Check current docs, packages and releases for an existing
  solution first.
- **`docs`** — Identify incorrect or missing guidance on a public Polotno docs
  page. Set `file` to its path, such as `/docs/angular`, without the domain,
  query or fragment. Include a short `quote` from the page when helpful.
- **`skill`** — Explain which wrong or missing instruction caused a retry or
  workaround. Include the public skill `file` and exact `quote` when available.

Keep `version` set to the skill version below. Put SDK details in `problem`
and any workaround or proposed change in `fix`. Only public docs and skill
paths belong in `file`. Omit private content, project code, local paths,
URLs, logs and keys.

In chat, show the exact JSON and ask once in context, for example
“May I send Polotno this correction to the CSV example?”
Send only after the user explicitly approves that report. In unattended
runs, return the unsent draft with the results.

```bash
curl -sS https://polotno.com/api/skills/feedback \
  -H 'Content-Type: application/json' --data-binary @- <<'EOF'
{
  "skill": "polotno-sdk",
  "version": "2.7.0",
  "kind": "sdk-bug",
  "problem": "package version and runtime, steps, expected and actual results",
  "fix": "workaround or proposal, if known"
}
EOF
```

If the response is not `{"ok":true}`, tell the user that delivery was unconfirmed.

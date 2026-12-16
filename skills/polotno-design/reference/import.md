# Importing existing files

Turn an existing file into an editable Polotno design. Import fidelity varies
by file. Always make a source proof and an imported proof.

| Format | Package | Runs in | Entry |
|---|---|---|---|
| PDF | `@polotno/pdf-import` | browser + Node | `pdfToJson({pdf})` |
| PSD | `@polotno/psd-import` | browser + Node | `psdToJson({psd})` |
| PPTX | `@polotno/pptx-import` | browser + Node 22.13+ | `pptxToJson({pptx, onWarning})` |
| InDesign `.idml` | `@polotno/idml-import` | browser + Node 22.13+ | `idmlToJson({idml, onWarning})` |
| Publisher `.pub` | `@polotno/pub-import` | browser + Node 22.13+ | `pubToJson({pub, onWarning})` |
| SVG | `@polotno/svg-import` | **browser only** (needs a DOM) | `svgToJson({svg})` |
| Figma | via SVG | browser only | export the frame as SVG (keep "Outline Text" OFF), then `svgToJson` |

Notes:

- No script in `scripts/` runs an import, and the scripts do not install these
  packages. Install the package in your working folder and call its entry
  from your own script.
- The Polotno desktop app opens `.pdf`, `.ai`, and `.svg` files directly — in the
  app runtime, just `open` the file instead of importing by hand.
- SVG import cannot run in plain Node scripts (no DOM). Headless runtime:
  hand the file to a browser context or the app, or tell the user.
- PPTX import reports each approximated or dropped feature through
  `onWarning` (`{ code, message, details }`). Animations, transitions, and
  speaker notes are not imported. Report the warnings that affect the result.
  A legacy `.ppt` or a password-protected file rejects with `IMPORT_FAILED`.
- An `.idml` file holds no pictures and no fonts. Ask for the folder that
  InDesign writes with File → Package, zip it, and pass the zip as `idml`. An
  `.indd` file cannot be read: ask for an `.idml` export.
- Publisher import replaces each font that the file does not embed. Read the
  `FONT_SUBSTITUTED` warnings, or pass the real font files in `fonts`.
- After an import, run schema validation and `lint`. Then render the result.
  Compare it with the source. Repair text fit, font, crop, and structure errors.

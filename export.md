# Marp Export and CLI

> Full CLI reference: export modes, watch/server/preview, config files, browser
> selection, metadata override. Load this file when you need CLI options beyond
> `primer.md` or `cheatsheet.md`.

---

## Installation

```bash
npm install -g @marp-team/marp-cli

# Or use without installing:
npx @marp-team/marp-cli@latest slides.md
```

## HTML Export (Default)

```bash
# Default: outputs slides.html
marp slides.md

# Explicit output path
marp slides.md -o presentation.html
```

HTML export is self-contained with embedded CSS. The output includes
navigation, fullscreen (F11), presenter view (P key), overview (O key),
and on-screen controller.

## PDF Export

```bash
marp --pdf slides.md
marp slides.md -o presentation.pdf

# With speaker notes as PDF annotations
marp --pdf --pdf-notes slides.md

# With bookmarks/outlines
marp --pdf --pdf-outlines slides.md

# Outlines from pages only (no headings)
marp --pdf --pdf-outlines --pdf-outlines.headings=false slides.md
```

Requires Chrome, Edge, or Firefox installed.

## PowerPoint (PPTX) Export

```bash
marp --pptx slides.md
marp slides.md -o presentation.pptx

# Experimental: editable PPTX (requires LibreOffice)
marp --pptx --pptx-editable slides.md
```

Standard PPTX uses rendered images per slide (not editable text).
Presenter notes are included. The `--pptx-editable` option is experimental
and may produce imperfect results with complex themes.

## Image Export

```bash
# All slides as PNG
marp --images png slides.md

# All slides as JPEG
marp --images jpeg slides.md

# Title slide only
marp --image png slides.md
marp slides.md -o title.png

# High-resolution (2x scale)
marp slides.md -o title@2x.png --image-scale 2

# JPEG quality
marp --images jpeg --jpeg-quality 95 slides.md
```

## Text Export (Notes Only)

```bash
marp --notes slides.md
marp slides.md -o notes.txt
```

## Watch Mode

```bash
marp -w slides.md          # Watch for changes, re-convert
marp -w --pdf slides.md    # Watch + PDF output
```

## Server Mode

```bash
marp -s ./slides/           # Serve directory at localhost:8080
PORT=3000 marp -s ./slides/ # Custom port
```

Access `http://localhost:8080/deck.md` for HTML, append `?pdf` for PDF,
`?pptx` for PPTX, `?png`/`?jpeg` for images.

## Preview Window

```bash
marp -p slides.md      # Open native preview window
marp -p -w slides.md   # Preview + watch (auto-refreshes)
```

## Local File Access

```bash
# Allow local files in PDF/PPTX/image conversion (security risk)
marp --pdf --allow-local-files slides.md
```

Required when your Markdown references local images and you are exporting
to PDF/PPTX/images. Not needed for HTML export.

## HTML Tag Support

```bash
# Enable all HTML tags (default only allows safe elements)
marp --html slides.md
```

In Marp Core v4, many layout HTML elements (`<div>`, `<span>`, `<section>`,
etc.) are allowed by default. The `--html` flag enables ALL HTML including
potentially unsafe elements.

## Custom Theme

```bash
marp --theme ./mytheme.css slides.md
marp --theme-set ./themes/ slides.md
marp --theme-set theme-a.css theme-b.css -- slides.md
```

## Browser Selection

```bash
marp --browser firefox slides.md -o slides.pdf
marp --browser firefox,chrome slides.md -o slides.pdf
marp --browser-path /path/to/browser slides.md -o slides.pdf
```

## Metadata Override

```bash
marp --title "My Deck" --author "Jane" --description "Q1 Review" slides.md
```

## Configuration File

Create `marp.config.mjs`, `marp.config.js`, `marp.config.cjs`, or `.marprc`
(JSON/YAML):

```javascript
// marp.config.mjs
export default {
  inputDir: './slides',
  output: './public',
  pdf: true,
  pdfNotes: true,
  pdfOutlines: true,
  allowLocalFiles: true,
  themeSet: './themes',
  html: true,
}
```

```yaml
# .marprc.yml
allowLocalFiles: true
html: true
options:
  looseYAML: false
  markdown:
    breaks: false
pdf: true
```

## Complete CLI Flags Reference

| Flag                        | Description                                      |
|-----------------------------|--------------------------------------------------|
| `-o`, `--output`            | Output file path                                 |
| `-I`, `--input-dir`         | Input directory                                  |
| `-c`, `--config-file`       | Config file path                                 |
| `-w`, `--watch`             | Watch mode                                       |
| `-s`, `--server`            | Server mode                                      |
| `-p`, `--preview`           | Preview window                                   |
| `--pdf`                     | PDF output                                       |
| `--pptx`                    | PPTX output                                      |
| `--pptx-editable`           | Editable PPTX (experimental)                     |
| `--images [png\|jpeg]`      | Multiple image output                            |
| `--image [png\|jpeg]`       | Single image (first slide)                       |
| `--image-scale N`           | Scale factor for images                          |
| `--jpeg-quality N`          | JPEG quality (default 85)                        |
| `--notes`                   | Export notes as text                              |
| `--pdf-notes`               | Add notes to PDF                                 |
| `--pdf-outlines`            | Add bookmarks to PDF                             |
| `--html`                    | Enable all HTML tags                             |
| `--allow-local-files`       | Allow local file access in conversion            |
| `--theme`                   | Override theme                                   |
| `--theme-set`               | Register theme CSS files                         |
| `--template [bespoke\|bare]`| HTML template (default: bespoke)                 |
| `--engine`                  | Custom Marpit engine                             |
| `--browser`                 | Browser choice (`chrome`, `edge`, `firefox`)     |
| `--browser-path`            | Path to browser executable                       |
| `--browser-timeout N`       | Browser timeout in seconds (default 30)          |
| `--bespoke.osc`             | On-screen controller (default: true)             |
| `--bespoke.progress`        | Progress bar (default: false)                    |
| `--bespoke.transition`      | Enable transitions (default: true)               |
| `--title`                   | Override deck title                              |
| `--author`                  | Override author                                  |
| `--description`             | Override description                             |
| `--keywords`                | Override keywords                                |
| `--url`                     | Override canonical URL                           |
| `--og-image`                | Override Open Graph image                        |
| `-P`, `--parallel N`        | Parallel conversion concurrency (default 5)      |
| `-v`, `--version`           | Show version                                     |

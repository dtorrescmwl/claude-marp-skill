# Marp Primer — Quick Start

> Read this when authoring a deck. Covers the 90% case: minimal frontmatter, slide separators, mermaid diagrams, image essentials, and the gotchas that bite first.
>
> For everything else, follow the file map in `SKILL.md`.

---

## Minimal Deck

```markdown
---
marp: true
theme: default
paginate: true
---

# Quarterly Review
### Q1 2026

---

# Data Pipeline

\`\`\`mermaid
graph LR
    A[Web App] --> B[API Gateway]
    C[Mobile App] --> B
    B --> D[(Database)]
    D --> E[Dashboard]
\`\`\`

---

# Questions?
```

Build:

```bash
npx marp -c marp.config.js slides.md -o deck.html
npx marp -c marp.config.js slides.md -o deck.pdf --allow-local-files
```

---

## Frontmatter Essentials

```yaml
---
marp: true              # required for VS Code; harmless for CLI
theme: default          # default | gaia | uncover | <custom name>
paginate: true          # page numbers
header: 'Company Name'  # repeats on every slide
footer: '2026 Q1'       # repeats on every slide
size: 16:9              # 16:9 (default) | 4:3 | <custom>
class: lead             # apply theme class globally
style: |                # inline CSS, applies to all slides
  section { font-family: 'Inter', sans-serif; }
---
```

`marp: true` is required for Marp for VS Code to render the file. Marp CLI ignores it (always treats input as Marp). Always include it.

For the full directive reference (every global + local + scoped directive), load `directives.md`.

---

## Slide Structure

Slides are separated by `---` on its own line. **The first `---` pair is YAML frontmatter, not a slide break:**

```markdown
---
marp: true
---

# This is Slide 1 (NOT slide 2)

Content for slide 1.

---

# Slide 2
```

Alternative: `headingDivider: 2` auto-creates a slide break before every h1/h2. See `directives.md`.

---

## Mermaid Inline (Default Diagram Tool)

Once `marp.config.js` is in the project root with the Kroki+Marp plugin, mermaid blocks render as SVG diagrams:

````markdown
# Architecture

```mermaid
graph TD
    A[Web App] --> B[API Gateway]
    C[Mobile App] --> B
    B --> D[(Database)]
    D --> E[Dashboard]
```

---

# Checkout Flow

```mermaid
sequenceDiagram
    User->>App: Submit Order
    App->>PaymentAPI: Charge
    PaymentAPI-->>App: Confirmation
    App->>DB: Save Order
    DB-->>User: Receipt
```
````

### Which Mermaid Diagram Type

| Use case | Mermaid type |
|----------|--------------|
| Data flow, pipelines, architecture | `graph TD` / `graph LR` / `flowchart` |
| API calls, message passing | `sequenceDiagram` |
| Workflow states, lifecycles | `stateDiagram-v2` |
| Database schema | `erDiagram` |
| Project timeline | `gantt` |
| User journeys | `journey` |
| Class hierarchies | `classDiagram` |

Full mermaid syntax: [mermaid.js docs](https://mermaid.js.org/).

### When NOT to Use Mermaid

- **Quantitative charts with real data** — use matplotlib or plotly. See `diagrams.md`.
- **Detailed UML with specific notation** — PlantUML is more precise. See `diagrams.md`.
- **Architecture with hand-drawn aesthetic** — D2 with `--sketch`. See `diagrams.md`.
- **Kroki.io is down or you need offline-viewable decks** — use the HTML/CSS flow pattern in `gotchas.md`.

---

## Images and Backgrounds

```markdown
![Alt text](./image.png)         <!-- inline -->
![w:300px](./image.png)          <!-- inline, sized -->
![h:200px](./image.png)
![w:300px h:200px](./image.png)

![bg](./background.jpg)          <!-- full-slide background -->
![bg cover](./image.jpg)         <!-- scale to fill (default) -->
![bg contain](./image.jpg)       <!-- scale to fit -->
![bg 150%](./image.jpg)          <!-- scale by percentage -->

![bg left](./photo.jpg)          <!-- split: image left, content right -->
![bg left:40%](./photo.jpg)      <!-- split with custom ratio -->
![bg right:60%](./diagram.png)   <!-- right-side split -->
```

Sizing units: `px`, `cm`, `mm`, `in`, `pt`, `pc`, `em`, `rem`, `%`, `auto`. Viewport units (`vw`, `vh`) are NOT supported.

### Background Color via Directives

```markdown
<!-- backgroundColor: #264653 -->
<!-- color: #e9c46a -->

# Colored Slide

---

<!-- backgroundImage: linear-gradient(135deg, #667eea 0%, #764ba2 100%) -->
<!-- color: white -->

# Gradient Background
```

For image filters (`blur`, `brightness`, `grayscale`) and multi-image arrangements, load `styling.md`.

---

## Single-Slide Scoping (Underscore Prefix)

Local directives (`paginate`, `header`, `footer`, `class`, `backgroundColor`, etc.) **propagate forward** by default — they apply to the current slide and all subsequent slides until overridden. The underscore prefix `_` scopes a directive to ONLY the current slide:

```markdown
---
paginate: true
---

# Title Slide
<!-- _paginate: false -->     # this slide only
<!-- _class: lead -->         # this slide only
<!-- _backgroundColor: #000 --> # this slide only
<!-- _color: white -->

---

# Slide 2

This slide reverts to: paginated, no class, default background.
```

This catches almost everyone the first time. If a directive seems "stuck" across slides, you forgot the underscore.

---

## Top 5 Gotchas (Full List in `gotchas.md`)

### 1. First `---` Pair Is Frontmatter, Not a Slide Break

```markdown
---             ← frontmatter open
marp: true
---             ← frontmatter close (NOT a slide break)

# Slide 1
```

### 2. Local Images Need `--allow-local-files` for PDF/PPTX

HTML export works without it. PDF/PPTX silently produce blank images:

```bash
npx marp -c marp.config.js slides.md -o deck.pdf --allow-local-files
```

### 3. Slide Overflow at ~720px Viewport Height

Marp clips content beyond ~720px. A chart + table + stat boxes + takeaway will overflow. Keep to **chart + takeaway** OR **table + stat boxes** per slide — not all four.

### 4. Local Directives Propagate Forward

`backgroundColor: red` on slide 3 makes slides 4, 5, 6 also red. Use `_backgroundColor: red` for single-slide scope.

### 5. Dollar Signs Trigger Math Mode

`$100` accidentally enters math rendering. Escape:

```markdown
The price is \$100 per month.
```

Six more known footguns (Kroki unreliability, `paginate: false` vs `skip`, `<style>` is global, transitions are HTML-only, etc.) live in `gotchas.md`.

---

## Title-Slide Pattern (High Value, Low Cost)

```markdown
<!-- _class: lead -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Title of the Deck

### Subtitle

**Author Name** | Date
```

Hides header/footer/pagination on the title slide while keeping them everywhere else.

---

## Quick Pointers

- **Custom theme / colors**: `themes.md`
- **Multi-column layouts (flex, grid, CSS columns)**: `styling.md`
- **Speaker notes, math, transitions**: `advanced.md`
- **Templates and full cheat sheet**: `cheatsheet.md`
- **Hit a weird bug**: `gotchas.md`

# Marp Gotchas — Every Known Footgun

> One place for every bug, surprise, and "why is this happening" moment. Includes the top 5 from the primer plus 11 more.

---

## Top 5 (also in `primer.md`)

### 1. First `---` Pair Is Frontmatter, Not a Slide Break

```markdown
---             ← frontmatter open
marp: true
---             ← frontmatter close (NOT a slide break)

# Slide 1 — content starts here

---             ← THIS is the first slide break

# Slide 2
```

### 2. Local Images in PDF/PPTX Need `--allow-local-files`

HTML export works fine. PDF and PPTX silently produce blank images:

```bash
# Blank images in the output:
npx marp --pdf slides.md

# Works:
npx marp --pdf --allow-local-files slides.md
```

### 3. Slide Overflow at ~720px Viewport Height

Marp clips content beyond ~720px. A chart + table + stat boxes + takeaway will overflow. Keep to **chart + takeaway** OR **table + stat boxes** per slide — not all four. Auto-scaling is horizontal only; vertically tall content still overflows.

### 4. Local Directives Propagate Forward

`backgroundColor: red` on slide 3 makes slides 4, 5, 6 also red. Use `_backgroundColor: red` for single-slide scope. If a directive seems "stuck," you forgot the underscore.

### 5. Dollar Signs Trigger Math Mode

`$100` accidentally enters math rendering. Escape:

```markdown
The price is \$100 per month.
```

Or use the HTML entity: `&#36;100`.

---

## Kroki and Diagrams

### 6. Kroki.io Is Unreliable

The `markdown-it-kroki` plugin generates `<img src="https://kroki.io/...">` tags fetched at **view time** in the browser. If kroki.io is down, all diagrams break.

**Workaround:** use the HTML/CSS flow-diagram pattern below. Self-contained, no external deps, works offline, fast.

### HTML/CSS Flow Diagrams (Kroki-Free Fallback)

Define classes once in frontmatter `style:`, then build flows from styled `<div>`s:

```yaml
style: |
  .flow { display:flex; align-items:center; gap:8px; flex-wrap:wrap; justify-content:center; margin:12px 0; }
  .flow-v { display:flex; flex-direction:column; align-items:center; gap:4px; margin:10px 0; }
  .node { padding:8px 14px; border-radius:8px; text-align:center; font-size:0.85em; }
  .n-blue { background:#e0f2fe; border:2px solid #0284c7; }
  .n-yellow { background:#fef3c7; border:2px solid #d97706; }
  .n-green { background:#dcfce7; border:2px solid #16a34a; }
  .n-red { background:#fee2e2; border:2px solid #ef4444; }
  .n-gray { background:#f1f5f9; border:2px solid #94a3b8; }
  .arr { font-size:1.4em; color:#64748b; }
```

Usage (horizontal):

```html
<div class="flow">
  <div class="node n-blue">A</div>
  <div class="arr">→</div>
  <div class="node n-green">B</div>
</div>
```

Usage (vertical):

```html
<div class="flow-v">
  <div class="node n-blue">A</div>
  <div class="arr">↓</div>
  <div class="node n-green">B</div>
</div>
```

For branching, nest a `.flow` (horizontal pair) inside a `.flow-v` (vertical chain). Requires `--html` flag at export time.

---

## HTML and CSS

### 7. HTML Tags Disabled by Default

Most HTML tags are filtered for security. Only `<style>`, `<br>`, and HTML comments are always allowed. Marp Core v4 allows many layout elements (`<div>`, `<span>`, `<section>`) by default. To enable ALL HTML:

- CLI: `--html` flag
- VS Code: enable "Markdown > Marp: Enable HTML"
- Config: `html: true`

`<script>` tags are **always blocked**, regardless of settings.

### 8. `<style>` Merges Into Theme CSS Globally

`<style>` blocks are extracted from the DOM and merged into compiled CSS alongside the theme. They apply to ALL slides unless wrapped in `<style scoped>`. They do not appear in the rendered DOM, so JavaScript cannot manipulate them.

### 9. CSS Specificity: `:root` Beats `section`

In Marp, `:root` maps to `<section>` elements with **higher specificity** than `section`. Mixing both selectors means `:root` wins. For scoped overrides of theme classes (e.g. `section.lead`), increase specificity:

```html
<style scoped>
section:where(.lead) { color: red; }
</style>
```

### 10. Marp Core v4: `display: block` Not Flex

Marp Core v4 changed slide containers from `display: flex` to `display: block`:
- `justify-content` no longer works for vertical centering — use `align-content: center`
- CSS `columns` property now works natively
- Existing slides relying on flex layout may need adjustment

---

## Pagination

### 11. `paginate: false` Still Increments

`paginate: false` hides the number but STILL increments the page counter. Use `paginate: skip` to hide AND not increment.

| Value | Shows Number | Increments |
|-------|--------------|------------|
| `true` | Yes | Yes |
| `false` | No | **Yes** ← surprises people |
| `hold` | Yes | No |
| `skip` | No | No |

---

## Export and CLI

### 12. Fragmented Lists Only Animate in HTML

The `*` (bullet) and `1)` (ordered) fragmented-list syntax produces progressive disclosure in HTML export only. PDF and PPTX show all items immediately as a regular list.

### 13. Transitions Need Modern Browser

Slide transitions use the View Transition API. Chrome 110+, Edge 110+, Firefox (recent), Safari 18+. Older browsers fall back to instant slide changes. Reduced-motion preference forces transitions to a simple fade regardless of the specified transition.

### 14. `npx marp` Reads stdin in Some Shells

When chaining commands with `&&` in some shells, `npx marp` may try to read from stdin and hang. Use `--no-stdin` to force file-only mode.

### 15. Image Paths: Markdown vs Theme CSS

- Image paths in Markdown are relative to the **Markdown file**.
- Image paths in theme CSS are relative to the **CSS file**.

Easy to mix up when writing a custom theme that references background images.

---

## Schema and Authoring

### 16. YAML Special Characters in Directives

Quote any directive value with colons, dollar signs, percents, or quotes:

```markdown
<!-- header: "Revenue: $1.2M (up 15%)" -->
<!-- footer: 'Contains: colons and "quotes"' -->
```

### 17. Fonts and Themes — Image Sizing Units

Supported: `px`, `cm`, `mm`, `in`, `pt`, `pc`, `em`, `rem`, `%`, `auto`.

**NOT supported:** viewport units `vw`, `vh`. Replace with `%` or absolute units.

### 18. `headingDivider` and Existing `---` Coexist

Using `headingDivider` does not disable `---` separators — both work in the same file. Useful when you want auto-splitting most of the way but need a manual break for a special slide.

---

## Diagnostics — When a Deck Renders Wrong

| Symptom | Likely cause |
|---------|--------------|
| Mermaid block shows as raw code | `marp.config.js` missing at project root, or wrong path passed via `-c` |
| Mermaid renders sometimes, blank other times | Kroki.io flaky — switch to HTML/CSS flow pattern (gotcha 6) |
| PDF has blank rectangles where images should be | Missing `--allow-local-files` |
| Background color "stuck" on later slides | Missing underscore prefix `_` (gotcha 4) |
| Slide content truncated at the bottom | Vertical overflow (gotcha 3) — split into two slides |
| `$100` rendered as math | Escape with `\$100` (gotcha 5) |
| `<div>` tags showing as literal text | HTML disabled — pass `--html` or enable in config |
| Page numbers don't restart correctly | `paginate: false` increments — use `skip` (gotcha 11) |
| Theme class doesn't override | Specificity issue (gotcha 9) — use `section:where(.classname)` |
| Build hangs on `&&` chain | Pass `--no-stdin` (gotcha 14) |

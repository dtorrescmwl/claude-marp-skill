# Marp Directives — Full Reference

> Frontmatter and inline directives. Load this when you need a directive that isn't covered in `primer.md`, when something inherits unexpectedly across slides, or when you want to know exactly what `headingDivider` does.

---

## Three Placement Locations

```markdown
<!-- 1. YAML front matter (beginning of file only) -->
---
theme: gaia
paginate: true
---

# Slide 1

<!-- 2. HTML comment, applies forward from this slide -->
<!-- class: lead -->

---

<!-- 3. HTML comment with underscore, applies ONLY to this slide -->
<!-- _backgroundColor: #000 -->
<!-- _color: #fff -->

# Slide 2
```

---

## Global Directives (whole deck)

| Directive | Description |
|-----------|-------------|
| `theme` | `default`, `gaia`, `uncover`, or custom theme name |
| `style` | Inline CSS (alternative to a `<style>` block) |
| `headingDivider` | Auto-split slides at heading level (1–6, or array) |
| `size` | Slide size: `16:9` (default), `4:3`, or custom |
| `math` | Math library: `mathjax` (default) or `katex` |
| `title` | Deck title (HTML/PDF/PPTX metadata) |
| `author` | Author (metadata) |
| `description` | Description (metadata) |
| `keywords` | Comma-separated keywords (metadata) |
| `url` | Canonical URL (HTML only) |
| `image` | Open Graph image URL (HTML only) |
| `marp` | Enable Marp in VS Code (`true`/`false`) |
| `lang` | HTML `lang` attribute |

### Full Frontmatter Example

```yaml
---
marp: true
theme: default
paginate: true
header: 'Company Name'
footer: '2026 Q1 Review'
class: lead
size: 16:9
math: mathjax
style: |
  section {
    font-family: 'Segoe UI', sans-serif;
  }
title: Quarterly Business Review
description: Q1 2026 performance overview
author: Jane Smith
keywords: quarterly, review, 2026
url: https://example.com/slides
image: https://example.com/og-image.png
headingDivider: 2
---
```

---

## Local Directives (per slide, propagate forward)

| Directive | Description |
|-----------|-------------|
| `paginate` | `true`, `false`, `hold`, `skip` (see Pagination below) |
| `header` | Header content (markdown supported) |
| `footer` | Footer content (markdown supported) |
| `class` | CSS class(es) on the slide's `<section>` |
| `color` | Text color |
| `backgroundColor` | Background color |
| `backgroundImage` | Background image (CSS value) |
| `backgroundPosition` | Background position (default `center`) |
| `backgroundRepeat` | Background repeat (default `no-repeat`) |
| `backgroundSize` | Background size (default `cover`) |
| `transition` | Transition effect (HTML export only) |

### Underscore Prefix = Single-Slide Scope

Local directives **inherit forward** by default. Underscore prefix `_` scopes the directive to ONLY the current slide:

```markdown
---
paginate: true
---

# Title Slide
<!-- _paginate: false -->

This slide has no page number, but slide 2 does.

---

# Slide 2

Page numbered, inherits the global `paginate: true`.

---

<!-- _backgroundColor: #264653 -->
<!-- _color: white -->

# Dark Slide

Only this slide is dark. The next slide reverts.
```

---

## Pagination Variants

| `paginate` value | Shows Number | Increments Counter |
|------------------|--------------|--------------------|
| `true` | Yes | Yes |
| `false` | No | Yes |
| `hold` | Yes | No (shows current page number) |
| `skip` | No | No |

```markdown
---
paginate: true
_paginate: false
---

# Title Slide (no number)

---

# Slide 2 (page 2)

---

<!-- _paginate: skip -->

# Interlude (no number, not counted)

---

# Slide 3 (page 3, NOT 4)

---

<!-- _paginate: hold -->

# Continuation (still shows "3")

---

# Slide 4 (page 4)
```

---

## Slide Separators

Slides are separated by `---` on its own line:

```markdown
---
marp: true
---

# Slide 1

Content.

---

# Slide 2
```

Reminder: the **first** `---` pair is YAML frontmatter, not a slide break.

---

## Heading Divider (Auto-Split)

```yaml
---
headingDivider: 2  # split at h1 and h2
---
```

```yaml
---
headingDivider: [1, 2]  # split at h1 and h2 ONLY (not h3+)
---
```

```yaml
---
headingDivider: 3  # split at h1, h2, AND h3
---
```

Single number = "this level and above". Array = "exactly these levels".

You can mix `headingDivider` with explicit `---` separators — they work together.

---

## Fitting Headers (Auto-Scale Heading to Width)

```markdown
# <!-- fit --> This Heading Scales to Fill the Slide
```

Purely horizontal scaling. Renders invisibly as plain Markdown outside Marp.

---

## Auto-Scaling for Code and Math

Built-in themes auto-shrink long code/math blocks horizontally to fit. No special syntax. Theme-level via `@auto-scaling` metadata. Auto-scaling is horizontal only — vertically tall content can still overflow the slide bottom.

---

## Headers and Footers Support Markdown

```yaml
---
header: '**ACME Corp** | Quarterly Review'
footer: '![w:24](./logo.png) Confidential'
---
```

Reset on a single slide:

```markdown
<!-- _header: '' -->
<!-- _footer: '' -->
```

YAML special characters need quoting:

```markdown
<!-- header: "Revenue: $1.2M (up 15%)" -->
<!-- footer: 'Contains: colons and "quotes"' -->
```

---

## Custom Page Number Format

```html
<style>
section::after {
  content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
}
</style>
```

---

## Class Variants Per Theme

| Theme | Available classes |
|-------|-------------------|
| `default` | `invert` |
| `gaia` | `lead`, `invert`, `gaia` |
| `uncover` | `invert` |

Combine via array or space-separated:

```yaml
---
theme: gaia
class:
  - lead
  - invert
---
```

```markdown
<!-- _class: lead invert -->
```

For full custom theme authoring, load `themes.md`.

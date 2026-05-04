# Marp Themes

> Built-in theme reference, class variants, CSS variable customization, and
> custom theme authoring. Load this file when picking between built-ins,
> customizing colors via CSS variables, or writing a theme from scratch.
>
> For everyday deck generation, `primer.md` is sufficient.

---

## Built-In Themes Overview

Marp Core ships three themes. All support `16:9` (1280x720, default) and
`4:3` (960x720) size presets.

| Theme     | Style                    | Default Alignment       | Key Feature              |
|-----------|--------------------------|-------------------------|--------------------------|
| `default` | GitHub markdown style    | Vertical center         | Clean, familiar          |
| `gaia`    | Classic Marp design      | Top-left                | Bold, colorful           |
| `uncover` | Modern, minimal          | Center                  | Inspired by reveal.js    |

### Theme Selection

```yaml
---
theme: default
---
```

```yaml
---
theme: gaia
---
```

```yaml
---
theme: uncover
---
```

## Class Variants

Each theme supports modifier classes applied via the `class` directive.

### `default` Theme Classes

```markdown
<!-- class: invert -->
<!-- Uses dark background, light text -->
```

### `gaia` Theme Classes

```markdown
<!-- class: lead -->
<!-- Centers all content (like uncover) -->

<!-- class: invert -->
<!-- Dark color scheme -->

<!-- class: gaia -->
<!-- Additional accent color scheme (teal/gold) -->

<!-- Combine multiple classes: -->
<!-- class: lead invert -->

<!-- Or via YAML array in front matter: -->
---
theme: gaia
class:
  - lead
  - invert
---
```

### `uncover` Theme Classes

```markdown
<!-- class: invert -->
<!-- Dark color scheme -->
```

### Shared Class: `invert`

All three themes support `invert` to flip to a dark color scheme:

```markdown
---
marp: true
theme: default
---

# Light Slide (default)

---

<!-- _class: invert -->

# Dark Slide

---

# Back to Light
```

## Custom Theme CSS Variables

Each theme exposes CSS variables for easy color customization.

### `gaia` theme variables

```html
<style>
  :root {
    --color-background: #fff;
    --color-foreground: #333;
    --color-highlight: #f96;
    --color-dimmed: #888;
  }
</style>
```

### `uncover` theme variables

```html
<style>
  :root {
    --color-background: #ddd;
    --color-background-code: #ccc;
    --color-background-paginate: rgba(128, 128, 128, 0.05);
    --color-foreground: #345;
    --color-highlight: #99c;
    --color-highlight-hover: #aaf;
    --color-highlight-heading: #99c;
    --color-header: #bbb;
    --color-header-shadow: transparent;
  }
</style>
```

### `default` theme variables

Follows `github-markdown-css`:

```html
<style>
  :root {
    --color-fg-default: #eff;
    --color-canvas-default: #246;
  }
</style>
```

## Creating a Custom Theme

Custom themes are plain CSS files with a required `@theme` metadata comment:

```css
/* @theme my-company */

section {
  width: 1280px;
  height: 720px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  font-size: 28px;
  padding: 40px;
  background-color: #ffffff;
  color: #333333;
}

h1 {
  font-size: 48px;
  color: #1a73e8;
  border-bottom: 3px solid #1a73e8;
  padding-bottom: 10px;
}

h2 {
  font-size: 36px;
  color: #444444;
}

a {
  color: #1a73e8;
}

code {
  background: #f0f0f0;
  padding: 2px 6px;
  border-radius: 4px;
}

/* Page number styling */
section::after {
  content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
  font-size: 14px;
  color: #999;
}

/* Header/footer positioning */
header, footer {
  position: absolute;
  left: 40px;
  right: 40px;
  height: 20px;
  font-size: 14px;
  color: #999;
}
header { top: 20px; }
footer { bottom: 20px; }

/* Lead class for centered title slides */
section.lead {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

/* Invert class for dark slides */
section.invert {
  background-color: #1e1e2e;
  color: #cdd6f4;
}
section.invert h1 {
  color: #89b4fa;
  border-bottom-color: #89b4fa;
}
```

## Inheriting From Built-In Themes

```css
/* @theme my-gaia-variant */
@import 'gaia';

section {
  background-color: #2d3436;
  color: #dfe6e9;
}

h1 {
  color: #74b9ff;
}
```

## Using Custom Themes

**In VS Code** -- add to `.vscode/settings.json`:

```json
{
  "markdown.marp.themes": [
    "./themes/my-company.css"
  ]
}
```

**With Marp CLI:**

```bash
marp --theme ./themes/my-company.css slides.md
# OR
marp --theme-set ./themes/ slides.md
```

## Size Presets in Custom Themes

Define custom size presets using `@size` metadata:

```css
/**
 * @theme presentation
 * @size 4:3 960px 720px
 * @size 16:9 1280px 720px
 * @size 4K 3840px 2160px
 * @size A4 793px 1122px
 */

section {
  width: 1280px;
  height: 720px;
}
```

Usage in Markdown:

```yaml
---
theme: presentation
size: 4K
---
```

## Auto-Scaling Metadata in Custom Themes

```css
/**
 * @theme my-theme
 * @auto-scaling true
 */
```

Individual feature keywords: `fittingHeader`, `math`, `code`.

```css
/**
 * @theme my-theme
 * @auto-scaling fittingHeader,code
 */
```

# Marp Advanced Features

> Math typesetting, speaker notes, transitions, advanced patterns.
> Load this file for any deck using these low-frequency features.

## Contents

1. [Math Typesetting (KaTeX / MathJax)](#1-math-typesetting-katex--mathjax)
2. [Speaker Notes](#2-speaker-notes)
3. [Transitions and Animations](#3-transitions-and-animations)
4. [Advanced Patterns](#4-advanced-patterns)

---

## 1. Math Typesetting (KaTeX / MathJax)

### Default Library

Marp Core v3+ defaults to **MathJax**. Earlier versions defaulted to KaTeX.
You can explicitly choose:

```yaml
---
math: mathjax
---
```

or

```yaml
---
math: katex
---
```

### Inline Math

Surround with single dollar signs:

```markdown
The quadratic formula is $x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}$ for any quadratic.

Einstein's famous equation $E = mc^2$ relates energy and mass.
```

### Block (Display) Math

Surround with double dollar signs:

```markdown
$$
I_{xx}=\int\int_R y^2 f(x,y) \cdot dy \, dx
$$

$$
f(x) = \int_{-\infty}^{\infty}
    \hat{f}(\xi) \, e^{2\pi i \xi x}
    \, d\xi
$$
```

### Aligned Equations

```markdown
$$
\begin{align}
  \nabla \cdot \mathbf{E} &= \frac{\rho}{\varepsilon_0} \tag{1} \\
  \nabla \cdot \mathbf{B} &= 0 \tag{2} \\
  \nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \tag{3}
\end{align}
$$
```

### Matrix

```markdown
$$
A = \begin{pmatrix}
  a_{11} & a_{12} & a_{13} \\
  a_{21} & a_{22} & a_{23} \\
  a_{31} & a_{32} & a_{33}
\end{pmatrix}
$$
```

### Math Auto-Scaling

Built-in themes auto-shrink math blocks that are too wide. MathJax always
auto-scales; KaTeX requires `@auto-scaling math` in the theme metadata.

### Common Math Pitfalls

1. **Dollar signs in non-math text**: Escape with backslash `\$50` or use
   HTML entity `&#36;50` to prevent triggering math mode.
2. **Pipe characters in tables with math**: Use `\vert` instead of `|`
   inside math within table cells.
3. **Underscore in math**: Inside math mode `_` works for subscripts.
   Outside math mode it creates emphasis -- be careful near math boundaries.
4. **Line breaks in math**: Use `\\` for line breaks within math environments
   like `align`.

---

## 2. Speaker Notes

### Syntax

Speaker notes use HTML comments that are NOT parsed as directives:

```markdown
# Quarterly Results

Revenue grew 25% year-over-year.

<!--
Key talking points:
- Emphasize the subscription growth
- Mention the new enterprise clients
- Note that churn improved by 2 percentage points
-->
```

### Multiple Comments Per Slide

```markdown
# Topic A

First point about Topic A.

<!-- Explain the background of this decision -->

Second point about Topic A.

<!-- Transition: Now let's look at the impact -->
```

Multiple comments on the same slide are collected separately and concatenated
in the presenter view.

### Multiline Notes

```markdown
<!--
This is a multiline speaker note.
It can span as many lines as you need.

You can even include blank lines within the comment
for better readability in the source file.
-->
```

### Presenter Mode

**HTML export:** Open in browser and press **`p`** to open presenter view
(shows current slide, next slide, speaker notes, and timer).

**PDF export with notes:** Use `--pdf-notes` flag to embed notes as PDF
annotations.

**Text export:** Use `--notes` or output to `.txt` to get notes only.

### Notes vs Directives

Comments that contain valid YAML directives are parsed as directives and
NOT collected as speaker notes:

```markdown
<!-- This is a speaker note -->
<!-- paginate: true -->
<!-- This is a directive, NOT a note -->
```

---

## 3. Transitions and Animations

### Slide Transitions (HTML Export Only)

Transitions work in HTML output viewed in browsers supporting the
View Transition API (Chrome 110+, all major browsers as of late 2025).

```markdown
---
marp: true
transition: fade
---

# Slide 1

---

# Slide 2

Fades in from slide 1.
```

### Transition with Duration

```markdown
<!-- transition: fade 1s -->
```

Default duration is 0.5s for all transitions.

### Changing Transition Mid-Deck

```markdown
---
transition: fade
---

# Slide 1

---

# Slide 2 (fades in)

---

<!-- transition: slide -->

# Slide 3 (slides in)

---

<!-- _transition: zoom -->

# Slide 4 (zooms in, but only for THIS slide)
```

### All 33 Built-In Transitions

| Transition         | Description                                     |
|--------------------|-------------------------------------------------|
| `none`             | No transition (instant switch)                  |
| `clockwise`        | Clockwise wipe                                  |
| `counterclockwise` | Counter-clockwise wipe                          |
| `cover`            | New slide covers old                            |
| `coverflow`        | 3D coverflow effect                             |
| `cube`             | 3D cube rotation                                |
| `cylinder`         | 3D cylinder rotation                            |
| `diamond`          | Diamond-shaped wipe                             |
| `drop`             | Drop effect                                     |
| `explode`          | Explode outward                                 |
| `fade`             | Cross-fade (opacity)                            |
| `fade-out`         | Fade out, then fade in                          |
| `fall`             | Fall away                                       |
| `flip`             | 3D flip                                         |
| `glow`             | Glow transition                                 |
| `implode`          | Implode inward                                  |
| `in-out`           | In-out effect                                   |
| `iris-in`          | Iris opening inward                             |
| `iris-out`         | Iris opening outward                            |
| `melt`             | Melting effect                                  |
| `overlap`          | Overlap slide                                   |
| `pivot`            | Pivot rotation                                  |
| `pull`             | Pull away old slide                             |
| `push`             | Push old slide out                              |
| `reveal`           | Reveal new slide underneath                     |
| `rotate`           | Rotation                                        |
| `slide`            | Slide horizontally                              |
| `star`             | Star-shaped wipe                                |
| `swap`             | Swap positions                                  |
| `swipe`            | Swipe effect                                    |
| `swoosh`           | Swoosh effect                                   |
| `wipe`             | Wipe across                                     |
| `wiper`            | Windshield wiper                                |
| `zoom`             | Zoom in/out                                     |

### Accessibility Note

If the viewer has **reduced motion** enabled on their device, all transitions
automatically fall back to a simple fade regardless of the specified transition.

### Fragmented Lists (Progressive Disclosure)

Use `*` (asterisk) for bullet lists or `)` for ordered lists to make items
appear one by one:

```markdown
# Regular list (all visible at once)

- Item A
- Item B
- Item C

---

# Fragmented list (items appear one by one)

* Item A
* Item B
* Item C

---

# Regular ordered list

1. First
2. Second
3. Third

---

# Fragmented ordered list

1) First
2) Second
3) Third
```

**Critical:** Fragmented lists only work in **HTML export**. In PDF and PPTX,
they render as normal lists.

The marker distinction:
- `-`, `+` = regular (non-fragmented) bullet lists
- `*` = fragmented bullet lists
- `1.` = regular ordered lists
- `1)` = fragmented ordered lists

### Custom Transitions

Declare custom transitions via CSS `@keyframes`:

```markdown
---
marp: true
transition: my-wipe
style: |
  @keyframes marp-incoming-transition-my-wipe {
    from { clip-path: inset(0 100% 0 0); }
    to   { clip-path: inset(0 0 0 0); }
  }
  @keyframes marp-outgoing-transition-my-wipe {
    from { clip-path: inset(0 0 0 0); }
    to   { clip-path: inset(0 0 0 100%); }
  }
---

# Slide 1

---

# Slide 2 (custom wipe)
```

**Naming conventions for custom transition keyframes:**

| Keyframe Name                               | Purpose                      |
|---------------------------------------------|------------------------------|
| `marp-transition-NAME`                      | Simple (auto-reverses)       |
| `marp-outgoing-transition-NAME`             | Outgoing slide animation     |
| `marp-incoming-transition-NAME`             | Incoming slide animation     |
| `marp-transition-backward-NAME`             | Simple, backward nav         |
| `marp-outgoing-transition-backward-NAME`    | Outgoing, backward nav       |
| `marp-incoming-transition-backward-NAME`    | Incoming, backward nav       |

**Direction-aware transitions** use `--marp-transition-direction` CSS variable
(`1` forward, `-1` backward):

```css
@keyframes marp-outgoing-transition-slide-up {
  from { transform: translateY(0%); }
  to   { transform: translateY(calc(var(--marp-transition-direction, 1) * -100%)); }
}
@keyframes marp-incoming-transition-slide-up {
  from { transform: translateY(calc(var(--marp-transition-direction, 1) * 100%)); }
  to   { transform: translateY(0%); }
}
```

**Custom default duration:**

```css
@keyframes marp-incoming-transition-slow-fade {
  from {
    --marp-transition-duration: 2s;
    opacity: 0;
  }
  to { opacity: 1; }
}
```

---

## 4. Advanced Patterns

### Pagination Options

```markdown
---
paginate: true
_paginate: false
---

# Title Slide (no page number)

---

# Slide 2 (page 2)

---

<!-- _paginate: skip -->

# Interlude (no number, not counted)

---

# Slide 3 (page 3, NOT 4)

---

<!-- _paginate: hold -->

# Continuation (shows "3", not incremented)

---

# Slide 4 (page 4)
```

| `paginate` value | Shows Number | Increments Counter |
|------------------|--------------|--------------------|
| `true`           | Yes          | Yes                |
| `false`          | No           | Yes                |
| `hold`           | Yes          | No                 |
| `skip`           | No           | No                 |

### Custom Page Number Format

```html
<style>
section::after {
  content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
}
</style>
```

### Headers and Footers with Markdown

```yaml
---
header: '**ACME Corp** | Quarterly Review'
footer: '![w:24](./logo.png) Confidential'
---
```

Headers/footers support inline markdown and images. Wrap in quotes to avoid
YAML parsing issues.

Reset headers/footers on a specific slide:

```markdown
<!-- header: '' -->
<!-- footer: '' -->
```

### Aspect Ratios

```yaml
---
size: 16:9
---
```

```yaml
---
size: 4:3
---
```

Custom aspect ratios require a custom theme with `@size` metadata:

```css
/* @theme my-theme */
/* @size A4-landscape 1122px 793px */
/* @size square 720px 720px */
/* @size portrait 720px 1280px */

section {
  width: 1280px;
  height: 720px;
}
```

### Emoji Support

Marp converts emoji shortcodes and Unicode emoji to Twemoji SVG for
consistent cross-platform rendering:

```markdown
# Status Update :rocket:

- Completed :white_check_mark:
- In Progress :hourglass:
- Blocked :x:
```

### Progress Bar (HTML Export)

```bash
marp --bespoke.progress slides.md
```

Or in config:

```json
{ "bespoke": { "progress": true } }
```

### Print-Friendly PDF

```bash
# PDF with notes for handout
marp --pdf --pdf-notes --pdf-outlines slides.md

# High-quality images in PDF (allow local file access)
marp --pdf --allow-local-files slides.md
```

### Markdown-It Plugins via Custom Engine

Extend Marp with any markdown-it plugin:

```javascript
// engine.mjs
import markdownItMark from 'markdown-it-mark'
import markdownItContainer from 'markdown-it-container'

export default ({ marp }) =>
  marp.use(markdownItMark).use(markdownItContainer, 'warning')
```

```bash
npm install markdown-it-mark markdown-it-container
marp --engine ./engine.mjs slides.md
```

Then in Markdown:

```markdown
This is ==highlighted text==.

::: warning
This is a warning box.
:::
```

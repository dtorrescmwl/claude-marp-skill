# Marp Styling and Layout

> CSS customization, multi-column layouts, image filters, multi-background arrangements.
> Load this file when going beyond the default theme, building multi-column slides,
> or needing advanced image/background treatment.

---

## Part 1: Styling

### Global Inline Style

A `<style>` block in Markdown applies to ALL slides (merged into theme CSS):

```markdown
---
marp: true
theme: default
---

<style>
section {
  background-color: #fafafa;
  font-family: 'Inter', sans-serif;
}
h1 {
  color: #e63946;
}
h2 {
  color: #457b9d;
}
blockquote {
  border-left: 4px solid #e63946;
  padding-left: 16px;
  color: #666;
}
table th {
  background-color: #457b9d;
  color: white;
}
</style>

# Slide 1

Styled globally.

---

# Slide 2

Same styles apply here.
```

### Scoped Style (Single Slide Only)

```markdown
# Normal Slide

---

<style scoped>
h1 {
  color: #e63946;
  font-size: 64px;
  text-align: center;
}
p {
  text-align: center;
  font-size: 24px;
  color: #666;
}
</style>

# Special Slide

Only this slide gets the red centered heading.

---

# Back to Normal

Default styles again.
```

### The `style` Global Directive (Alternative to `<style>`)

Useful to avoid `<style>` tags that might look odd in other Markdown viewers:

```yaml
---
marp: true
theme: gaia
style: |
  section {
    background-color: #1d3557;
    color: #f1faee;
  }
  h1 {
    color: #a8dadc;
  }
---
```

### Understanding `section` = The Slide

In Marp, each slide is a `<section>` element. To style the slide itself:

```html
<style>
/* ALL slides */
section {
  padding: 50px;
}

/* Slides with class "lead" */
section.lead {
  text-align: center;
}

/* First slide */
section:first-child {
  background: #000;
  color: #fff;
}

/* Specific slide by number (1-based) */
section:nth-child(3) {
  background: linear-gradient(to right, #4facfe, #00f2fe);
}
</style>
```

### CSS Custom Properties (Variables)

```html
<style>
:root {
  --primary: #1a73e8;
  --secondary: #34a853;
  --bg-dark: #1e1e2e;
  --text-light: #cdd6f4;
}
section {
  color: var(--text-light);
}
h1 {
  color: var(--primary);
}
h2 {
  color: var(--secondary);
}
section.dark {
  background: var(--bg-dark);
}
</style>
```

### Common Styling Patterns

**Centering content on a slide:**

```html
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}
</style>
```

**Custom fonts (Google Fonts):**

```html
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Fira+Code&display=swap');

section {
  font-family: 'Inter', sans-serif;
}
code, pre {
  font-family: 'Fira Code', monospace;
}
</style>
```

**Gradient borders:**

```html
<style scoped>
section {
  border: none;
  position: relative;
}
section::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 6px;
  background: linear-gradient(90deg, #e63946, #457b9d, #2a9d8f);
}
</style>
```

**Pill-shaped tags/badges:**

```html
<style>
section span.badge {
  background: #1a73e8;
  color: white;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 14px;
}
</style>

# Feature Update

<span class="badge">NEW</span> Dark mode support
<span class="badge">FIX</span> Login timeout issue
```

**Page number format customization:**

```html
<style>
section::after {
  content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
  font-size: 0.6em;
  color: #999;
}
</style>
```

---

## Part 2: Multi-Column Layouts

### Marp Core v4: CSS Columns (Simplest Approach)

Marp Core v4 changed the slide container from `display: flex` to `display: block`,
enabling native CSS `columns` support:

```markdown
<style>
.columns {
  columns: 2;
  column-gap: 40px;
}
</style>

<div class="columns">

## Left Column

Content for the left column goes here. It will automatically wrap
to the right column when it fills the left.

## Right Column

More content here. The columns property handles the distribution.

</div>
```

### Two-Column with Flexbox (Works in All Versions)

**IMPORTANT:** To use HTML `<div>` tags, you must enable HTML:
- Marp CLI: `--html` flag
- VS Code: enable "Markdown > Marp: Enable HTML" setting
- Marp Core v4: many layout elements are allowed by default

```markdown
<style>
.columns {
  display: flex;
  gap: 40px;
}
.columns > div {
  flex: 1;
}
</style>

<div class="columns">
<div>

## Left Column

- Point A
- Point B
- Point C

</div>
<div>

## Right Column

- Point D
- Point E
- Point F

</div>
</div>
```

### Three-Column Layout

```markdown
<style>
.three-col {
  display: flex;
  gap: 30px;
}
.three-col > div {
  flex: 1;
}
</style>

<div class="three-col">
<div>

### Plan A
- Feature 1
- Feature 2
- $10/mo

</div>
<div>

### Plan B
- Feature 1
- Feature 2
- Feature 3
- $20/mo

</div>
<div>

### Plan C
- All features
- Priority support
- $50/mo

</div>
</div>
```

### Sidebar + Main Content

```markdown
<style>
.sidebar-layout {
  display: flex;
  gap: 30px;
}
.sidebar-layout > div:first-child {
  flex: 0 0 250px;
  background: #f0f0f0;
  padding: 20px;
  border-radius: 8px;
}
.sidebar-layout > div:last-child {
  flex: 1;
}
</style>

<div class="sidebar-layout">
<div>

**Agenda**
1. Overview
2. Results
3. Next Steps

</div>
<div>

## Main Content Area

The sidebar provides navigation context while the main area
holds the detailed content.

</div>
</div>
```

### CSS Grid Layout

```markdown
<style>
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: auto auto;
  gap: 20px;
}
.grid > div {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}
</style>

<div class="grid">
<div>

### Q1 Revenue
$1.2M (+15%)

</div>
<div>

### Q1 Customers
3,450 (+8%)

</div>
<div>

### Q1 Retention
94.2% (+2.1pp)

</div>
<div>

### Q1 NPS
72 (+5)

</div>
</div>
```

### Split Backgrounds as Columns (No HTML Needed)

The simplest two-column effect uses split backgrounds -- no HTML required:

```markdown
![bg left:50%](./left-image.png)

## Right Side Content

This is the simplest way to get a two-column effect
without any HTML or CSS.
```

---

## Part 3: Advanced Image Treatment

### Image Filters

Apply CSS filters via the alt text:

```markdown
![blur:3px](image.jpg)
![brightness:1.5](image.jpg)
![contrast:200%](image.jpg)
![drop-shadow:0,5px,10px,rgba(0,0,0,.4)](image.jpg)
![grayscale:1](image.jpg)
![hue-rotate:180deg](image.jpg)
![invert:100%](image.jpg)
![opacity:.5](image.jpg)
![saturate:2.0](image.jpg)
![sepia:1.0](image.jpg)

<!-- Combine multiple filters -->
![brightness:.8 sepia:50%](image.jpg)

<!-- Filter with sizing -->
![w:400px blur:2px](image.jpg)
```

All filters can be used with both inline images and background images.

### Long-Form Image Sizing Keywords

```markdown
![width:300px](./image.png)
![height:200px](./image.png)
![width:300px height:200px](./image.png)
```

### Background Sizing Keywords (Full List)

```markdown
![bg cover](image.jpg)     <!-- Scale to fill slide (default) -->
![bg contain](image.jpg)   <!-- Scale to fit within slide -->
![bg fit](image.jpg)       <!-- Alias for contain (Deckset compat) -->
![bg auto](image.jpg)      <!-- Original size, no scaling -->
![bg 150%](image.jpg)      <!-- Scale by percentage -->

<!-- Size by dimensions -->
![bg w:800px](image.jpg)
![bg h:600px](image.jpg)
```

### Multiple Background Images (Horizontal Arrangement)

Multiple `![bg]` images arrange horizontally by default:

```markdown
![bg](./img1.jpg)
![bg](./img2.jpg)
![bg](./img3.jpg)

Three images side by side.
```

### Multiple Background Images (Vertical Arrangement)

```markdown
![bg vertical](./img1.jpg)
![bg](./img2.jpg)
![bg](./img3.jpg)

Three images stacked vertically.
```

### Multiple Backgrounds with Split

```markdown
![bg right](./img1.jpg)
![bg](./img2.jpg)

# Content Left

Two images stacked on the right side.
```

### Split Background Ratio Variants

```markdown
![bg left:33%](./sidebar.jpg)

# Content Takes 67%

The image only takes 33% of the slide width.
```

```markdown
![bg right:60%](./large-diagram.png)

# Narrow Content

Only 40% for text.
```

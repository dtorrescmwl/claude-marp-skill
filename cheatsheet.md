# Marp Cheat Sheet — Templates and Quick Reference

> Copy-paste starting points. For everything else, follow the file map in `SKILL.md`.

---

## Minimal Deck

```markdown
---
marp: true
---

# Title Slide

Presenter Name | Date

---

# Agenda

1. Topic A
2. Topic B
3. Topic C

---

# Topic A

Key points here.

---

# Questions?

Thank you!
```

---

## Professional Template

```markdown
---
marp: true
theme: gaia
class: lead
paginate: true
header: '**ACME Corp**'
footer: 'Confidential'
style: |
  section.lead {
    text-align: center;
  }
  section::after {
    content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
  }
---

<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Quarterly Business Review

### Q1 2026

**Jane Smith** | VP of Engineering

---

<!-- _class: '' -->

# Agenda

1. Executive Summary
2. Key Metrics
3. Product Roadmap
4. Next Steps

---

![bg left:40%](./charts/revenue-chart.png)

# Revenue Breakdown

| Category | Q1 2026 | Q1 2025 | Growth |
|----------|---------|---------|--------|
| Subscriptions | \$800K | \$620K | +29% |
| One-time | \$400K | \$380K | +5% |
| **Total** | **\$1.2M** | **\$1.0M** | **+20%** |

---

<!-- _class: lead -->
<!-- _backgroundColor: #264653 -->
<!-- _color: #e9c46a -->

# Questions?

jane.smith@acme.com
```

---

## Title Slide Block (Drop-In)

```markdown
<!-- _class: lead -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Title of the Deck

### Subtitle

**Author Name** | Date
```

---

## Stat-Box Layout (Reusable)

```markdown
---
marp: true
theme: default
style: |
  .stat-grid { display: flex; gap: 32px; justify-content: center; margin: 32px 0; }
  .stat-box { background: #f7fafc; border: 1px solid #e2e8f0; padding: 24px 32px; border-radius: 8px; text-align: center; min-width: 160px; }
  .stat { font-size: 2.4em; font-weight: bold; color: #1a365d; line-height: 1.1; }
  .stat-label { font-size: 0.65em; color: #718096; display: block; margin-top: 2px; }
---

# Headline Metric

<div class="stat-grid">
  <div class="stat-box">
    <div class="stat">$1.2M</div>
    <div class="stat-label">Q1 Revenue</div>
  </div>
  <div class="stat-box">
    <div class="stat">3,450</div>
    <div class="stat-label">Active Customers</div>
  </div>
  <div class="stat-box">
    <div class="stat">94%</div>
    <div class="stat-label">Retention</div>
  </div>
</div>
```

Requires `--html` flag at export.

---

## Two-Column (No HTML — Split Background)

```markdown
![bg left:40%](./photo.jpg)

# Right-Side Content

- Bullet A
- Bullet B
- Bullet C

The image takes 40% on the left.
```

---

## Two-Column (Flexbox)

```markdown
<style>
.cols { display: flex; gap: 40px; }
.cols > div { flex: 1; }
</style>

<div class="cols">
<div>

## Left

- Point A
- Point B

</div>
<div>

## Right

- Point C
- Point D

</div>
</div>
```

Requires `--html` flag.

---

## Mermaid (Default Diagram Tool)

````markdown
# Pipeline

```mermaid
graph LR
    A[Web App] --> B[Sync]
    C[Mobile App] --> B
    B --> D[(Database)]
    D --> E[Dashboard]
```
````

---

## Directive Quick Reference

```
GLOBAL (whole deck):              LOCAL (per slide, propagates forward):
  theme: default                    paginate: true / false / hold / skip
  style: |                          header: 'text'
    section { ... }                 footer: 'text'
  headingDivider: 2                 class: lead
  size: 16:9                        backgroundColor: #fff
  math: katex / mathjax             backgroundImage: url(...)
  title: "My Deck"                  color: #333
                                    transition: fade 0.5s

SCOPED (single slide, prefix _):  IMAGE SYNTAX:
  _paginate: false                  ![w:300px](img.png)
  _class: invert                    ![bg](img.jpg)
  _backgroundColor: #000            ![bg left:40%](img.jpg)
  _transition: zoom                 ![bg contain](img.jpg)
                                    ![blur:3px](img.jpg)
                                    ![brightness:1.5 grayscale:1](img.jpg)
```

---

## Common Export Commands

```bash
# HTML (default)
npx marp -c marp.config.js slides.md

# PDF (note: --allow-local-files for embedded images)
npx marp -c marp.config.js slides.md -o deck.pdf --allow-local-files

# PPTX
npx marp -c marp.config.js slides.md -o deck.pptx --allow-local-files

# PNG export per slide
npx marp -c marp.config.js --images png slides.md

# Watch mode (rebuild on save)
npx marp -c marp.config.js -w slides.md

# Preview window + watch
npx marp -c marp.config.js -p -w slides.md

# Speaker notes embedded as PDF annotations
npx marp -c marp.config.js --pdf --pdf-notes slides.md

# Custom theme
npx marp -c marp.config.js --theme ./mytheme.css slides.md

# Enable all HTML tags (for <div>-based layouts)
npx marp -c marp.config.js --html slides.md
```

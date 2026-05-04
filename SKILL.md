---
name: marp
description: Generate Marp slide decks (.md → HTML/PDF/PPTX). Use when the user asks for slides, a deck, a presentation, asks to author or edit .md files with marp frontmatter, or asks to convert a report or doc into a deck. Covers frontmatter, themes, mermaid diagrams (default), layout, code blocks, export, and gotchas.
---

# Marp Slide Decks

> **Core directive: prefer visual representations (diagrams, charts, layouts) over text-heavy slides.** Mermaid is the first-choice diagram tool. Drop down to fallbacks (matplotlib, D2, PlantUML) only when mermaid cannot express what you need.

## When to Use This Skill

- User mentions Marp, slides, slide deck, presentation, .pptx, slides.md
- User asks to turn a doc/report/analysis into a deck
- User edits or creates a `.md` file with `marp: true` frontmatter

## Core Directive — Visual Over Textual

A flow shown as a diagram communicates faster than the same content as bullets.
**If a slide has more than ~5 bullets or a paragraph longer than ~2 lines, the answer to "would a diagram express this better?" is almost always yes.**

Mermaid handles flows, sequences, architecture, ER, Gantt, state machines, journeys, and class diagrams. Use other tools only when mermaid cannot express it (see `diagrams.md`).

**When Kroki.io is down or offline viewing matters:** use the HTML/CSS flow-diagram pattern in `gotchas.md` instead of mermaid. Self-contained, no external deps.

## Decision Tree — Which File to Load

| Need | Load |
|------|------|
| Authoring my first deck — frontmatter, mermaid usage, basics | `primer.md` |
| Frontmatter / directive reference, slide structure, scoping | `directives.md` |
| Picking a theme or writing a custom theme | `themes.md` |
| Multi-column, custom CSS, image filters, backgrounds | `styling.md` |
| Code-heavy technical deck | `code-blocks.md` |
| Mermaid is not the right fit (real data charts, UML, sketch aesthetic) | `diagrams.md` |
| CLI flags beyond the basics (server mode, parallel, browsers, metadata) | `export.md` |
| Math, speaker notes, transitions, custom engines | `advanced.md` |
| Something is breaking or behaving unexpectedly | `gotchas.md` |
| I need a starting template | `cheatsheet.md` |
| Sharing this skill to another project | `INSTALL.md` |

For everyday "make me a deck about X" tasks, `primer.md` plus this file is sufficient.

## One-Time Project Setup

The skill folder ships a reference `marp.config.js`. Each project needs:

1. **Install dependencies** (not always saved to package.json):
   ```bash
   npm install -D @marp-team/marp-cli @kazumatu981/markdown-it-kroki
   ```
2. **Copy `marp.config.js`** from this skill folder to the project root.
3. **Verify**: `npx marp --version` prints `4.x`.

If `marp.config.js` is missing at the project root, the Kroki+mermaid plugin will not load — inline mermaid blocks render as raw text rather than diagrams.

## Standard Build Commands

```bash
npx marp -c marp.config.js slides.md -o deck.html
npx marp -c marp.config.js slides.md -o deck.pdf --allow-local-files
npx marp -c marp.config.js slides.md -o deck.pptx --allow-local-files
npx marp -c marp.config.js -w slides.md          # watch mode (re-renders on save)
npx marp -c marp.config.js -p -w slides.md       # preview window + watch
```

For exports involving local images, **always** pass `--allow-local-files` — without it, PDF/PPTX silently produce blank images.

## File Map

```
.claude/skills/marp/
├── SKILL.md          ← entrypoint (you are here)
├── primer.md         ← quick start, mermaid pattern, image basics, top gotchas
├── directives.md     ← frontmatter + local/global/scoped directives + slide structure
├── themes.md         ← built-in themes, class variants, custom theme authoring
├── styling.md        ← <style> blocks, multi-column, image filters, backgrounds
├── code-blocks.md    ← syntax highlighting, Highlight.js customization
├── diagrams.md       ← non-mermaid fallbacks (matplotlib, D2, PlantUML, Kroki curl)
├── export.md         ← full CLI flag reference
├── advanced.md       ← math, speaker notes, 33 transitions, custom engines
├── gotchas.md        ← every known footgun in one place
├── cheatsheet.md     ← starting templates + directive quick-reference
├── marp.config.js    ← reference Kroki+Marp config (copy to project root)
└── INSTALL.md        ← copying this skill into another project
```

## Sources

- [Marp Official Site](https://marp.app/)
- [Marpit Directives](https://marpit.marp.app/directives)
- [Marp CLI](https://github.com/marp-team/marp-cli)
- [mermaid.js docs](https://mermaid.js.org/)
- [Kroki](https://kroki.io/)

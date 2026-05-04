# claude-marp-skill

A drop-in [Claude Code](https://claude.com/claude-code) skill for generating [Marp](https://marp.app/) slide decks from markdown.

The skill auto-activates whenever you ask Claude Code for slides, a deck, a presentation, or to convert a doc into a deck. It ships an opinionated default — **prefer visual representations (diagrams, charts, layouts) over text-heavy slides** — and uses inline mermaid (via the Kroki+Marp plugin) as the first-choice diagram tool.

## Why this exists

Authoring decks with Claude Code without context tends to produce bullet-list slides that look like wikis. This skill changes the default: when Claude reads it, the first instinct becomes "what diagram expresses this?" not "how many bullets fit?". It also catches the gotchas (slide overflow, Kroki flakiness, `--allow-local-files` for PDFs, etc.) that bite first-time users.

## Install (3 commands)

```bash
# 1. Clone the repo into your project's skills folder
git clone https://github.com/dtorrescmwl/claude-marp-skill .claude/skills/marp

# 2. Install the npm deps
npm install -D @marp-team/marp-cli @kazumatu981/markdown-it-kroki

# 3. Copy the reference Kroki+Marp config to project root
cp .claude/skills/marp/marp.config.js .
```

That's it. Claude Code auto-discovers the skill via the `name`/`description` frontmatter in `SKILL.md` — **no edits to `CLAUDE.md` or `MEMORY.md` required** in the target project.

To verify: ask Claude Code to "make me a one-slide deck about anything" inside the project. The `marp` skill should appear in the available-skills list during that session.

## What's in the skill

| File | Purpose |
|------|---------|
| `SKILL.md` | Auto-loaded entrypoint — core directive + decision tree + setup |
| `primer.md` | Quick start for the 90% case (frontmatter, mermaid, images, top gotchas) |
| `directives.md` | Full frontmatter + scoping reference, slide structure |
| `themes.md` | Built-in themes, class variants, custom theme authoring |
| `styling.md` | `<style>` blocks, multi-column, image filters, backgrounds |
| `code-blocks.md` | Highlight.js, syntax highlighting customization |
| `diagrams.md` | Non-mermaid fallbacks (matplotlib, D2, PlantUML, Kroki via curl) |
| `export.md` | Full CLI flag reference (PDF, PPTX, server mode, etc.) |
| `advanced.md` | Math, speaker notes, 33 transitions, custom engines |
| `gotchas.md` | All known footguns + diagnostics table |
| `cheatsheet.md` | Templates and quick reference |
| `marp.config.js` | Kroki+Marp plugin config (copy to project root) |
| `INSTALL.md` | Detailed install scenarios (submodule, alternative paths) |

## Build commands (after install)

```bash
npx marp -c marp.config.js slides.md -o deck.html
npx marp -c marp.config.js slides.md -o deck.pdf --allow-local-files
npx marp -c marp.config.js slides.md -o deck.pptx --allow-local-files
npx marp -c marp.config.js -w slides.md          # watch mode
npx marp -c marp.config.js -p -w slides.md       # preview window + watch
```

For PDF/PPTX exports involving local images, **always** pass `--allow-local-files` — without it, the output silently produces blank images.

## Update path

The skill is fully self-contained. To pull updates:

```bash
cd .claude/skills/marp
git pull
```

Or, if installed via copy rather than clone, diff against the latest `main` and copy over.

## License

MIT — see [LICENSE](./LICENSE).

## Sources

- [Marp Official Site](https://marp.app/)
- [Marpit Directives](https://marpit.marp.app/directives)
- [Marp CLI](https://github.com/marp-team/marp-cli)
- [mermaid.js docs](https://mermaid.js.org/)
- [Kroki](https://kroki.io/)

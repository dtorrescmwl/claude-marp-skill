# Installing the Marp Skill in Another Project

> Drop-in instructions for copying this skill into a new project. Three minutes, no per-project doc wiring.

---

## Quick Install (Recommended: Copy)

From the source project (where this skill lives) into a target project:

```bash
# 1. Copy the skill folder
cp -r path/to/source/.claude/skills/marp  path/to/target/.claude/skills/marp

# 2. Install npm deps in the target project
cd path/to/target
npm install -D @marp-team/marp-cli @kazumatu981/markdown-it-kroki

# 3. Copy the reference config to the target project root
cp .claude/skills/marp/marp.config.js .

# 4. Verify
npx marp --version    # should print 4.x
```

That's it. Claude Code auto-detects the skill from the `name` and `description` in `SKILL.md` frontmatter — no edits to the target project's `CLAUDE.md` or `MEMORY.md` required.

---

## Alternative: Git Submodule

For projects where you want to pull skill updates back from a shared repo:

```bash
cd path/to/target/.claude/skills
git submodule add <skill-repo-url> marp
```

Then run steps 2–4 from the Quick Install above.

To pull updates later:

```bash
cd .claude/skills/marp
git pull
```

---

## Verifying the Install

After install, ask Claude Code "make me a one-slide deck about X" inside the target project. The skill should activate (you'll see `marp` in the available skills list during the session). If it doesn't:

- Confirm `.claude/skills/marp/SKILL.md` exists and starts with the `---` frontmatter block
- Confirm the `name:` and `description:` fields in the frontmatter are present
- Restart the Claude Code session — skills are scanned on session start

To test the toolchain end-to-end, render a deck with mermaid:

```bash
cat > test.md << 'EOF'
---
marp: true
---

# Test Deck

\`\`\`mermaid
graph LR
    A --> B --> C
\`\`\`
EOF

npx marp -c marp.config.js test.md -o test.html
```

Open `test.html`. If the mermaid block renders as a diagram, you're done. If it renders as raw text, `marp.config.js` isn't being found at the project root.

---

## What This Skill Does NOT Bring

- **No CLAUDE.md edits in the target project** — auto-activation by description match handles that.
- **No MEMORY.md edits.** Project-specific lessons live in the target's own auto-memory.
- **No `slides/` folder template.** Deck layout per project is the user's choice.
- **No theme files.** If you have a corporate theme CSS, copy it separately.

---

## Updating the Skill

If you've made improvements in one project and want to sync them back to a shared repo or another project, the canonical source is wherever you've decided to keep it (usually the repo this skill was first developed in). The folder is fully self-contained — just diff and copy.

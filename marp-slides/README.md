# 🎴 marp-slides

> Generate beautiful presentations from plain Markdown using [Marp](https://marp.app) — designed to work with any AI coding agent.

---

## What This Skill Does

Tell your AI agent to *"create a presentation on X"* and it will:

1. Write a structured Markdown file using Marp syntax
2. Build it into HTML, PDF, or PPTX using Marp CLI
3. Deliver a professional deck — no PowerPoint, no drag-and-drop, just code

---

## Prerequisites

Install Marp CLI once on your machine:

```bash
npm install -g @marp-team/marp-cli
```

Verify:
```bash
marp --version
```

---

## Installation by Agent

---

### 🤖 GitHub Copilot CLI

Copilot CLI picks up skills from your `.github/copilot-instructions.md` or a `.copilot/instructions.md` in your repo.

**Option A — Repo-level (per project):**

```bash
mkdir -p .github
cat ~/.openclaw/workspace/koushik-skills/marp-slides/SKILL.md >> .github/copilot-instructions.md
```

**Option B — Global (all repos):**

Add the SKILL.md content to your global Copilot instructions file:

```bash
# macOS/Linux
cat ~/.openclaw/workspace/koushik-skills/marp-slides/SKILL.md >> ~/.config/github-copilot/instructions.md

# Windows
type %USERPROFILE%\.openclaw\workspace\koushik-skills\marp-slides\SKILL.md >> %APPDATA%\GitHub Copilot\instructions.md
```

Then in any terminal session:

```
gh copilot suggest "create a presentation on AI agents in enterprise"
```

---

### 💻 GitHub Copilot (VS Code / JetBrains)

1. Open VS Code
2. Open the Command Palette → `Copilot: Open Instructions File`
   - Or manually create `.github/copilot-instructions.md` in your workspace
3. Paste the contents of `SKILL.md` into the instructions file
4. In Copilot Chat, type:

```
@workspace Create a Marp presentation on the future of software engineering
```

Copilot will generate the `.md` file. Then build it:

```bash
marp presentation.md --pdf
```

---

### 🧠 Claude Code (Anthropic)

Claude Code reads `CLAUDE.md` in your project root as persistent instructions.

```bash
# In your project root
cat ~/.openclaw/workspace/koushik-skills/marp-slides/SKILL.md >> CLAUDE.md
```

Or reference the skill file directly when starting a session:

```bash
claude --context ~/.openclaw/workspace/koushik-skills/marp-slides/SKILL.md
```

Then ask:

```
Create a 10-slide Marp presentation on building AI agents with Azure
```

---

### 🐾 OpenClaw (Po)

The skill is already available in the `koushik-skills` workspace. Just ask Po directly:

```
Create a Marp presentation on [topic]
```

Po will generate the `.md` file in the workspace and run Marp CLI to build the output.

---

### 🔧 Copilot Workspace / GitHub Spark

In Copilot Workspace, add the SKILL.md as a context file when creating a new task:

1. Start a new Copilot Workspace task
2. Click **Add context** → **File**
3. Upload or paste `SKILL.md`
4. Describe your presentation task

---

### ⚡ Any Agent (Universal Method)

Copy the skill content into your agent's system prompt or context window:

```bash
cat ~/.openclaw/workspace/koushik-skills/marp-slides/SKILL.md
```

Paste the output as a system message or context file for any LLM-based agent.

---

## Usage Examples

Once installed in any agent, try these prompts:

```
Create a 10-slide Marp presentation on "The Future of Software Engineering"
audience: enterprise tech leaders
theme: gaia
export: PDF
```

```
Turn this outline into a Marp deck: [paste outline]
```

```
Create a technical deep-dive on Azure AI Foundry for a developer audience
include: architecture diagram slide, code examples, benchmark table
```

```
Make a 5-slide executive summary presentation from this document: [paste content]
```

---

## Build Commands Reference

```bash
# HTML (default — open in browser)
marp slides.md

# PDF
marp slides.md --pdf

# PowerPoint
marp slides.md --pptx

# Live preview (auto-reloads on save)
marp slides.md --html --watch

# Custom output filename
marp slides.md --pdf --output my-deck.pdf

# Use a custom theme
marp slides.md --theme my-theme.css --pdf
```

---

## Folder Structure

```
marp-slides/
├── SKILL.md                     ← Core agent instructions (load this)
├── README.md                    ← This file
├── references/
│   └── frameworks.md            ← Marp vs Reveal.js vs Slidev comparison
└── assets/
    ├── starter-template.md      ← General purpose slide template
    └── tech-talk-template.md    ← Developer / tech talk template
```

---

## Tips

- **Themes:** `default`, `gaia`, `uncover` — or bring your own CSS
- **Speaker notes:** `<!-- note: your note here -->` under any slide
- **Image backgrounds:** `![bg](image.jpg)` or `![bg left:40%](image.jpg)`
- **Two-column layout:** `![bg right:50%](image.jpg)` + text on left half
- **Math:** `$inline$` or `$$block$$` (KaTeX)
- **Page numbers:** `paginate: true` in frontmatter

---

## Links

- [Marp Official Site](https://marp.app)
- [Marp CLI GitHub](https://github.com/marp-team/marp-cli)
- [Marp VS Code Extension](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
- [Marp Themes Gallery](https://github.com/marp-team/marp-core/tree/main/themes)

---

*Part of [koushik-skills](https://github.com/element824/koushik-skills) — a collection of reusable agent skills.*

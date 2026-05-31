---
name: marp-slides
description: Generate, build, and export professional presentations using Marp (Markdown Presentation Ecosystem). Use when asked to create slides, a presentation, a deck, or a slideshow from a topic, outline, or content. Converts Markdown to HTML, PDF, or PPTX. Works with Copilot CLI, GitHub Copilot, Claude Code, OpenClaw, and any agent that can write files and run shell commands. Triggers on phrases like "create a presentation", "make slides", "build a deck", "generate a slideshow", "turn this into slides", "create a Marp presentation".
---

# marp-slides

Generate beautiful presentations from plain Markdown using [Marp](https://marp.app).

## Workflow

1. **Write** a `.md` file with Marp frontmatter and slide content
2. **Build** using Marp CLI
3. **Export** to HTML (web), PDF, or PPTX as needed

## Quick Start

### Install Marp CLI (once)
```bash
npm install -g @marp-team/marp-cli
```

### Minimal slide file
```markdown
---
marp: true
theme: default
---

# Title Slide
Subtitle here

---

## Slide Two
- Point one
- Point two
```

### Build commands
```bash
marp slides.md                    # → slides.html
marp slides.md --pdf              # → slides.pdf
marp slides.md --pptx             # → slides.pptx
marp slides.md --html --watch     # live preview
```

## Creating Slides from a Prompt

When asked to create a presentation on a topic:

1. Ask for (or infer): topic, audience, number of slides, output format, theme
2. Generate a `.md` file using the slide templates in `assets/`
3. Run Marp CLI to build the output
4. Report the output file path

**Default assumptions if not specified:**
- Theme: `default`
- Slides: 8–12
- Output: HTML + PDF
- Filename: kebab-case of topic (e.g., `ai-future-of-work.md`)

## Slide Structure Guidelines

- Slide 1: Title + subtitle + presenter name/date
- Slides 2–3: Context / problem statement
- Slides 4–8: Main content (one idea per slide)
- Slide 9–10: Key takeaways / summary
- Slide 11: Q&A / Thank you
- Keep bullet points to 3–5 per slide
- Use `---` to separate slides

## Themes

| Theme | Use case |
|-------|----------|
| `default` | Clean, general purpose |
| `gaia` | Bold, high-contrast |
| `uncover` | Minimal, modern |

Custom CSS: add `<style>` block after frontmatter or use `--theme-set` with a `.css` file.

## Advanced Features

- **Speaker notes**: Add `<!-- note: your note here -->` below a slide
- **Image backgrounds**: `![bg](image.jpg)` or `![bg left:40%](image.jpg)`
- **Two columns**: Use `![bg right:50%](image.jpg)` + text on left
- **Math**: Wrap in `$...$` (inline) or `$$...$$` (block) — KaTeX supported
- **Diagrams**: Embed Mermaid via plugin or use image exports

## Reference Files

- `references/frameworks.md` — Full comparison of Marp vs Reveal.js vs Slidev vs Impress.js
- `assets/starter-template.md` — Ready-to-use slide template (copy and edit)
- `assets/tech-talk-template.md` — Template for technical/developer talks

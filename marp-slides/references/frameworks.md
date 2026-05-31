# Presentation Framework Comparison (2025–2026)

## Summary

| Feature | Marp | Reveal.js | Slidev | Impress.js |
|---------|------|-----------|--------|------------|
| **Write in** | Markdown | HTML / Markdown | Markdown + Vue | HTML / CSS |
| **Learning curve** | ⭐ Easy | ⭐⭐ Medium | ⭐⭐ Medium | ⭐⭐⭐ Hard |
| **Export HTML** | ✅ | ✅ | ✅ | ✅ |
| **Export PDF** | ✅ native CLI | ✅ browser print | ✅ native CLI | Manual |
| **Export PPTX** | ✅ | ❌ (need tool) | ✅ | ❌ |
| **VS Code plugin** | ✅ excellent | 🟡 partial | ✅ good | ❌ |
| **Live preview** | ✅ --watch | ✅ | ✅ HMR (Vite) | ❌ |
| **Code highlighting** | ✅ | ✅ | ✅ + animated | ❌ |
| **Live coding demo** | ❌ | 🟡 manual | ✅ Monaco editor | ❌ |
| **Transitions** | 🟡 basic | ✅ rich | ✅ rich | ✅ 3D zoom |
| **Speaker notes** | ✅ | ✅ | ✅ | ❌ |
| **Presenter mode** | ✅ | ✅ | ✅ advanced | ❌ |
| **Custom CSS/themes** | ✅ | ✅ | ✅ UnoCSS | ✅ |
| **Mermaid diagrams** | 🟡 plugin | 🟡 plugin | ✅ built-in | ❌ |
| **Math (LaTeX)** | ✅ KaTeX | ✅ MathJax | ✅ KaTeX | ❌ |
| **AI-agent friendly** | ✅✅ best | ✅ good | ✅ good | ❌ |
| **GitHub Pages deploy** | ✅ | ✅ | ✅ | ✅ |
| **Free & open source** | ✅ MIT | ✅ MIT | ✅ MIT | ✅ MIT |
| **Best for** | AI-gen / quick slides | Custom web pres. | Dev tech talks | Wow-factor |

## When to Choose Each

### Marp — Best for AI agents & quick workflows
- Pure Markdown → any LLM can generate it naturally
- CLI-first: one command builds PDF/HTML/PPTX
- No framework knowledge needed in the prompt
- Works seamlessly with Copilot CLI, Claude Code, OpenClaw
- Best for: training decks, proposals, internal slides, AI-generated content

### Reveal.js — Best for custom web presentations
- HTML/CSS/JS full control
- Rich plugin ecosystem (50+ plugins)
- Scroll view (v5) — slides become a scrollable webpage
- Best for: interactive demos, workshops, embedded web content

### Slidev — Best for live developer talks
- Vue components inside slides
- Shiki Magic Move — animated code transitions
- Monaco editor for live coding
- Webcam overlay, drawing mode
- Best for: conference talks, coding demos, teaching sessions

### Impress.js — Best for cinematic storytelling
- 3D zoom/pan/rotate between slides
- Visual impact over structure
- Best for: marketing pitches, creative presentations

## AI Agent Workflow Comparison

| Workflow step | Marp | Reveal.js | Slidev |
|--------------|------|-----------|--------|
| Generate content | Write .md file | Write HTML sections | Write .md file |
| Build | `marp file.md` | Serve index.html | `slidev build` |
| Export PDF | `marp file.md --pdf` | Chrome print-to-PDF | `slidev export` |
| Complexity | Low | Medium | Medium |
| Node required | Yes (marp-cli) | No (static) | Yes (node + vite) |

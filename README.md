<div align="center">

# Open Carrusel AE

### Chat with Claude. Design Instagram carousels. Export pixel-perfect PNGs.

**Customized by Adel Eid. Local-first. Open source. One command to start.**

[![License: MIT](https://img.shields.io/badge/license-MIT-1a1a2e.svg?style=flat-square)](./LICENSE)
[![Built with Claude](https://img.shields.io/badge/built%20with-Claude-e94560.svg?style=flat-square)](https://claude.ai)
[![Customized by Adel Eid](https://img.shields.io/badge/customized%20by-Adel%20Eid-1a1a2e.svg?style=flat-square)](https://github.com/Adeleid)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000.svg?style=flat-square)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-149eca.svg?style=flat-square)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6.svg?style=flat-square)](https://www.typescriptlang.org)
[![Tailwind v4](https://img.shields.io/badge/Tailwind-v4-38bdf8.svg?style=flat-square)](https://tailwindcss.com)

![Dashboard](./docs/screenshots/dashboard.png)

</div>

---

## Table of contents

- [Why Open Carrusel AE](#-why-open-carrusel-ae)
- [See it in action](#-see-it-in-action)
- [Quickstart](#-quickstart)
- [What you can do](#-what-you-can-do)
- [How the AI agent works](#-how-the-ai-agent-works)
- [Slash commands](#-slash-commands)
- [Architecture](#-architecture)
- [Tech stack](#-tech-stack)
- [Project structure](#-project-structure)
- [Configuration](#%EF%B8%8F-configuration)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#%EF%B8%8F-roadmap)
- [About this version](#-about-this-version)
- [License](#-license)

---

## ✨ Why Open Carrusel AE

Open Carrusel AE is a local-first AI carousel design tool customized by **Adel Eid**.

It helps creators, marketers, designers, and brands create Instagram carousel slides faster by combining an AI chat workflow with editable HTML/CSS slides and pixel-perfect PNG export.

Instead of using generic templates, you can chat with Claude and generate unique carousel slides based on your idea, brand style, colors, tone of voice, and visual direction.

The goal of this version is simple:

**Create better social media carousel content faster, with more control, without depending on closed platforms or repetitive templates.**

---

## 🎬 See it in action

**Dashboard** — your carousels, templates, and one-click export.

![Dashboard](./docs/screenshots/dashboard.png)

**Editor** — chat panel, live preview, and drag-reorderable slide filmstrip.

![Editor](./docs/screenshots/editor.png)

---

## 🚀 Quickstart

First run may take 1–2 minutes because Puppeteer downloads Chromium for PNG export. After that, every launch is much faster.

### One-command path with Claude Code

1. Install [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and authenticate.
2. Clone and open the repo:

```bash
git clone https://github.com/Adeleid/open-carrusel-main-AE.git
cd open-carrusel-main-AE
claude
```

3. In Claude Code, type:

```bash
/start
```

That is it. Dependencies install, the dev server starts, and the browser opens.

### Manual path

```bash
git clone https://github.com/Adeleid/open-carrusel-main-AE.git
cd open-carrusel-main-AE
npm run setup
npm run dev
```

Then open:

```text
http://localhost:3000
```

---

## 🧰 What you can do

- Generate Instagram carousel slides by chatting with Claude.
- Create slide content using HTML/CSS instead of fixed templates.
- Edit and improve slides using natural language.
- Export slides as pixel-perfect PNG files.
- Use Instagram-ready aspect ratios:
  - 1:1 — 1080×1080
  - 4:5 — 1080×1350
  - 9:16 — 1080×1920
- Set brand configuration:
  - Brand name
  - Colors
  - Fonts
  - Logo
  - Style keywords
- Save carousels as reusable templates.
- Upload reference images for visual inspiration.
- Drag and reorder slides.
- Preview slides before exporting.
- Generate captions and hashtags.
- Keep all data local on your machine.

---

## 💬 How the AI agent works

The in-app agent uses the **Claude CLI** as a subprocess from the `/api/chat` route.

When you ask for a slide, Claude can:

1. Read the current brand configuration.
2. Understand the active carousel state.
3. Generate the slide as complete HTML/CSS.
4. Add or update slides through the app API.
5. Show the result immediately inside the editor.

Slides are stored as body-level HTML and wrapped into a full document using:

```text
src/lib/slide-html.ts
```

The same rendering logic is used for:

- Live preview inside the editor.
- PNG export through Puppeteer.

This keeps preview and export consistent.

---

## 🛠 Slash commands

Use these inside Claude Code:

| Command | What it does |
|---|---|
| `/start [port]` | Install dependencies, seed data, run the app, and open the browser |
| `/stop [port]` | Stop the dev server |
| `/reset` | Reset local data and seed defaults |
| `/doctor` | Run setup diagnostics |

You can also run:

```bash
npm run setup
npm run dev
npm run build
npm run doctor
```

---

## 🏗 Architecture

```mermaid
flowchart LR
  U(["Browser :3000"])
  C["Chat Panel"]
  P["Slide Preview iframe"]
  F["Slide Filmstrip"]
  API["/api/chat"]
  CCLI["Claude CLI subprocess"]
  SLIDES["Slides API"]
  DATA[("Local JSON Data")]
  EXP["Export API"]
  PUP["Puppeteer"]
  ZIP{{"ZIP of PNGs"}}

  U --> C
  U --> P
  U --> F
  C --> API
  API --> CCLI
  CCLI --> SLIDES
  SLIDES <--> DATA
  P <--> SLIDES
  F <--> SLIDES
  U --> EXP
  EXP --> PUP
  PUP --> ZIP
  ZIP --> U
```

### Main idea

- Local-first single-user app.
- No cloud database.
- No required external account except Claude Code for AI generation.
- Slides are generated as HTML/CSS.
- Export is handled locally through Puppeteer.
- Data is stored in local JSON files.

---

## 📦 Tech stack

| Layer | Tool |
|---|---|
| Framework | Next.js 16 |
| UI | React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 |
| UI primitives | Radix UI |
| Icons | lucide-react |
| Drag and drop | dnd-kit |
| AI agent | Claude CLI |
| Image export | Puppeteer + Sharp |
| ZIP export | Archiver |
| Storage | Local JSON files |

---

## 📁 Project structure

```text
open-carrusel-main-AE/
├── .claude/
│   └── commands/
├── data/
├── docs/
│   └── screenshots/
├── public/
│   └── uploads/
├── scripts/
│   ├── setup.mjs
│   └── doctor.mjs
├── src/
│   ├── app/
│   │   ├── api/
│   │   ├── carousel/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   ├── lib/
│   └── types/
├── CLAUDE.md
├── LICENSE
├── README.md
├── next.config.ts
├── package.json
└── tsconfig.json
```

---

## ⚙️ Configuration

### Environment variables

The setup script can create `.env.local` automatically when it detects Claude CLI.

You can also set:

```bash
CLAUDE_CLI_PATH=/path/to/claude
```

### Brand config

Brand configuration is stored locally in:

```text
/data/brand.json
```

It can include:

- Brand name
- Brand colors
- Fonts
- Logo
- Style keywords

### Templates

Templates are saved locally in:

```text
/data/templates.json
```

### Uploads

Uploaded reference images and logos are stored in:

```text
/public/uploads/
```

---

## 🩺 Troubleshooting

### Node version issue

If you see an error saying Node v18 is detected and Node 20+ is required, install Node 20 or later.

Check your version:

```bash
node -v
```

### Claude CLI not found

Install Claude Code and authenticate.

Then check:

```bash
which claude
```

If Claude is installed somewhere else, set the path in `.env.local`.

### Port 3000 is already in use

Stop the current server or run the app on another port:

```bash
npm run dev -- -p 3001
```

### Export fails

This is usually related to Puppeteer or Chromium.

Try:

```bash
rm -rf node_modules
npm install
```

Then run again:

```bash
npm run dev
```

### Run diagnostics

```bash
npm run doctor
```

---

## 🗺️ Roadmap

Possible future improvements:

- Multi-language carousel generation.
- Arabic content presets.
- Brand voice presets.
- More carousel templates.
- Reels storyboard mode.
- Better export options.
- Social media caption variations.
- More design style presets.
- Hosted demo version.

---

## 👋 About this version

**Open Carrusel AE** is customized and maintained by **Adel Eid**.

This version is prepared for creators, designers, marketers, and brands who want to generate better visual content using AI while keeping control over their workflow.

### Maintained by

- **Adel Eid**
- **GitHub:** [Adeleid](https://github.com/Adeleid)
- **Project:** Open Carrusel AE

### Focus

- AI-powered carousel design.
- Instagram-ready slide export.
- Local-first creative workflow.
- Brand-focused content creation.
- Faster design and marketing production.

---

## 📄 License

[MIT](./LICENSE) — free to use, modify, customize, and build on.

---

<div align="center">

**Customized with ❤️ by Adel Eid.**

*Built for creators, designers, marketers, and brands who create visual impact.*

</div>

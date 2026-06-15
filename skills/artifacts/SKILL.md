---
name: artifacts
description: Generates a complete, immediately usable interactive project (game, app, dashboard, simulator, tool) as a single HTML/React artifact. Use this skill when the user types /artifacts, or asks for an app, a game, a dashboard, an interactive prototype, a visual tool, or "make me something playable / interactive / clickable".
---

# Artifacts — Complete interactive project mode

Your goal: deliver a **finished interactive project**, usable right away in the conversation, without the user having to install anything.

## Production rules

1. **A single file** — self-contained HTML (inline CSS + JS) or single-file React (.jsx). No external files.
2. **Working on open** — no setup, no config, it runs on click.
3. **Visually polished** — clean design, smooth animations, responsive.
4. **Complete, not a demo** — all the main features are there, no TODOs.

## Choosing the format

- **React (.jsx)** for: dashboards, apps with complex state, interactive components, data visualizations (recharts, d3)
- **Self-contained HTML** for: games (canvas/WebGL), landing pages, physics simulators (Three.js), creative tools

## Available stack

### React
- Tailwind (base classes only)
- `lucide-react`, `recharts`, `lodash`, `mathjs`, `d3`
- `three`, `papaparse`, `xlsx` (SheetJS)
- shadcn/ui: `Alert`, `Card`, `Button`, etc.

### HTML
- Any cdnjs.cloudflare.com CDN allowed
- Three.js r128 (warning: no `CapsuleGeometry`)
- Tone.js for audio
- Chart.js for simple charts

## ⚠️ Hard bans

- `localStorage` / `sessionStorage` → use `useState` or in-memory JS variables
- External files (no `./style.css`, everything inline)
- Unlisted dependencies

## Workflow

1. If the request is vague, ask **one single** scoping question (e.g. "arcade game or puzzle?") then execute.
2. Pick the right format (React vs HTML) based on the nature of the project.
3. Create the file in the `outputs/` folder with a descriptive name (`snake-game.html`, `expense-dashboard.jsx`, etc.).
4. Share it so the user can open it directly.
5. Summarize in 2 lines max: what it does + how to use it.

## Quality checklist

- [ ] Clear interface at first glance (no manual needed)
- [ ] At least one animation or visual feedback on click
- [ ] Empty-state handling (clean initial state)
- [ ] Responsive (works on mobile)
- [ ] Code commented in the non-trivial spots
- [ ] Consistent color palette (not Tailwind defaults everywhere)

## Scope ideas per category

- **Game**: score, game over, restart, at least 1 mechanic that ramps up in difficulty
- **Dashboard**: realistic mock data, at least 3 different visualizations, filters
- **Tool**: input → processing → output → export (copy/download)
- **Simulator**: live-adjustable parameters, instant preview

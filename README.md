<div align="center">

![banner](https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:6C5CE7&height=180&section=header&text=Nurtured&fontColor=ffffff&fontSize=48&desc=A%20relationship%20companion%20web%20app%20designed%20in%20Stitch&descSize=16&descAlignY=72)

**A responsive relationship-companion web app: guided onboarding, weekly nudges, a Date Lab of curated ideas and a shared growth journal.**

![React](https://img.shields.io/badge/React-19-6C5CE7?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-6C5CE7?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-6C5CE7?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-6C5CE7?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-6C5CE7?style=flat-square)
[![CI](https://github.com/DheerajKhush/stitch-antigravity-relationship-helper/actions/workflows/ci.yml/badge.svg)](https://github.com/DheerajKhush/stitch-antigravity-relationship-helper/actions/workflows/ci.yml)

</div>

The application lives in [`nurtured/`](nurtured/). The rest of the repo is the Stitch design exports it was built from.

## Why

Relationship apps tend to be either clinical quizzes or generic chat. Nurtured explores a calmer take: a short, gender-aware onboarding, small daily nudges, intentional date ideas and a place to log appreciation and milestones. It was designed in Stitch and implemented with an AI coding assistant as a design-to-code experiment.

## Features

- **Onboarding flow:** splash, gender step, 10 questions across communication, connection, intimacy and trust, personalising step. Completion is remembered in `localStorage`.
- **Home dashboard:** nudges with configurable frequency and categories (communication, planning, appreciation) and a growth score.
- **Date Lab:** curated date ideas filtered by All, Home, Outdoor, Budget and Luxury.
- **Growth Log:** entries typed as appreciation, memory or milestone, by me or partner.
- **Settings:** nudge frequency and category toggles.
- **Design system:** Tailwind tokens and glass-style surfaces documented in `nurtured/lumina_growth/DESIGN.md`.

State is client-side only (React context); there is no backend or account system yet.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS 4, lucide-react, ESLint.

## Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#6C5CE7','primaryTextColor':'#fff','lineColor':'#6C5CE7'}}}%%
flowchart LR
  A[Stitch HTML exports] --> B[Vite + React app]
  B --> C[AppProvider context]
  C --> D[Home / Date Lab / Growth Log / Settings]
  C --> E[localStorage flag]
```

## Getting started

Prerequisites: Node 20+.

```bash
cd nurtured
npm ci
npm run dev
```

## Scripts

Run from `nurtured/`.

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run lint` | Run ESLint (currently reports 2 `no-explicit-any` errors) |
| `npm run preview` | Preview the production build |

## Roadmap

- [x] Onboarding, Home, Date Lab, Growth Log, Settings
- [x] CI building the app
- [ ] Fix outstanding lint errors and gate CI on lint
- [ ] Persist nudges and log entries
- [ ] Partner sync (backend and auth)
<!-- - [ ] Screenshots in the README -->

## License

MIT, see [LICENSE](LICENSE).

---
Built by [Dheeraj Khushalani](https://github.com/DheerajKhush) · [LinkedIn](https://www.linkedin.com/in/dheeraj-khushalani) · [Medium](https://medium.com/@dheerajkhushalani2000)

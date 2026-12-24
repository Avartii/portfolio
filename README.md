# Avarti Rastogi: full-stack developer portfolio

My developer portfolio, with a command terminal, project case studies and an experience timeline.

**Live site:** https://avarti-rastogi.vercel.app
**Data analyst portfolio:** https://data-analyst-portfolio-wheat.vercel.app

## Features

- **Command terminal** (`Ctrl+K` or `⌘K`) with commands such as `projects`, `skills`, `exp` and `open <id>`, plus command history
- **Project cards** with overview, architecture and impact tabs
- **Skills section** with category filters and live search
- **Four colour themes**
- **Sound effects** made with the Web Audio API, with a mute button

## Tech stack

React 19, Vite 5, plain CSS with custom properties, Lucide icons and Oxlint. There is no UI framework.

## Run it locally

```bash
git clone https://github.com/Avartii/portfolio.git
cd portfolio
npm install
npm run dev       # http://localhost:5173
npm run build     # production build in dist/
npm run lint
```

## Structure

| Path | What it is |
|---|---|
| `src/data/portfolioData.js` | All site content. Edit this file to update the site |
| `src/components` | Page sections and the terminal |
| `src/utils/soundEffects.js` | Web Audio sounds |
| `src/index.css` | Theme colours and shared styles |

Every push to `main` is built by GitHub Actions.

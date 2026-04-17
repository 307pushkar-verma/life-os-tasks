# Life OS Tasks

<p align="center">
  <img src="public/icon-192x192.png" width="120" alt="Life OS Tasks Icon"/>
</p>

<p align="center">
  <strong>Your premium personal productivity OS</strong><br/>
  Track office & personal tasks · Daily journal · Goals · History
</p>

---

## Features

- 📊 **Dashboard** — Live summary of all tasks, completion rate, and pending items
- 🏢 **Office Tasks** — Manage professional deliverables with status tracking
- 🌿 **Personal Tasks** — Track personal goals and activities
- 📝 **Daily Updates** — Add a short daily update (max 15 words) against each task
- 📁 **History** — View all completed tasks with their update logs
- 📓 **Journal** — Write daily entries; auto-collapsed into day → week → month cards (6-month archive)
- 🎯 **Goals** — 3 short-term + 3 long-term goals for both Office and Personal life
- 🔐 **Login** — Name + Email login; session persisted in localStorage
- 📱 **PWA-ready** — Installable as an app on mobile and desktop

## Tech Stack

- Pure HTML + CSS + Vanilla JS (zero dependencies, zero build step)
- Data stored in browser `localStorage`
- Deployed via [Vercel](https://vercel.com) as a static site

## Project Structure

```
life-os-tasks/
├── public/
│   ├── index.html              ← Main app (all-in-one)
│   ├── manifest.json           ← PWA manifest
│   ├── favicon.ico
│   ├── favicon-16x16.png
│   ├── favicon-32x32.png
│   ├── apple-touch-icon.png
│   ├── icon-192x192.png
│   ├── icon-512x512.png
│   ├── icon-maskable-512x512.png
│   └── og-image.png
├── vercel.json                 ← Vercel deployment config
└── README.md
```

## Deploy to Vercel

### Option 1 — One-click via Vercel Dashboard

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repo
4. Set **Output Directory** to `public`
5. Click **Deploy** — done!

### Option 2 — Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

## Local Development

No build step needed. Just open `public/index.html` in your browser:

```bash
# Option A — open directly
open public/index.html

# Option B — simple local server
npx serve public
# or
python3 -m http.server 8080 --directory public
```

## Customisation

All app logic is in `public/index.html`. Data is persisted to `localStorage` under keys:
- `losT` — tasks
- `losJ` — journal entries
- `losG` — goals
- `losU` — user info (name + email)

---

Made with ❤️ using Life OS Tasks

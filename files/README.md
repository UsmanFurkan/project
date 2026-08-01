# site-project

A near-blank placeholder page, ready to deploy. Fill in during build week.

## Deploy options (pick one — all free)

### Option A — GitHub Pages (recommended if you already use GitHub)
1. Create a new **empty** repo on github.com (no README/license, so it doesn't conflict).
2. In this folder, run:
   ```
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git add -A
   git commit -m "Initial near-blank placeholder"
   git branch -M main
   git push -u origin main
   ```
3. On GitHub: repo → **Settings → Pages** → Source: `main` branch, `/ (root)` → Save.
4. Your URL: `https://YOUR_USERNAME.github.io/YOUR_REPO/` (live in ~1 min).

### Option B — Netlify (fastest, no git needed)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. Netlify gives you a live URL instantly (e.g. `random-name-123.netlify.app`).
4. Optional: claim a nicer subdomain in Site settings.

### Option C — Cloudflare Pages
1. https://dash.cloudflare.com → Workers & Pages → Create → Pages → **Connect to Git** (or "Direct Upload" if no repo yet).
2. Point it at this repo (or upload the folder directly).
3. Deploy — you get a `*.pages.dev` URL.

### Option D — Vercel
1. Push this repo to GitHub (see Option A steps 1–2).
2. https://vercel.com/new → Import the repo → Deploy (no config needed for a static site).
3. You get a `*.vercel.app` URL.

## Verify it's really live
- Open the URL on your laptop.
- Open the **same URL on your phone**, over cellular data (not the same wifi as your laptop) if possible, to confirm it's actually public and not just a local preview.

## Next: feed your Claude Project
In claude.ai, open (or create) your Project for this build → **Project knowledge** → add files:
- Identity kit
- Case studies
- Content map

This is a manual upload in the Claude.ai UI (Claude can't push files into a Project on your behalf from a chat).

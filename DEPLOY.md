# Deploy to Vercel

This is a static site: `index.html` (a copy of `Red Team Roadmap Checklist.html`) is the
deployable entrypoint that Vercel serves at the site root.

> Note: This repo was prepared inside a sandbox that cannot reach Vercel's network and has
> no Vercel credentials, so the deploy must be run from your own machine/CI.

## Option A — Vercel CLI

```bash
# install (once)
npm i -g vercel

# from the repo root, log in the first time
vercel login

# deploy a preview
vercel

# deploy to production (custom domain / live URL)
vercel --prod
```

## Option B — Vercel Dashboard (no CLI)

1. Go to https://vercel.com/new
2. Import this Git repository (or drag-and-drop the folder).
3. Framework Preset: **Other** (it's plain static HTML).
4. Build Command: leave empty. Output Directory: `.` (root).
5. Click **Deploy**.

## Keeping `index.html` in sync

`index.html` is a copy of `Red Team Roadmap Checklist.html`. After editing the
checklist, re-copy it:

```bash
cp "Red Team Roadmap Checklist.html" index.html
```

(Or just edit `index.html` directly — it's the file Vercel serves.)

# AGENTS.md — setlist-app (public)

Shared instructions for any AI agent working in this repo (Claude, Gemini/Antigravity, etc.).
CLAUDE.md only points here. This file is the single source of truth for the project.

Last updated: 2026-12-02

## Overview
Code for the Setlist home-screen web app (iPad on a mic stand), hosted on GitHub Pages. See README.md.
Song data and charts live in the private repo `Shanedwyer312/setlist-data`.

## Working rules
- Song data and charting rules live in the private repo `Shanedwyer312/setlist-data`. Read its AGENTS.md before any chart work.
- Never put lyrics or personal data in this repo. It's public.
- Must work fully offline. Bump `VERSION` in `sw.js` on every release so installed copies pick up the change.
- Keep explanations plain. The owner isn't a developer.
- Push changes straight to the repo. Don't hand over files to copy and paste.

## Current state
- Version 1.12.0 (`VERSION` in `sw.js`).
- Songs, Setlists and Stage view; each song has Tab, Lyrics and Chart pages, with a per-song setting for which opens first.
- Data saved on each device first, then synced to the private data repo when a GitHub key is set.
- `?demo` on the address opens a demo with Half Step Down's song list (never saves or syncs).
- Used by Half Step Down and for Cooper River Band. Not used with Small Town Heroes (shared with that band's lead singer in case he wants it).

## How it's built
- `index.html` (the app), `sw.js` (offline cache), `manifest.webmanifest`, icons.
- The Sheet page is shown as "Chart" in the UI (since 1.12.0). The data key is still `sheet`.

## Decisions & why
- **Code public, data private.** The app can be shared by address; lyrics and charts stay in setlist-data.
- **Offline first.** There's often no Wi-Fi at gigs.

## Ruled out
- Storing lyrics or song data in this repo — it's public.

## Open questions / next up
- None recorded.

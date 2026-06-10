# Streaks — Habit Tracker

A minimal, fast habit tracker. No server. No account. Data lives in your browser's local storage.

## Deploy to GitHub Pages (5 minutes)

1. Create a new **public** GitHub repo (e.g. `habit-tracker`)
2. Drop `index.html` into the root
3. Go to **Settings → Pages → Source**: set branch `main`, folder `/root`
4. Hit Save — your app is live at `https://<username>.github.io/<repo>/`

That's it. No build step, no dependencies to install.

## Features

- ✅ Mark habits done with one tap
- 🔥 Streak tracking (current + longest)
- 📅 30-day heatmap per habit and global overview
- 📦 Export/import JSON backup (for moving between devices)
- 💾 All data in localStorage — nothing leaves your browser

## Backup / sync between devices

Export → download the JSON → import on another device.  
(No automatic sync — this is intentional for privacy.)

## Customise

All in one `index.html`. CSS variables at the top of `<style>` control the colour scheme.

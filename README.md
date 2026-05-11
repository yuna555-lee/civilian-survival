# Crisis Nexus — Civilian Survival & Crisis Support System

A real-time crisis management and preparedness platform for India.

## Features

- 🗺️ **Interactive Crisis Map** — 118 India danger zones, NDMA shelters, live USGS earthquakes, NASA EONET events, and Open-Meteo weather alerts
- 📡 **Live Crisis Alerts** — Real-time threat monitoring filtered by disaster type
- 🤖 **SheltersAI** — AI-guided emergency assistant for floods, earthquakes, fires, cyclones and more
- 📋 **Preparedness Guide** — Step-by-step NDMA/WHO/FEMA-aligned protocols for 6 disaster types
- ✅ **72-Hour Kit Tracker** — Interactive readiness checklist
- 🌗 **Dark / Light mode** — Fully themed UI

## Deploy

### Vercel (Recommended)

1. Fork / push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import your repo
3. Vercel auto-detects the static site — click **Deploy**. Done.

### GitHub Pages

1. Push to GitHub (repo must be public, or use GitHub Pro for private)
2. Go to repo **Settings → Pages**
3. Set Source to **Deploy from a branch**, branch `main`, folder `/root`
4. Your site is live at `https://<username>.github.io/<repo-name>`

## Live Data Sources

| Source | Data |
|--------|------|
| USGS FDSN | Real-time earthquakes (India M3.5+ + Global M5.5+) |
| NASA EONET | Active wildfires, storms, floods |
| Open-Meteo | Live weather alerts for 24 Indian cities |
| ReliefWeb API | Latest India humanitarian reports |

## Tech Stack

Single-file static HTML — no build step, no dependencies, deploys anywhere.
- **Leaflet.js** 1.9.4 (map, dual CDN fallback)
- **Google Fonts** — Fraunces, Space Grotesk, JetBrains Mono
- **Open APIs** — USGS, NASA EONET, Open-Meteo, ReliefWeb

---

*College Project · Crisis Nexus 2025 · #ResilienceThroughUnity*

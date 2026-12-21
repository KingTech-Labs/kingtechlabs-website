# CLAUDE.md

## Last Session (2026-12-20 pivot-to-total-collapse)

**Working on:** Repositioning the site from an iOS/Android app studio to a game studio, retiring FreedomFi and Legends of Ashwynd and launching Total Collapse (PC, Steam)

**Completed:**
- Removed FreedomFi and Ashwynd cards, the Education section, `games/ashwynd/`, all four privacy/terms pages, their icons, `assets/ashwynd/`, and the CISSP card plus `assets/cissp.jpg`
- Added Total Collapse homepage card (icon, ember `#f28c38` accent, orange "Reclaim. Repair. Rebuild." motto, In Development badge, Coming Soon to Steam placeholder) that links to its page with an orange border and glow on hover
- Built `/games/totalcollapse` landing page: cover art hero, setting timeline, six gameplay cards, colony paths and government, closing banner, og:image
- New homepage copy: hero "Small studio. Big worlds." with sub "We build deep, detailed games with worlds worth getting lost in."; Who we are line; About cards Craft Over Content, Player First, Indie & Independent
- Section renamed Our Games / What we're building, centered with 40px space above the card; nav is now Games, About, Contact
- Calmed the hero: logo 280px to 190px, veteran badge as outline pill with small flag, outline View Our Games button

**Key decisions:**
- Deleted old legal pages outright because neither app is on TestFlight anymore
- No redirects for old URLs: nothing on the site links to them and King chose to let them 404
- Total Collapse page copy comes from the game repo's `docs/game_design.md` (planned features; page is labeled In Development)
- Homepage card uses a stretched title link (`.has-page` / `.card-link`) instead of onclick, so a future live Steam link can sit inside the card without nesting anchors
- Hero sub reads "games" rather than "game development" because "well-crafted game development" read awkwardly
- Cover art served as JPEG q50 (~420KB) from a 3.4MB PNG; title lettering still sharp

**Pending:**
- When the Steam store page is live, switch the three Coming Soon to Steam placeholders (homepage card plus two on the game page) to Wishlist on Steam links; comments next to each explain how
- Optional: add a screenshot gallery to the Total Collapse page once King has shots he likes

**Last commit:** `0e97002` Calm the homepage hero

---

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

KingTech Labs is a veteran-owned indie game development studio. Current focus: Total Collapse (PC, Steam). FreedomFi and Legends of Ashwynd were retired from the site on 2026-12-20. This is a **static single-page marketing website** -no build tools, no frameworks, no dependencies.

## Development

Serve the site locally with any static HTTP server:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`.

No build step, no npm install, no compilation required.

## Architecture

Everything lives in `index.html`:
- All CSS is embedded in a single `<style>` block (~16KB)
- No external CSS, JS libraries, or CDN resources
- The site is fully self-contained

**Supporting files:**
- `assets/` -logo, favicons, game icons (`totalcollapse-icon.png`, 512px)
- `assets/totalcollapse/cover.jpg` -Total Collapse key art (JPEG q50, ~420KB; source PNG is 3.4MB)
- `games/totalcollapse/index.html` -Total Collapse landing page (`/games/totalcollapse`), copy drawn from the game repo's `docs/game_design.md`

Homepage game cards with a landing page use the `has-page` class: the title is a `.card-link` whose `::after` stretches over the whole card, and hover shows a solid border plus glow in the card's `--app-accent`. Steam buttons (homepage card and both on the game page) are disabled placeholders; HTML/CSS comments next to them explain how to switch to a live "Wishlist on Steam" link.

## Design System

CSS variables defined at the top of the `<style>` block:
- Gold `#edc084` -primary brand color (matches the crowned-lion logo)
- Silver `#B8BEC8` -secondary
- Ember orange `#f28c38` -Total Collapse card accent (from the icon's lit window)
- Background: black `#000000`, cards: `#111111`

Glass-morphism navbar uses `backdrop-filter: blur`.

## Deployment

Hosted on Cloudflare Pages, connected to GitHub repo on `master` branch. Push to deploy. No build pipeline needed.

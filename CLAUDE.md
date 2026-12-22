# CLAUDE.md

## Last Session (2026-12-21 studio-site-redesign)

**Working on:** Redesigning the homepage and Total Collapse page in an editorial indie studio style that avoids "AI slop" patterns

**Completed:**
- Story change: Total Collapse is now set eight years after the collapse (was fifteen) on the game page tagline and timeline
- New homepage: full-width cover art hero, "We are a small indie studio based in Massachusetts." statement, Supergiant style game row, text-only values, contact email at section-heading size, centered sign-off logo above the footer
- Total Collapse page restyled to match: same tokens, nav, footer and sign-off logo; four-column era timeline; text-only features and paths; no emoji, cards, pills or glow
- Gameplay heading is now "Reclaim. Repair. *Rebuild.*" (orange italic Rebuild); closing band heading is "The old world is gone. / What you build next is up to you."
- Updated the Architecture and Design System sections of this file for the new design

**Key decisions:**
- Design modeled on Supergiant, Klei, Mobius, Team Cherry and Ludeon homepages: game art leads, studio line is short and factual, plain text links over buttons
- Dropped "Small studio. Big worlds." and the old hero sub for the plain Massachusetts line, matching how real studio sites describe themselves
- Cover art has its title baked in, so no headline sits over it and the game-row crop is zoomed to hide the lettering
- Large display text (contact email, closing heading) capped at section-heading size; King found 72 to 84px "huge"
- Tried the logo inside the contact box; King reverted it, logo stays centered above the footer
- Motto used once per page section only; "Survive. Build. Expand." removed as a slogan-style tell
- `AGENTS.md` and `.agents/` stay untracked: anything committed is served publicly by Cloudflare Pages

**Pending:**
- When the Steam store page is live, switch the three Coming Soon to Steam placeholders (homepage game row plus two on the game page) to Wishlist on Steam links; comments next to each explain how
- When a trailer exists, replace the homepage game-row image with a muted 10 to 20s loop (16:9 slot, cover art as poster) plus a "Watch the trailer" link to YouTube or Steam
- Optional: remove the redundant right-side "About" and "Contact" labels on the homepage section heads (offered, not decided)
- Optional: add a screenshot gallery to the Total Collapse page once King has shots he likes

**Last commit:** `f48efb2` Use the motto for the Gameplay heading, end page on the old world line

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
- All CSS is embedded in a single `<style>` block (~10KB)
- No external CSS, JS libraries, CDN resources or web fonts (system font stacks only)
- The site is fully self-contained

**Supporting files:**
- `assets/` -logo, favicons, game icons (`totalcollapse-icon.png`, 512px)
- `assets/totalcollapse/cover.jpg` -Total Collapse key art (JPEG q50, ~420KB; source PNG is 3.4MB). The title and "IN DEVELOPMENT" are baked into the top of the image, so never overlay a headline there
- `games/totalcollapse/index.html` -Total Collapse landing page (`/games/totalcollapse`), copy drawn from the game repo's `docs/game_design.md`. Styled to match the homepage (same tokens, nav, footer and sign-off logo)

**Homepage layout (redesigned 2026-12-21, modeled on Supergiant/Klei style studio sites):**
1. Sticky nav: lion mark cropped from the full logo via CSS background (`.mark`), serif wordmark, text links Games / Studio / Contact
2. Hero: full-width cover art fading to the page color, with "Colony survival sim · PC", the motto and an "Explore the game" link at the bottom
3. Statement: "We are a small indie studio based in Massachusetts." plus a "Veteran-owned & operated" label
4. Our Games (`#games`): one Supergiant style row per game (art crop, title, motto, description, Genre/Platform/Status list, links). The art crop is zoomed (`height: 140%`, bottom-anchored) to hide the baked-in title. King plans to swap this image for a muted trailer loop with a "Watch the trailer" link once a trailer exists
5. Who we are (`#studio`): studio line plus three text-only values with gold top rules
6. Contact (`#contact`): email as a serif link
7. Centered full logo (`.signoff`) above a minimal footer

The Steam links (homepage game row and both on the game page) are disabled placeholders; comments next to them explain how to switch to a live "Wishlist on Steam" link.

**Avoid "AI slop" patterns** (King's explicit requirement): no emoji icon cards, glows, pill badges, gradient blobs, slogan taglines or centered everything. Keep copy plain and factual.

## Design System

CSS variables defined at the top of the homepage `<style>` block:
- Background `#0c0b0a` (warm near-black), raised `#141210`
- Ink `#ece6dc`, soft `#c9c1b6`, muted `#8f877d`, lines `rgba(236,230,220,0.12)`
- Gold `#edc084` -brand accent (matches the crowned-lion logo), used sparingly
- Ember orange `#f28c38` -Total Collapse accent only
- `--serif` (Iowan Old Style / Palatino / Georgia) for headings, `--sans` (system UI) for body, small uppercase letterspaced `.label`s

Navbar uses `backdrop-filter: blur`.

## Deployment

Hosted on Cloudflare Pages, connected to GitHub repo on `master` branch. Push to deploy. No build pipeline needed.

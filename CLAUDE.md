# CLAUDE.md

## Last Session (2026-12-22 legal-and-faq-planning)

**Working on:** Deciding whether Total Collapse and the site need legal pages and a help center (planning only, no site changes)

**Completed:**
- Checked the game code: no networking, analytics or Steam code; saves, blueprints and settings stay on the player's computer
- Drafted a privacy policy and saved it with the FAQ and support plan in Claude's project memory (`privacy-policy-plan.md`)

**Key decisions:**
- Privacy policy recommended before launch at `/privacy`, linked in both footers; King wants to build it later
- Custom EULA is optional and would go through Steam, not the site; no terms of service unless accounts, multiplayer, a forum or direct sales are added
- No help center: a short FAQ on the game page once Steam is live, then Steam Discussions for support at launch

**Pending:**
- Before launch or outside playtesters: build the privacy page from the saved draft; first settle where bug reports go (game task T-199), how long emails are kept, the contact email, and whether Cloudflare Web Analytics is off
- Check Steamworks for its developer privacy policy and EULA rules; the doc pages read this session did not cover them
- When the Steam store page is live, turn the three wishlist buttons into real links and delete the "Coming Soon" script on both pages (the CSS comment above `.wishlist` explains how), and add the short FAQ to the game page
- When a trailer exists, replace the homepage game-row image with a muted 10 to 20s loop (16:9 slot, cover art as poster) plus a "Watch the trailer" link to YouTube or Steam
- Optional: remove the redundant right-side "About" and "Contact" labels on the homepage section heads (offered, not decided)
- Optional: add a screenshot gallery to the Total Collapse page once King has shots he likes

**Last commit:** `78632ec` Clear finished items from the CLAUDE.md pending list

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
- `assets/totalcollapse/cover.webp` -Total Collapse key art (2560x1440, ~360KB), used in both heroes. The title and "IN DEVELOPMENT" are baked into the top of the image, so never overlay a headline there
- `assets/totalcollapse/cover-no-text.webp` -same art without the title, used in the homepage game row
- `assets/totalcollapse/link-preview.jpg` -1200x630 social preview (`og:image` on the game page)
- Source files for all three live in `~/Pictures/TOTAL COLLAPSE/`
- `games/totalcollapse/index.html` -Total Collapse landing page (`/games/totalcollapse`), copy drawn from the game repo's `docs/game_design.md`. Styled to match the homepage (same tokens, nav, footer and sign-off logo)

**Homepage layout (redesigned 2026-12-21, modeled on Supergiant/Klei style studio sites):**
1. Sticky nav: lion mark cropped from the full logo via CSS background (`.mark`), serif wordmark, text links Games / Studio / Contact
2. Hero: full-width cover art fading to the page color, then a `.hero-bar` below it (not over the art, which would cover the campfire) with "Colony survival sim" and the Steam wordmark, the motto and an "Explore the game" link
3. Statement: "An independent game development studio based in Massachusetts, building immersive worlds and meaningful gameplay experiences." plus a "Veteran-owned & operated" label
4. Our Games (`#games`): one Supergiant style row per game (art crop, title, motto, description, Genre/Platform/Status list, links). The art crop uses the no-text cover, zoomed (`height: 135%`, bottom-anchored) and framed on the campfire group. King plans to swap this image for a muted trailer loop with a "Watch the trailer" link once a trailer exists
5. Who we are (`#studio`): studio line plus three text-only values with gold top rules
6. Contact (`#contact`): email as a serif link, then YouTube, TikTok and Instagram links with inline SVG logos (`.social-links`)
7. Centered full logo (`.signoff`) above a minimal footer

The three wishlist buttons (`.wishlist`, one in the homepage game row and two on the game page) are placeholders. A small inline script at the end of each page changes a clicked button to "Coming Soon". The CSS comment above `.wishlist` explains how to switch them to live Steam links.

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

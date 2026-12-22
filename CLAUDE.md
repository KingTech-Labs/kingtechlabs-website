# CLAUDE.md

## Last Session (2026-12-22 socials-copy-wishlist)

**Working on:** Adding social links, rewriting the studio copy and turning the Steam placeholders into wishlist buttons

**Completed:**
- YouTube, TikTok and Instagram links (`playtotalcollapse`) in the homepage contact section (logo plus name) and in both footers (text only)
- New copy from King for the homepage introduction, Who we are, Player First, and Indie & Independent
- Valve's Steam logo with wordmark in the homepage hero label and Platform line, replacing "PC"
- "Wishlist on Steam" outlined buttons (one on the homepage, two on the game page) that change to "Coming Soon" when clicked

**Key decisions:**
- Social accounts are the game's, but they sit in the studio contact section because Total Collapse is the only current game
- Social logos are single color and inline SVG; the footer stays text only so it keeps quiet
- Steam wordmark comes from the Steam store header; King tried the orange and full-color icons first and preferred the version with the word
- No Steam logo in the game page label: Steam is already mentioned twice on the right and King found it repetitive
- Wishlist buttons are outlined with no fill; King found the solid cream version stood out too much

**Pending:**
- When the Steam store page is live, turn the three wishlist buttons into real links and delete the "Coming Soon" script on both pages; the CSS comment above `.wishlist` explains how
- King to click each social link once to confirm it opens the right account
- When a trailer exists, replace the homepage game-row image with a muted 10 to 20s loop (16:9 slot, cover art as poster) plus a "Watch the trailer" link to YouTube or Steam
- Optional: new wording for Craft Over Content, the only value still using its old text
- Optional: remove the redundant right-side "About" and "Contact" labels on the homepage section heads (offered, not decided)
- Optional: add a screenshot gallery to the Total Collapse page once King has shots he likes

**Last commit:** `772ba8e` Restyle the wishlist buttons as outlines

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
2. Hero: full-width cover art fading to the page color, with "Colony survival sim" and the Steam wordmark, the motto and an "Explore the game" link at the bottom
3. Statement: "An independent game development studio based in Massachusetts, building immersive worlds and meaningful gameplay experiences." plus a "Veteran-owned & operated" label
4. Our Games (`#games`): one Supergiant style row per game (art crop, title, motto, description, Genre/Platform/Status list, links). The art crop is zoomed (`height: 140%`, bottom-anchored) to hide the baked-in title. King plans to swap this image for a muted trailer loop with a "Watch the trailer" link once a trailer exists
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

# 3xample.ca Arcade — RINGLO

A minimalist, 1980s Macintosh (System 1.0)-inspired browser arcade hub featuring **RINGLO** — a free, instant one-tap orbital arcade game with a live global leaderboard.

- **Live Hub:** https://3xample.ca/
- **Play RINGLO:** https://3xample.ca/ringlo/
- **Repository:** https://github.com/ankygautam/ringlo
- **Social Preview:** `https://3xample.ca/og-image.png` (`1200×630` PNG, `170.6 KB`)

> *One tap, two rings, zero downloads — claim a username and try to knock #1 off the RINGLO board.*

*(Legacy path `./orbitdash/` automatically redirects to `./ringlo/` so old bookmarks keep working.)*

---

## Features

### `3xample.ca` Hub ([index.html](index.html))
- **Interactive Retro Mac OS 1.0 Chat Feed** with clickable channels (`# ringlo`, `# leaderboard`, `# about`) on desktop sidebar and mobile pill tabs.
- **Live Top Scores:** Pulls the global **RINGLO** leaderboard straight from Firestore via REST API (`# ringlo` shows Top 3; `# leaderboard` shows Top 10).
- **Interactive Command Bar & Quick Chips:** Type or tap `play`, `top`, `color`, or `how` to launch games, inspect rankings, switch themes, or read the guide.
- **10 Distinct Non-Repeating Palettes:** Randomizes the accent color on every page refresh (stored in `3xample_hub_palette_idx` so colors never repeat back-to-back) plus a live theme switcher button in the top menu bar.

### RINGLO ([ringlo/index.html](ringlo/index.html))
- **One-Tap Controls:** Tap / click anywhere or press `Space`, `ArrowUp`, or `ArrowDown` to switch between inner and outer rings.
- **Scoring & Mechanics:**
  - Survival ticks (`+1` every `0.85s`) and **Diamonds** (`+1` each).
  - **Near-Miss Combos:** Last-second orbit switches build multipliers up to `x8` (`+2 × combo` bonus) with brief hit-stop, flash, ripple, and zoom punch.
  - **Break Mode:** Collecting 10 Diamonds triggers `5.0s` of Break Mode — magnetizes nearby Diamonds and lets you smash hazards for `SMASH +5`.
  - **Escalating Hazards:** Static **Spikes** (0+), moving **Gates** (20+), blinking **Pulse** hazards (40+), and direction-reversing **Flippers** (65+).
  - **No-Trap Guarantee:** Minimum angular clearance enforced at spawn (`0.90 rad`) and every frame for moving gates (`SAFE_OPPOSITE_GAP = 0.72 rad`, `SAFE_SAME_RING_GAP = 0.52 rad`) so both rings are never blocked at the same angle.
- **6-Step Interactive Playable Tutorial:** Runs inside the real game engine with separate state (`SWITCH_ORBITS`, `COLLECT_GEMS`, `DODGE_SPIKES`, `SPARK_TIMING`, `COMBO_REWARD`, `BREAK_MODE` → `START THE GAME`).
- **Dynamic Camera Zoom:** Render-only smooth breathing (`0.94x`+) and event peaks (Diamond `1.11x`, Milestone `1.16x`, Near-Miss `1.18x`, Break Mode `1.22x`, capped at `1.26x`), clamped safely per viewport and respecting `prefers-reduced-motion`.
- **10 Distinct Non-Repeating Session Palettes:** Drawn from a shuffled bag (`Coral`, `Peach`, `Lemon`, `Electric Lime`, `Mint Green`, `Aqua Mint`, `Mac Sky`, `Periwinkle`, `Lavender`, `Bubblegum`).
- **Synthesized Audio & Haptics:** Built-in Web Audio API SFX with mute toggle.
- **Minimalist UI:** Back `<` to `https://3xample.ca/`, Mute, centered Score + Combo badge, mandatory unique username input (Save button auto-hides once saved and unchanged), `PLAY`, `LEADERBOARD`, and clean Game Over popup (`Replay`, `Menu`, `Ranks`).

---

## Global Leaderboard & Firestore Rules
- **Firebase Project:** `orbitdash-55f5a`
- **Collections ([firestore.rules](firestore.rules)):**
  - `/leaderboard/{playerId}` — public read; scores validated `1–99999` and only allowed to increase (`score >= resource.data.score`); no deletes.
  - `/usernames/{usernameKey}` — atomic `runTransaction` claim (case-insensitive normalized key); `update` and `delete` disallowed so usernames are never overwritten.
- **Important:** Publish [firestore.rules](firestore.rules) in **Firebase Console → Firestore Database → Rules** to enforce the server-side `/usernames` lock.

---

## SEO, Social Sharing & Analytics
- Full SEO meta tags, canonical URLs, Open Graph, Twitter `summary_large_image` cards, and `application/ld+json` structured data (`WebSite` + `ItemList` on `/`, `VideoGame` on `/ringlo/`).
- `1200×630` indexed PNG preview card at [og-image.png](og-image.png).
- [robots.txt](robots.txt), [sitemap.xml](sitemap.xml), and Google Search Console verification file (`googlef0168c26481a7ded.html`).
- **Google Analytics 4 (`G-GS4L0NB752`)** on `/` and `/ringlo/` with safe custom events: `game_start`, `game_over`, `tutorial_start`, `tutorial_complete` (no usernames/PII sent).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `index.html` | `3xample.ca` interactive Mac OS 1.0 arcade hub |
| `favicon.svg` | `3x` retro icon |
| `og-image.png` | `1200×630` social share card (`170.6 KB`) |
| `ringlo/` | Live RINGLO game (`index.html`, `favicon.svg`, `manifest.webmanifest`) |
| `orbitdash/index.html` | Legacy redirect stub to `../ringlo/` |
| `pinhop/` | Unlisted one-tap vertical zigzag game (not linked on `3xample.ca`, `noindex, nofollow`) |
| `firestore.rules` | Security rules for `/leaderboard` and `/usernames` |
| `robots.txt`, `sitemap.xml` | Search engine crawl directives |
| `.github/workflows/pages.yml` | Automatic GitHub Pages deployment on push to `main` |

---

## Adding a New Game

1. Create a folder in the repo root (e.g. `snake/index.html`) with a back link to `https://3xample.ca/`.
2. Add one entry to the `GAMES` array in [index.html](index.html) (`id`, `name`, `tagline`, `chips`, `href`, `iconSvg`).
3. Add the game URL to [sitemap.xml](sitemap.xml) and push to `main`.

---

## Retained Legacy Identifiers
- `SAVE_KEY = 'orbit_dash_save_v1'` in `ringlo/index.html` is kept intact so returning players never lose their saved scores, Diamonds, player name, or settings.
- Firebase project `orbitdash-55f5a` is kept intact so the live leaderboard stays connected without migration.

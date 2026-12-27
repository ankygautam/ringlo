# 3xample.ca Arcade

A minimalistic one-page game hub structured so new games can be dropped in easily.

- **Current GitHub Pages Hub:** https://ankygautam.github.io/orditdash/
- **Custom Domain Target:** https://3xample.ca/
- **RINGLO:** `./ringlo/` (`https://3xample.ca/ringlo/` once connected)

*(Legacy URL `./orbitdash/` automatically redirects to `./ringlo/` so old bookmarks keep working.)*

## Add a New Game

1. Create a new folder in the repo root (for example `snake/index.html`).
2. Add a back link (`<a href="../">`) inside the game if you want players to return to the hub.
3. Add one entry to the `GAMES` array in `index.html`:

```js
{
  id: 'snake',
  name: 'Snake',
  meta: 'Classic',
  href: './snake/',
  accent: 'rgba(52, 211, 153, 0.55)',
  glow: 'rgba(52, 211, 153, 0.24)',
  iconSvg: '<svg ...></svg>'
}
```

Push to `main` and GitHub Pages deploys it automatically.

## Connect Custom Domain (`3xample.ca`)

All links use relative paths (`./ringlo/`, `../`), so the site works cleanly on both GitHub Pages and `3xample.ca`.

1. At your domain registrar for `3xample.ca`, add these DNS records:
   - **A records** for `@`:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **CNAME record** for `www` → `ankygautam.github.io`
2. In GitHub → **Settings → Pages → Custom domain**, enter `3xample.ca`, click **Save**, and enable **Enforce HTTPS**.
   *(Or add a `CNAME` file containing `3xample.ca` to the repo root once DNS is configured.)*

## RINGLO Controls

- **Tap / Click** anywhere or press **Space / Arrow Up / Arrow Down** to switch between inner and outer rings.
- Dodging hazards closely triggers **Near-Miss** bonuses and combo multipliers.
- Collect 10 Diamonds in a streak to trigger **Break Mode** and smash through hazards.
- Includes a **6-step interactive playable tutorial** (`How to Play` on the menu), dynamic camera zoom effects (toggleable in **Settings**), skins & trails, daily missions, and a global leaderboard.

## Retained Legacy Identifiers

- `SAVE_KEY = 'orbit_dash_save_v1'` in `ringlo/index.html` is retained so existing players keep their saved high scores, Diamonds, skins, trails, missions, player name, and settings.
- Firebase project `orbitdash-55f5a` (`firestore.rules`) is retained so the live global leaderboard stays connected without migration.
- Publish `firestore.rules` in Firebase Console → **Firestore Database → Rules** for the `orbitdash-55f5a` project.

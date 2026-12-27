# Orbit Dash

A fast-paced one-tap arcade game built as a single-file HTML5 Canvas app.

**Play:** https://ankygautam.github.io/orditdash/

## Controls

- **Tap / Click** anywhere or press **Space / Arrow Up / Arrow Down** to switch between inner and outer rings.
- Dodging hazards closely triggers **Near-Miss** bonuses and combo multipliers.
- Collect 10 Shards in a streak to trigger **Break Mode** and smash through hazards.

## Features

- Player name profile and live **Leaderboard** (Firebase Firestore global mode with automatic local fallback)
- Synthesized Web Audio sound effects with mute toggle
- Dynamic color palette escalation every 20 points
- Skins & Trails shop unlocked with Shards (saved in `localStorage`)
- Daily mini-missions for bonus Shards

## Enable Global Leaderboard (Firebase Firestore)

1. Create a Firebase project (or use an existing one) and enable **Firestore Database**.
2. Paste your web app config into `FIREBASE_CONFIG` near the top of the `<script>` tag in `index.html`.
3. In Firebase Console → **Firestore Database → Rules**, publish the rules from `firestore.rules`.
4. Commit and push to `main` — GitHub Pages updates automatically.

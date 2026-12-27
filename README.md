# Arcade

A minimalistic one-page game hub hosting **Orbit Dash**.

- **Hub:** https://ankygautam.github.io/orditdash/
- **Orbit Dash:** https://ankygautam.github.io/orditdash/orbitdash/

## Orbit Dash Controls

- **Tap / Click** anywhere or press **Space / Arrow Up / Arrow Down** to switch between inner and outer rings.
- Dodging hazards closely triggers **Near-Miss** bonuses and combo multipliers.
- Collect 10 Shards in a streak to trigger **Break Mode** and smash through hazards.

## Features

- Minimalistic one-page hub with Orbit Dash app icon
- Player name profile and live **Global Leaderboard** (Firebase Firestore `orbitdash-55f5a` with automatic local fallback)
- Synthesized Web Audio sound effects with mute toggle
- Dynamic color palette escalation every 20 points
- Skins & Trails shop unlocked with Shards (saved in `localStorage`)
- Daily mini-missions for bonus Shards

## Firestore Rules

Publish `firestore.rules` in Firebase Console → **Firestore Database → Rules** for the `orbitdash-55f5a` project.

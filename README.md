# Shoot The Enemy — Neon Edition

A browser-based canvas game in which the player clicks moving raven sprites, earns points for successful hits, and tries to keep the game running as long as possible.

## Run locally

No build step is required.

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with a local static server.
3. Click the ravens to score. A missed raven ends the round; use **Play Again** to restart.

## Project structure

- `index.html` — canvas elements and script/style entry points.
- `script.js` — animation loop, raven entities, pixel-colour hit detection, particles, explosions, scoring, and restart flow.
- `style.css` — full-screen presentation and restart button styling.

## Runtime dependencies and limitations

The game loads raven/explosion sprite sheets and an audio effect from the external Frank's Laboratory asset host. An internet connection is therefore required for those assets. If that host changes or becomes unavailable, the game needs locally hosted replacement assets.

The collision canvas uses a per-raven colour to identify hits. The game is a small client-side demo; it has no server, persistent leaderboard, automated test suite, or mobile/touch-specific control layer at present.

## Development notes

Keep gameplay state inside the game script, avoid adding secrets to this static repository, and test both the first round and restart flow after changing animation or collision logic.

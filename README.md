# Shoot The Enemy — Neon Edition

A browser-based arcade game built around the HTML canvas. Players click moving raven sprites to score points while avoiding missed targets.

## Gameplay

- Moving raven sprites are rendered on a canvas.
- Clicking a target earns points.
- Missing a target ends the current round.
- A restart control begins another round.

## Run locally

No build step or package installation is required.

```bash
git clone https://github.com/harshit2k9/Shoot-The-Enemy-2D-Game-Collision-Engine.git
cd Shoot-The-Enemy-2D-Game-Collision-Engine
python -m http.server 8000
```

Open `http://localhost:8000` in a modern browser.

## Implementation overview

- `index.html` — canvas elements and application entry points.
- `script.js` — animation loop, target entities, colour-based hit detection, particle effects, scoring and restart flow.
- `style.css` — full-screen presentation and game controls.

## Assets and runtime requirements

The game currently loads sprite sheets and an audio effect from an external asset host. An internet connection is therefore required for those resources. If the host changes or becomes unavailable, the assets will need to be replaced or hosted locally. Verify asset ownership and usage permissions before redistributing them.

## Known limitations

- No server-side component or persistent leaderboard.
- No automated test suite.
- No dedicated mobile/touch control layer.
- External asset availability affects the experience.

## Manual verification

Test target hit detection, missed-target behavior, score updates, animation stability and restart behavior after each gameplay change.

## License

No license is currently declared.
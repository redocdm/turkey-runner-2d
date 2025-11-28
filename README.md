# Turkey Runner 2D

Arcade-style endless runner where a determined turkey sprints for freedom, stomps farmers, and unleashes a buttery roll when granted a presidential pardon. The entire game lives in a single HTML file (`turkey-runner-2d.html`) and runs anywhere a modern browser is available.

## Gameplay Highlights
- **Constantly escalating pace:** Game speed and difficulty scale with play time, keeping runs tense.
- **Responsive movement:** Arrow/A keys move left and right, Space/Up Arrow jumps. Hold Space while pardoned to enter a Butter Ball roll.
- **Stomp combat:** Jumping on farmers, tractors, ovens, or walls destroys them and awards bonus points.
- **Collectibles:** Corn 🌽 and grubs 🐛 add score; pardon scrolls 📜 trigger temporary invulnerability plus the Butter Ball roll.
- **Juicy feedback:** Emoji art style, Tailwind-powered UI, particles, pop-up text, and wobbling animations keep the action readable.
- **Persistent high score:** Stored in `localStorage` (`turkeyRunnerHighScore`) so best runs survive page reloads.

## Controls
- `←` / `A`: Move left
- `→` / `D`: Move right
- `Space` or `↑`: Jump (if grounded)
- `Hold Space` while pardoned: Butter Ball roll (fast ground attack + obstacle immunity)
- `Tap` / `Click`: Jump on touch devices or desktops without keyboards

## Power-Ups & Items
| Item | Effect |
| --- | --- |
| 🌽 Corn | +10 points |
| 🐛 Grub | +20 points |
| 📜 Presidential Pardon | 5s invulnerability, unlocks Butter Ball roll, adds glowing timer bar |

## Scoring
- +1 point for every obstacle successfully passed.
- +25 points for stomping/rolling through an obstacle.
- Additional points from collectibles listed above.
- New high scores trigger HUD badge and automatically persist to `localStorage`.

## Tech Stack
- **HTML5 Canvas** for all rendering and collision logic.
- **Tailwind CSS CDN** for layout, panels, and pixelated typography (`Press Start 2P`).
- **Emoji sprites** for characters, obstacles, clouds, and items (no external art pipeline).
- **Vanilla JavaScript** (no build tooling) with requestAnimationFrame game loop and lightweight particle system.

## Run Locally
1. Clone or download the repository.
2. Double-click `turkey-runner-2d.html` or open it via `file:///` in any modern Chromium, Firefox, Safari, or Edge browser.
3. Optional: serve with a tiny HTTP server (`python -m http.server 8000`) if you need consistent localStorage behavior across browsers.

> Touch events are enabled, so phones/tablets can play if the file is hosted somewhere reachable.

## Deploy / Share
- Because everything is static, you can host via GitHub Pages, Netlify Drop, Vercel static hosting, or any static file bucket.
- For GitHub Pages on this repo: enable Pages ➜ deploy from `main` ➜ `/root` and it will serve the HTML + README automatically.

## Notes on Persistence
- High scores rely on `window.localStorage`. Private/Incognito tabs or restrictive privacy settings may prevent saving scores, but the game still plays normally.

## Repository & License
- Source repo: [redocdm/turkey-runner-2d](https://github.com/redocdm/turkey-runner-2d)
- Licensed under the MIT License (see `LICENSE` in the repo).

---

### Git Commands to Push This Project
Replace `GITHUB_USERNAME` with your GitHub handle if the remote URL requires it.

```bash
git init
git add README.md turkey-runner-2d.html
git commit -m "Add Turkey Runner 2D game and README"
git branch -M main
git remote add origin https://github.com/redocdm/turkey-runner-2d.git
git push -u origin main
```

If HTTPS prompts for credentials, use a GitHub Personal Access Token in place of a password. For SSH remotes, swap the remote URL for `git@github.com:redocdm/turkey-runner-2d.git`.


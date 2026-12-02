# Senior is Live — BGMI Match Wheel

A small, static tournament matchup wheel. It runs in a browser with no backend or build step.

## Use it

Open `index.html`, paste player names (one per line, or comma separated), and choose **Load players**. One spin draws two players in sequence, records the matchup in this browser, and removes both players from the active pool. Use **Export CSV** to download the draw history.

Player pool and saved matchups live in the browser's local storage on that device. Clearing browser data removes that local copy.

## Publish with GitHub Pages

The standalone repository is published directly from the `main` branch root with GitHub Pages. Subsequent pushes to `main` publish automatically.

The wheel is hosted from the repository root.

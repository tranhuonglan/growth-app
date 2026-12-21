# Growth

A small personal habit app: 4 growth areas (Body, Zurich life, Mind & calm, Craft), at most 3 active habits, a garden that grows with each check-in, and a 2-minute Sunday review.

- Static PWA: `index.html`, `sw.js`, `manifest.json`. No build step.
- Data stays on the device (localStorage) and syncs to one JSON file in a **private** GitHub repo via the GitHub API (settings ⚙ → owner, repo, fine-grained token with Contents read/write on that repo only).
- Run locally: `python3 -m http.server` in this folder, open http://localhost:8000.

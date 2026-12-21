# Growth

A small personal habit app: 4 growth areas (Body = apple tree, Zurich life = pine, Mind = tulips, Craft = sunflower), at most 3 active habits, a garden that grows with each check-in, and a 2-minute Sunday review.

- Static PWA: `index.html`, `sw.js`, `manifest.json`. No build step.
- Data stays on the device (localStorage) and syncs to one JSON file in a **private** GitHub repo via the GitHub API (settings ⚙ → owner, repo, fine-grained token with Contents read/write on that repo only).
- Run locally: `python3 -m http.server` in this folder, open http://localhost:8000.

## Changing habits (asked of Claude)

Habits are data, not code. All changes go into `growth.json` in the private repo `tranhuonglan/growth-data`; the app picks them up on its next sync (it merges by the `t` field, newest wins).

- Read: `gh api repos/tranhuonglan/growth-data/contents/growth.json` (content is base64; keep the `sha`).
- Write back with `gh api -X PUT ... -f message=... -f content=<base64> -f sha=<sha>`.
- Every record you change gets `"t": <current time in ms>`, or the app's older copy wins.

| Change | Edit |
|---|---|
| Add a habit | `defs.<id> = {area, name, ask, tip?, ladder:[[weekly target, "label"], …], t}` and `habits.<id> = {active:true, level:0, since:"YYYY-MM-DD", t}` |
| Pause / remove | `habits.<id>.active = false` (keep `defs` and `log`, so the plant keeps its history) |
| Change text or steps | edit `defs.<id>`, bump `t` |
| Add a resource link | `defs.<id>.links = [{label, url}, …]` (first 2 show as chips on the Today card; only links that help DO the habit, e.g. a course or a reading list, never "why it works" articles; check the URL loads first), bump `t` |
| Add a waiting idea | `waiting.<area> = {items:[…], t}` (replace the whole list). The app has no input boxes: ideas and links are added only through Claude. |

Areas: `body`, `zurich`, `mind`, `craft`. At most 3 active habits until the thesis is done. Never delete `log` entries.

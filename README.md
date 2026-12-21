# TIME-TO-TEU Command Center

Interactive smart port command center prototype for the TIME-TO-TEU proposal by The Dreamwavers, Business Case Competition, Indonesia Ocean Expo 2027.

Concept prototype with simulated operational data. Baselines, targets and financial figures come from the TIME-TO-TEU proposal; vessel names, container numbers and live events are sample data.

## Files

- `index.html` — the whole site (HTML, CSS and JavaScript in one file)
- `logo.png` — Indonesia Ocean Expo 2027 logo
- `whales.webp` — hero whales
- `d1.webp` to `d7.webp` — shells and starfish in the footer background

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy on GitHub Pages

1. Push these files to the root of a repository.
2. Open Settings > Pages.
3. Under Build and deployment, choose Deploy from a branch, pick `main` and `/ (root)`, then Save.
4. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

It also deploys as is on Vercel or Netlify (no build step).

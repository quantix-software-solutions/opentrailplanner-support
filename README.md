# Open Trail Planner Support Site

Public support page and privacy policy for the Open Trail Planner mobile app, served by GitHub Pages.

## What it is and who it's for

Open Trail Planner is an offline topographic map and multi-day trip planner for hiking in the
Drakensberg (South Africa and Lesotho). The App Store and Google Play both require a public
**Support URL** and **Privacy Policy URL** for every app. This repository is that website.

- **Readers:** app users looking for help, and App Store / Play reviewers checking the policy.
- **Maintainers:** whoever publishes the app and needs to update the FAQ or the privacy policy.

Live URLs (these are entered in the store listings, so they must not change):

| Page | URL |
|---|---|
| Support | https://quantix-software-solutions.github.io/opentrailplanner-support/ |
| Privacy policy | https://quantix-software-solutions.github.io/opentrailplanner-support/privacy.html |

## Features

- **Support page (`index.html`):** short app description, contact address, and answers to
  common questions: map coverage, offline use, GPS not showing, exporting GPX courses to a
  Garmin watch, sharing a trip as a `.trpl` file, fixing trails via OpenStreetMap, and a safety
  note about not relying on the app alone.
- **Privacy policy (`privacy.html`):** explains that the app collects no data (location stays
  on the device, no accounts, analytics, ads or tracking).
- Light and dark mode (support page follows `prefers-color-scheme`), mobile-friendly layout.
- OpenStreetMap / ODbL attribution in the footer.
- No JavaScript, no build step, no external assets, no cookies.

## Architecture and folder layout

Plain static HTML with inline CSS, published as-is by GitHub Pages.

```
.
├── index.html    Support page (the site root)
├── privacy.html  Privacy policy
├── icon.png      App icon (192x192), favicon and header image of the support page
├── README.md     This file
└── .gitignore
```

The file names and their place in the repository root are part of the public URLs used in the
store listings. Do not rename or move `index.html` or `privacy.html`.

## Tech stack

- HTML5 and CSS (inline `<style>` blocks, system font stack)
- GitHub Pages (legacy "deploy from branch" build, branch `main`, folder `/`)

## Requirements

- A web browser to view the pages.
- Optional for local preview: Python 3 (or any static file server).
- To publish: push access to `quantix-software-solutions/opentrailplanner-support`.

## Local setup and development

```bash
git clone https://github.com/quantix-software-solutions/opentrailplanner-support.git
cd opentrailplanner-support
python3 -m http.server 8000
# open http://localhost:8000/ and http://localhost:8000/privacy.html
```

Opening `index.html` directly in a browser also works, since all links are relative.

Editing guidelines:

- Keep the pages self-contained (inline CSS, no third-party scripts, fonts or trackers). The
  privacy policy promises no tracking, and the site should match that.
- When the privacy policy changes, update the "Last updated" date in `privacy.html`.
- The app repository keeps an identical copy at `store/privacy.html`. Change both together so
  they stay in sync.
- Keep the FAQ in step with the app's actual menus (for example *Overview → Export → GPX*).

## Configuration

There are no environment variables or configuration files. Settings that matter live in GitHub:

| Setting | Where | Value |
|---|---|---|
| Pages source | Repository Settings → Pages | Deploy from a branch: `main`, folder `/ (root)` |
| HTTPS | Repository Settings → Pages | Enforce HTTPS: on |
| Custom domain | Repository Settings → Pages | none (default `github.io` address) |

## Data storage and backups

The site stores no data and has no server or database. The Git repository (on GitHub and in local
clones) is the only copy of the content that matters, and its history is the backup.

## Testing

There is no automated test suite. Before pushing a change:

1. Preview locally (see above) in light and dark mode and at phone width.
2. Check that the links work: `privacy.html`, the contact `mailto:` link, and the OpenStreetMap links.
3. Optionally validate the HTML, for example with https://validator.w3.org/.

## Building

Nothing to build. The files are served exactly as committed.

## Deploy

GitHub Pages publishes the site automatically from the `main` branch.

1. Make and preview the change locally.
2. Commit and push to `main`:
   ```bash
   git add index.html privacy.html
   git commit -m "Describe the change"
   git push origin main
   ```
3. GitHub Pages rebuilds within a minute or two. Watch progress under the repository's
   **Actions** tab ("pages build and deployment") or check it from the command line:
   ```bash
   gh api repos/quantix-software-solutions/opentrailplanner-support/pages --jq .status
   gh api repos/quantix-software-solutions/opentrailplanner-support/pages/builds/latest --jq '.status, .error.message'
   ```
4. Open the live URLs above (force refresh, since Pages is behind a CDN) and confirm the change.

**Roll back:** revert the bad commit and push. Pages redeploys the previous content.

```bash
git revert <commit>
git push origin main
```

**Logs and health:** build logs are under the **Actions** tab of the repository. The `pages`
API calls above report the current status (`built` when healthy) and any build error.

## Operations and troubleshooting

| Problem | What to check |
|---|---|
| Change not visible | Wait a few minutes and force refresh; check that the latest Pages build succeeded. |
| 404 on the site | Repository Settings → Pages must still point at `main` / root; the repository must stay public for free-plan Pages. |
| Store reviewer says the URL is broken | Make sure `index.html` and `privacy.html` still exist at the repository root with those exact names. |
| Build fails | GitHub Pages runs a Jekyll build on legacy sites. Plain HTML needs no front matter. Read the error in the Actions log. |

## Related repositories

| Repository | How it differs |
|---|---|
| [open-trail-planner](https://github.com/quantix-software-solutions/open-trail-planner) (private, so the link only works for organisation members) | The app itself (Capacitor, offline OpenStreetMap data, Garmin GPX export) plus the store listing text and screenshots in `store/`. It holds the master copy of `privacy.html`. This repository only hosts the public support and privacy pages linked from the store listings. |

## License

Page content © 2026 QTX. Map data mentioned on the pages is © OpenStreetMap contributors (ODbL).

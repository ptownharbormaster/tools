# Windy Integration and Secret Configuration

This document describes how to use Windy maps and weather data in this repository, and how to store API keys safely.

## Windy options for static pages

This repository deploys static HTML and JavaScript files to GitHub Pages. It has no backend server. Choose the Windy option that fits that setup:

| Option | Works on GitHub Pages | Works in Notion | Custom overlays | Key needed |
|---|---|---|---|---|
| Windy Embed Widget (`embed.windy.com`) | Yes (`<iframe>`) | Yes (`/embed`) | No | No |
| Windy Map Forecast API | Yes (Leaflet JS) | Only via a hosted page | Yes | `WINDY_MAP_KEY` (browser key) |
| Windy Point Forecast API | Only via GitHub Actions JSON | No | N/A | Server-side secret only |
| Windy Webcams API | Only via GitHub Actions JSON | No | N/A | Server-side secret only |
| Windy Plugins (`docs.windy-plugins.com`) | No (`windy.com` only) | No | Inside `windy.com` only | Publish key only |

### Rules for each Windy service

- **Windy Embed Widget:** Use `https://embed.windy.com` in an `<iframe>` when you need a quick weather map with no custom overlays.
- **Windy Map Forecast API:** Use this API when a tool page needs an interactive Leaflet map with custom markers or harbor overlays. Restrict the key in Windy to the GitHub Pages URL (`https://town-of-provincetown.github.io/tools`).
- **Windy Point Forecast API and Webcams API:** Never put these keys in `config.js` or in browser JavaScript. Any visitor can read files deployed to GitHub Pages. If a tool needs Point Forecast or Webcams data, run a scheduled GitHub Actions workflow that uses a repository secret to write a static `.json` file into the deployed site.
- **Windy Plugins:** Windy plugins run only inside `windy.com`. You cannot embed a Windy plugin in this repository or in Notion.

## How `config.js` and secrets work

- Never commit API keys, tokens, or `.env` files to Git.
- `.gitignore` excludes `.env`, `.env.local`, and `config.js`.
- Browser-safe keys, such as `WINDY_MAP_KEY`, live in GitHub under **Settings → Secrets and variables → Actions → Repository secrets**.
- When `main` updates, `.github/workflows/pages.yml` generates `config.js` at deploy time using `jq`. That file sets `window.PTOWN_TOOLS_CONFIG`.
- Updating `.github/workflows/pages.yml` requires a GitHub token with the `workflow` scope.

## Using `window.PTOWN_TOOLS_CONFIG` in a tool page

Load `config.js` before your tool script:

```html
<!-- From a subfolder such as water-level/ -->
<script src="../config.js"></script>

<!-- From the repository root -->
<script src="./config.js"></script>
```

Read the key in JavaScript and handle a missing or empty value:

```js
const windyMapKey = window.PTOWN_TOOLS_CONFIG?.windyMapKey || "";
if (!windyMapKey) {
  // Show a clear message instead of failing silently.
}
```

## Local development

1. Copy `config.example.js` to `config.js`.
2. Add your local key to `config.js`.
3. Open or serve the HTML file locally.
4. Never commit `config.js`.

## Adding another browser-safe key later

1. Add the new secret in GitHub under **Settings → Secrets and variables → Actions → Repository secrets**.
2. Add the empty field to `config.example.js` so other contributors know the field name.
3. Pass the new secret into the `Generate config.js` step in `.github/workflows/pages.yml`.

# BOJ Discord Notifier — Release Builds

This folder contains production browser-extension builds:

- `chrome-mv3/` — Chrome and Chromium-based browsers. Load it as an unpacked extension from
  `chrome://extensions` with Developer mode enabled.
- `firefox-mv2/` — Firefox. Load `manifest.json` temporarily from
  `about:debugging#/runtime/this-firefox`.

After installation, open **Settings** and configure Discord webhooks. The optional DOJ account
fallback is also configured there; it is blank by default.

These folders are generated from the repository source with `npm run build` and
`npm run build:firefox`.

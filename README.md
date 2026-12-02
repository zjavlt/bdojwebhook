# BOJ/DOJ scan + webhook

빌드 종류:
- `chrome-mv3/` — Chrome -> `chrome://extensions` -> Developer mode ON -> Unpack extension
- `firefox-mv2/` — Firefox. Load `manifest.json` temporarily from
  `about:debugging#/runtime/this-firefox`.

After installation, open **Settings** and configure Discord webhooks. The optional DOJ account
fallback is also configured there; it is blank by default.

Connect to Solved.ac API application (create if necessary) via instruction.

These folders are generated from the repository source with `npm run build` and
`npm run build:firefox`.

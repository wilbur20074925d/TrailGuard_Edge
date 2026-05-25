# TrailGuard Edge — Local Preview

This folder contains a **prebuilt** static site (Vite/React output): `index.html`, `assets/`, and `images/`. There is no source code or build step here — just serve the files over HTTP.

> Opening `index.html` directly with `file://` will **not** work because the bundled JS uses ES modules, which browsers only load over `http(s)://`.

## Run it (pick one)

### Option 1 — npm (uses `serve`)

```bash
npm start
```

Then open http://localhost:5173

### Option 2 — Python (no install needed)

```bash
python3 -m http.server 5173
```

Then open http://localhost:5173

### Option 3 — Any other static server

Point any static file server (e.g. `npx serve`, `http-server`, nginx, Caddy) at this directory.

## Change the port

Edit the `start` script in `package.json` (the `-l 5173` flag) or pass a different port to `python3 -m http.server`.

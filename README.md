# Lotus Point-Lines

An interactive point-cloud lotus: three open blooms, a closed bud and floating pads, drawn as roughly 242,000 glowing points in WebGL with a slow breathing motion.

Everything lives in one file — no build step, no libraries, no external assets.

![preview](preview.png)

## Run

Open `index.html` in any modern browser, or serve the folder:

```sh
python -m http.server
```

## Controls

- **Drag** — tilt the view; it springs back to the front when you let go
- **Space** — pause / resume the animation

## Hosting

Static files, so GitHub Pages works out of the box:

1. Upload `index.html` (and optionally this README and `preview.png`) to the repository root.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. The site appears at `https://<account>.github.io/<repo>/`.

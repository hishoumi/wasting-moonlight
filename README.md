# wasting moonlight

hishoumi 悲傷美 — a personal showcase site (not a job portfolio) by Ferza Purwana.
Neo-Japanese editorial brutalism: a 4-column hairline grid, a live ASCII canvas background,
scroll-driven text, a drawing ribbon, and a scattering-dot footer.

Single static file. No build step.

## Run locally
Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000   # then visit http://localhost:8000

## Deploy
See [DEPLOY.md](DEPLOY.md) (GitHub Pages, about 5 minutes).

## Needs internet
GSAP + ScrollTrigger (cdnjs), Lenis (jsDelivr) and Google Fonts load from CDNs.

## Edit
- Colours: CSS variables at the top of the `<style>` block (`--w`, `--s`, `--ink`, `--r`, `--g` ...).
  A few colours are also hard-coded in the ASCII engine and the SVG plates inside the script.
- Projects: the `P` array in the script. Images: the `M` array (procedural plates) and `SEQ`.
- Cursor effect: search for `mousemove` in the script.

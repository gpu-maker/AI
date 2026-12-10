# Vesper — GitHub Pages build

## Upload / update
Upload these files directly to the root of your GitHub repository:
- `index.html`
- `manifest.webmanifest`
- `.nojekyll`

Commit the changes. In **Settings → Pages**, publish from branch `main`, folder `/(root)`.

## Change Behavior settings
Open the published site, click the gear / Customize, then scroll to **Behavior**.
Native select and checkbox changes are now explicitly committed on the browser `change`
event as well as the normal input event. Settings are stored in this browser's local storage.

To load browser AI, choose a model and click **Load browser AI**. GitHub Pages provides
HTTPS, but local inference still requires a WebGPU-capable browser/device and sufficient
memory. The first model download can be large.

# Florida From Space — Deep-Time Orbital Atlas

An interactive, zero-dependency HTML5 popular-science and history site exploring what Florida looked like from low Earth orbit across 1.1 billion years—from its Neoproterozoic origins on the volcanic margin of West Africa/Gondwana to the submerged Cretaceous carbonate bank, Oligocene Ocala Island, Miocene phosphorite seas, Last Interglacial coral archipelago, Ice Age double-wide peninsula, and the pre-drainage River of Grass (~2,000 years ago).

## Structure

- `index.html` — Complete interactive HTML5 app (inline CSS & vanilla JS, zero external CDN dependencies).
- `assets/images/epoch_1.png` – `epoch_8.png` — Orbital paleogeography views.
- `assets/images/surface_1.jpg` – `surface_8.jpg` — Close-up ground and underwater biome scenes (jungles, coral reefs, salt flats, Ice Age savannas, pre-drainage Everglades). — Custom-rendered 16:9 orbital paleogeography maps aligned to a shared Florida Platform projection (`90.5°W–74.5°W`, `23.8°N–31.8°N` for Epochs 3–8).
- `.nojekyll` — Ensures GitHub Pages serves all static files directly without Jekyll processing.

## Publishing to GitHub Pages

1. Create a new GitHub repository (e.g., `florida-from-space`).
2. Unzip this archive and push all files (`index.html`, `assets/`, `.nojekyll`, `README.md`) to the `main` branch.
3. In your repository on GitHub, go to **Settings → Pages**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**. Your site will be live within a minute.

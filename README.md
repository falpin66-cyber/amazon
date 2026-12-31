# AMAZON: THE LOST EXPEDITION

Current GitHub Pages source package: `amazon-v4-lengkap.zip`.

Older packages `amazon-v3-patch.zip` and `amazon-v2.1-patch.zip` remain in the repository as backups. The deployment workflow uses only V4.

## GitHub Pages deployment

The workflow at `.github/workflows/pages.yml` extracts `amazon-v4-lengkap.zip` into a temporary `site/` directory and publishes the extracted game files.

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open **Actions** and run **Deploy AMAZON to GitHub Pages**, or push a change to the V4 ZIP or workflow.
4. Wait for the workflow to complete successfully, then open the Pages URL shown in the deployment.

## V4 package structure checked

The uploaded archive contains 26 ZIP entries, including:
- `index.html`
- `css/style.css`
- `src/main.js`
- `src/game/expedition.js`
- `src/characters/character.js`
- `src/world/visuals.js`
- UI, controls, save, world effects, house, and WildCast modules
- `assets/models/manifest.json`
- `assets/ATTRIBUTION.md`

This confirms the archive structure and expected entry files, not that all models, textures, audio, or gameplay features are complete. The models directory currently contains a manifest only; no GLB/GLTF model files or texture/audio asset folders were present in the archive listing. Verify actual asset coverage before describing V4 as a fully realistic asset-rich build.

## Local testing

Extract `amazon-v4-lengkap.zip` and serve the extracted folder with a local web server. Do not open `index.html` directly as a file because the game uses JavaScript modules.

# AMAZON: THE LOST EXPEDITION

Current GitHub Pages source package: `amazon-v3-patch.zip`.

The previous `amazon-v2.1-patch.zip` is retained in the repository as a backup and is not used by the deployment workflow.

## GitHub Pages deployment

The workflow at `.github/workflows/pages.yml` extracts `amazon-v3-patch.zip` into a temporary `site/` directory and publishes the extracted game files.

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open **Actions** and run **Deploy AMAZON to GitHub Pages**, or push a change to the V3 ZIP or workflow.
4. Wait for the workflow to complete successfully, then open the Pages URL shown in the deployment.

## V3 package contents verified

- `index.html`
- `css/style.css`
- `src/main.js`
- `src/game/expedition.js`
- `src/characters/character.js`
- `src/world/visuals.js`

The ZIP contains the expected entry files required by the deployment workflow. This confirms package structure, not that every gameplay feature or visual is fully implemented.

## Local testing

Extract `amazon-v3-patch.zip` and serve the extracted folder with a local web server. Do not open `index.html` directly as a file because the game uses JavaScript modules.

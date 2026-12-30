# AMAZON: THE LOST EXPEDITION

Repository source package: `amazon-v2.1-patch.zip`.

## GitHub Pages deployment

The workflow at `.github/workflows/pages.yml` extracts the ZIP into a temporary `site/` directory during deployment and publishes the extracted game files. The original ZIP remains in the repository.

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open **Actions** and run **Deploy AMAZON to GitHub Pages** (or push a new commit affecting the ZIP/workflow).
4. When the deployment finishes, open the Pages URL shown in the workflow deployment.

## Local testing

Extract `amazon-v2.1-patch.zip`, then serve the extracted folder with a local web server. Do not open `index.html` directly as a file because the game uses JavaScript modules and an import map.

## Current build notes

This is an early playable foundation, not the finished game. The README and source identify placeholder visuals and systems that are not implemented yet. Test on desktop and Android browsers before treating the build as release-ready.

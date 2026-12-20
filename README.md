# DP Global Official Website

Ready-to-deploy static website for **DP Global**, built with HTML, CSS, and JavaScript.

## Files Included
- `index.html` — Main homepage (MUST be at the root of your GitHub repository to avoid 404 errors)
- `style.css` — Navy & gold responsive styling
- `script.js` — Mobile menu, dynamic year, and contact form handler
- `404.html` — Custom fallback page that redirects back to `index.html`
- `.nojekyll` — Tells GitHub Pages to serve files directly without Jekyll processing

## How to Fix 404 & Deploy on GitHub Pages
1. Extract this ZIP file on your computer.
2. Open your GitHub repository.
3. Upload **all extracted files directly into the root folder** of your repository (do NOT upload them inside a subfolder like `dp-global-website/`).
4. Make sure the main file is named exactly `index.html` (all lowercase).
5. Commit your changes to the `main` branch.
6. Go to **Settings** → **Pages**.
7. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
8. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
9. Wait 1–2 minutes and refresh your live GitHub Pages URL (`https://<your-username>.github.io/<your-repo-name>/`).

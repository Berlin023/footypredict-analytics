# FootyPredict Analytics — Android PWA v0.2

This is a mobile-friendly Progressive Web App prototype. It can be hosted as a static website and installed from Chrome on Android.

## Publish with GitHub Pages
1. Create a GitHub repository named `footypredict-analytics`.
2. Upload all files in this folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will look like `https://YOUR-USERNAME.github.io/footypredict-analytics/`.

## Install on Android
1. Open the published URL in Chrome.
2. Open Chrome's three-dot menu.
3. Choose **Install app** or **Add to Home screen**.

## Current functionality
- Responsive mobile interface.
- Competition and match details fields.
- Inputs for last-10, home-only and away-only goal averages.
- xG/xGA and Over 2.5/BTTS trend inputs.
- Poisson estimates for goal totals, BTTS and 1X2/double chance.
- Optional bookmaker odds comparison.

## Important limitations
This prototype is a calculator, not yet an automated live-data application. The user must enter verified statistics. It does not yet fetch fixtures, results, xG, injuries, suspensions or odds. Do not put private API keys in this static website. Automated feeds require a secure backend and a database.

Predictions are statistical estimates, not guarantees. The current model is a simple baseline and should be tested against historical results before use.

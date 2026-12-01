<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/f25a6329-79a5-4e65-aa3c-1ee607161577

## Run Locally

**Prerequisites:** Node.js (v22 recommended)

1. Install dependencies:
   `npm install`
2. Start the development server:
   `npm run dev`
3. Type-check and build for production:
   `npm run lint && npm run build`
4. Preview the production bundle locally:
   `npm run preview`

## Deployment

Pushes to `main` automatically build (`npm run build`) and deploy `dist/` to GitHub Pages via `.github/workflows/deploy.yml`.

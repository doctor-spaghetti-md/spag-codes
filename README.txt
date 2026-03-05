Deploying this dashboard (GitHub Pages / Netlify)

This build does NOT fetch any CSV. The playlist data is embedded directly in index.html,
so it works on:
- GitHub Pages
- Netlify
- opening index.html directly (no local server needed)

Files:
- index.html  (includes embedded data)
- styles.css
- app.js

GitHub Pages:
1) Create a repo and upload these files to the repo root.
2) Settings -> Pages -> Deploy from branch -> Branch: main / root.
3) Wait for the Pages URL, then open it.

Netlify:
- Drag-and-drop this folder (or this zip) into Netlify Deploys.


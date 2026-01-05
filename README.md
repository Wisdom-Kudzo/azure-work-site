# Azure Works Landing Page

Static site representing Azure Works (Wisdo Azure). Includes contact information and service overview for lottery automation.

## Local Preview

```bash
cd azure-works-site
python -m http.server 8001
```

Visit http://localhost:8001

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `azure-works-site`).
2. Copy the contents of this folder (index.html, styles.css, script.js, README.md) into the repo root and push.
3. In GitHub, open **Settings → Pages**, choose **Deploy from branch**, select the default branch (usually `main`) and `/ (root)`.
4. Save. GitHub builds the static site. After a few minutes your site appears at `https://<your-username>.github.io/<repo-name>/`.
5. Update the URL in Meta Business verification forms to this published address.

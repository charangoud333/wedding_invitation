# Deploying this static site

This project is a simple static website (root `index.html`) and can be deployed using any static hosting provider. Below are quick ways to deploy it.

**GitHub Pages (recommended)**

1. Create a GitHub repository and push this folder to the `main` branch.

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
# create a repo on GitHub, then:
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

The included GitHub Actions workflow (`.github/workflows/deploy.yml`) will publish the site to GitHub Pages automatically on pushes to `main`.

**Netlify**

- Drag-and-drop the site folder to the Netlify drop zone, or connect your GitHub repo to Netlify and it will build and deploy on push.

**Vercel**

- Import the GitHub repo into Vercel and deploy; Vercel will detect a static site and publish it.

If you need help pushing to GitHub or want me to create a different CI config (Netlify/Vercel), tell me which service and I'll add it.

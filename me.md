```md
# neurobytex — Astro TypeScript portfolio

This repo contains a minimal Astro + TypeScript portfolio scaffold with Markdown-driven project pages.

Quick local dev
1. Clone the repo:
   git clone https://github.com/neurobytex/neurobytex.git
   cd neurobytex

2. Install:
   npm install

3. Run dev server:
   npm run dev

Build
- npm run build
- npm run preview

Add new projects
- Add a new markdown file under src/content/projects/ with frontmatter:
  ---
  title: "Project Title"
  description: "Short description"
  tech: "Tech stack"
  link: "https://... (optional)"
  date: "YYYY-MM-DD"
  image: "/images/..."
  ---
  Longer description (MD)

Deploy to GitHub Pages (project site)
1. Push this repo to GitHub (main branch).
2. In the repository settings → Pages:
   - Source: Branch = main, Folder = / (root)
   - Save. GitHub will publish the site at:
     https://neurobytex.github.io/neurobytex/

Notes
- If you prefer an automatic deploy pipeline, I can add a GitHub Actions workflow that builds and publishes the static site to the gh-pages branch.
- To have me push the files directly to the repo, confirm you want me to proceed and grant push access (or add me as a collaborator). I can then retry the push and create the initial commit/branch.
```

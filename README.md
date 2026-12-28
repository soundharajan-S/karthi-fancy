# Karthi Fancy Store
1. Create a GitHub repo and upload all these files to the `main` branch (keep the folders, including `.github`).
2. In Render: New > Blueprint > select the repo.
3. In Render: open the service > Settings > Deploy Hook > copy the URL.
4. In GitHub: Settings > Secrets and variables > Actions > New secret, name `RENDER_DEPLOY_HOOK`, paste the URL.
5. GitHub: Actions tab > Deploy to Render > Run workflow.
`build.py` regenerates the ads and page (needs Pillow).

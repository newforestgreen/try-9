# Artist site (JSON-driven)

## Local preview
Run a local server in this folder:

```bash
python -m http.server 8000
```

Open: http://localhost:8000

## GitHub Pages
1. Push this repo to GitHub
2. Settings → Pages
3. Deploy from branch: `main` (root)

The site loads `data/projects.json` and highlights a project every 15 seconds.

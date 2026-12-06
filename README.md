# Qwen 4 on Basalt — performance vs cost

Static site (five pages, inline SVG charts, no JavaScript, no build step).

Publishing to GitHub Pages:

1. Push this folder to a repo (folder contents at the repo root, or rename to `docs/` for a mixed repo).
2. Repo → Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)` (or `/docs`).
3. Site appears at `https://<user>.github.io/<repo>/`.

Charts and tables are generated from the raw test files in `Results/`; the builders live in `../Reports/build/`.

# CPSO Platform Documentation

Client-facing documentation for the California Private Security Organization (CPSO) website platform.

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## View online (GitHub Pages)

After pushing this repo to GitHub and enabling Pages, the docs will be available at:

```
https://hatimct.github.io/cpso-documentation-ct/
```

## Local preview

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-docs.txt
mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Deploy to GitHub Pages

1. Repository: [HatimCT/cpso-documentation-ct](https://github.com/HatimCT/cpso-documentation-ct)
2. Push this folder:

```bash
git remote add origin git@github.com:HatimCT/cpso-documentation-ct.git
git push -u origin main
```

3. In GitHub → **Settings → Pages**, set **Source** to **Deploy from a branch** and branch **`gh-pages`** (created automatically by the GitHub Action on first push).

Alternatively, the included GitHub Action (`.github/workflows/deploy.yml`) runs `mkdocs gh-deploy` on every push to `main`, which builds and publishes to the `gh-pages` branch automatically.

## Contents

| Section | Description |
|---------|-------------|
| Platform Overview | Roles, architecture, getting started |
| Features | Dashboards, lookup, mapping, reviews, docs, messaging, training, jobs |
| Technical Reference | File map, database, API, theme |
| Project History | Scope of work, completed tasks, pending work |

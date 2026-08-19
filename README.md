# RLVa Wiki

Community documentation for [RLVa](https://wiki.catznip.com/index.php/Category:RLVa), the extended reimplementation of the RestrainedLove API (RLV) for Second Life.

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed via GitHub Pages.

## Local Development

```bash
pip install mkdocs-material
mkdocs serve
```

The site will be available at `http://127.0.0.1:8000`.

## Building

```bash
mkdocs build --strict
```

Output is written to `site/`.

## Deployment

Pushes to `main` automatically build and deploy to GitHub Pages via the workflow in `.github/workflows/ci.build+deploy.yml`.

## Source Code Reference

This wiki has been cross-referenced against **Firestorm 7.2.5.81383** source code. Command availability, flags, and behavior may differ in other viewers or Firestorm versions.

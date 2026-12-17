# XRP Workshop Guide

Workshop docs for building an [XRP robot](https://experientialrobotics.org/), installing the
WPILib firmware, checking it with the [XRP System Check](https://bb-frc-workshops.github.io/xrp-system-test/),
and running WPILib code on it.

Published at <https://bb-frc-workshops.github.io/xrp-workshop-guide/>.

## Edit and preview

The pages are Markdown in `docs/`, built with MkDocs Material.

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdocs serve   # http://127.0.0.1:8000
```

## Deploy

`.github/workflows/pages.yml` builds with `mkdocs build --strict` on every push and PR, and
deploys `main` to GitHub Pages. In the repo, set **Settings → Pages → Source** to
**GitHub Actions**.

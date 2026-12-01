# DS 115 — Lecture 2: From Observations to Answers

Lecture 2 of 6 in **DS 115: Exploring Data Science**.

- **Course home (site):** https://DS-115.github.io/ds115/
- **This site (once published):** https://DS-115.github.io/ds115-lecture-2/

## What's in this repository

- `index.qmd` — landing page for the lecture.
- `slides/day2.qmd` — the lecture slides (Quarto / Reveal.js).
- `slides/day2_assets/` — the student-success data used in the slides: raw and cleaned CSVs, generated figures, generated Markdown snippets, and `day2_student_success_data.py`, which regenerates them.
- `requirements-day2.txt` — Python packages needed only to regenerate the Day 2 assets (not needed to build the site).
- `README_DAY2_INTEGRATION.md` — original notes on how the Day 2 materials were built.
- `theme.scss` and `slides/_metadata.yml` — the shared DS 115 slide theme and deck defaults.

## View it locally

Install [Quarto](https://quarto.org), then from this directory:

```sh
quarto render
```

Open `docs/index.html` in a browser, or use `quarto preview` to watch changes.

## Regenerate the Day 2 data assets (optional)

```sh
pip install -r requirements-day2.txt
python slides/day2_assets/day2_student_success_data.py
```

Then re-render with Quarto as usual.

## How it's published

The GitHub Actions workflow in `.github/workflows/quarto-github.yml` renders the site on every push to `main` and deploys the output to the `gh-pages` branch. In the repository's GitHub Pages settings, choose **Deploy from a branch** → `gh-pages` → `/`.

## Course navigation

- [DS 115 course home](https://DS-115.github.io/ds115/)
- Previous: [Lecture 1 — What is Data Science, and why is it so broad?](https://DS-115.github.io/ds115-lecture-1/)
- Next: [Lecture 3 — Data Science in the Workplace](https://DS-115.github.io/ds115-lecture-3/)

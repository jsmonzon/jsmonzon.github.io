# jsmonzon.github.io

Personal research website of J. Sebastian Monzon, built with Jekyll on GitHub Pages
(based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template).

## Where things live

| What | File |
| --- | --- |
| Name, sidebar bio, profile links | `_config.yml` (the `author:` block) |
| Top menu | `_data/navigation.yml` |
| Home page / bio | `_pages/about.md` |
| Publications | `_pages/publications.md` and `_data/publications.yml` |
| Leadership and Service | `_pages/talks.md` (served at `/leadership/`) |
| Teaching and Learning | `_pages/teaching.md` |
| Photo blog | `_pages/blog.md` (photos in `images/`) |
| Research summaries | `_portfolio/` |
| CV | `files/JSM_CV.pdf` (replace the PDF, keep the name) |

## Adding a paper

1. Add the paper to `_pages/publications.md` (title, `### Journal, Year`, abstract, figure in `files/`).
2. Under the abstract, add `{% include paper-links.html id="short-name-year" %}`.
3. Add an entry with the same `id` and the paper's SciX bibcode to `_data/publications.yml`.
4. Update `files/JSM_CV.pdf`.

## Citation counts (SciX)

`.github/workflows/update-citations.yml` runs every Monday (or by hand from the
Actions tab: "Update citation counts" > "Run workflow"). It runs
`scripts/update_citations.py`, which asks SciX (NASA ADS) for each paper's citation
count and current bibcode, and writes `_data/citations.yml`.

It needs a repository secret named `ADS_API_TOKEN` holding your SciX API token
(free, from https://scixplorer.org/user/settings/token). Add it under
Settings > Secrets and variables > Actions.

## Previewing locally

```
bundle install
bundle exec jekyll serve -l -H localhost
```
Then open http://localhost:4000.

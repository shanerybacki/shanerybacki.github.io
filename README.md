# shanerybacki.github.io

Personal academic site. Plain Jekyll (no theme), built by GitHub Pages.

## Where to edit things

| What | File |
| --- | --- |
| Research statement + about text | `index.md` |
| Name, position, email, social links, CV link | `_config.yml` |
| Publications | `_data/publications.yml` |
| Teaching | `_data/teaching.yml` |
| Education | `_data/education.yml` |
| Top navigation | `_data/nav.yml` |
| Colors, fonts, spacing | `assets/css/main.scss` (variables at the top) |

### Publication fields
`title`, `authors` (wrap your name in `<strong>`), `image`, `notes` (status pill, e.g. "Preprint"),
`venue`, and any links: `pdf`, `biorxiv`, `arxiv`, `code`, `slides`, `page`, `bibtex`.

### Adding a new page later
1. Create e.g. `blog.md`:
   ```
   ---
   layout: default
   title: Blog
   permalink: /blog/
   ---
   ```
2. Add `- title: Blog` / `url: /blog/` to `_data/nav.yml`.

## Run locally
```
bundle install
bundle exec jekyll serve
```
(Requires Ruby ≥ 3.0, e.g. `brew install ruby`.)

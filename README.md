# UK Data Removal Guide

Static Jekyll site (GitHub Pages build, Jekyll 3.10, no theme). Free UK guides to getting off people-search sites, Incogni affiliate link on each page.

- Preview: `jekyll serve --livereload` then http://localhost:4000
- New guide: a root `.md` with `title`, `description`, `permalink` and `checked` (the home page lists every page with `checked`)
- Paid service links live in `affiliate:` in `_config.yml`. Swap a URL there once approved and every page updates (links carry rel="sponsored")
- Page plan and research: `~/docs/footprint-removal/` (`guide-site-page-list.md`, `research-2026-10-14.md`)

<a href="https://www.buymeacoffee.com/darthvader666uk" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" style="height: 51px !important;width: 217px !important;" ></a>

## Publishing (GitHub Pages, free)

Lives at https://darthvader666uk.github.io/uk-data-removal-guide/ (`url` + `baseurl` in `_config.yml`). Internal links in Markdown must use `{{ '/slug/' | relative_url }}` or they break under the `/uk-data-removal-guide` prefix.

1. Create the public repo, push `main`, then Settings → Pages → Deploy from a branch → `main` / root.
2. Google Search Console: add a URL-prefix property for the full URL above, choose the HTML tag method, uncomment `webmaster_verifications` in `_config.yml` and paste the `content` value into `google:`, push, press Verify, then submit `sitemap.xml`. (robots.txt is ignored on a github.io sub-path, so the sitemap MUST be submitted by hand.)
3. Bing Webmaster Tools: import the site from Search Console (covers Bing, DuckDuckGo and ChatGPT search).

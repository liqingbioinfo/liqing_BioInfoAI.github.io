# liqingbioinfo.github.io

Personal academic + technical portfolio for **Qing Li, Ph.D.** — computational oncology,
statistical genetics, multi-omics integration.

## Structure

```
index.html                 single self-contained page (HTML + embedded CSS, no build step)
assets/qing.jpg            profile photo (also used as favicon)
assets/Qing_Li_CV.pdf      downloadable CV — replace with the current version when the CV updates
CNAME                      optional: only if a custom domain is used
```

There is no framework, no bundler, and no dependency to install. Open `index.html` in a browser
to preview; push to GitHub to publish.

## Deploying on GitHub Pages

1. Create a repository named exactly `liqingbioinfo.github.io` under the `liqingbioinfo` account.
2. Copy `index.html`, `assets/`, and this README into it.
3. `git add -A && git commit -m "Initial portfolio" && git push origin main`
4. Repository **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
5. The site goes live at `https://liqingbioinfo.github.io` within a few minutes.

For a custom domain, add a `CNAME` file containing only the domain name, and point a DNS
CNAME record at `liqingbioinfo.github.io`.

## Editing

All content is plain HTML inside `index.html`, organised in clearly commented `<section>` blocks:

| Section id     | Contents                                                      |
|----------------|---------------------------------------------------------------|
| `about`        | Hero: name, role, summary, focus pills, stat row, contact card |
| (news)         | Three short cards — the most frequently updated block          |
| `research`     | Four research themes                                           |
| `highlights`   | Figure gallery (currently placeholders)                        |
| `projects`     | Methods and software with repository links                     |
| `skills`       | Tag panels by technical domain                                 |
| `publications` | First-author / co-first-author work, plus manuscripts under review |
| `talks`        | Talks and posters                                              |
| `teaching`     | Teaching, service, education, industry experience, awards      |
| `collaborations` | Collaborating groups and resources                           |
| `sponsorship`  | Placeholder — marked *under development*                       |
| `contact`      | Email and address                                              |

Collaborative (non-first-author) publications are intentionally **not** listed; the page points
to ORCID for the complete record.

Spots that need attention are flagged inline with a `<span class="badge">` marker:

- `add figures` — in `#highlights`, swap each `<div class="gph">…</div>` placeholder for
  `<img src="assets/highlight1.png" alt="…"/>` once figures are dropped into `assets/`.
- `add link` — in `#projects`, replace the generic GitHub profile URL with the specific
  repository URL for edLMM, XA4C, and the transfer-learning framework.
- `editable` — the news block; update as papers land.

### Theme

Colours are CSS custom properties at the top of the `<style>` block. To re-theme, change
`--accent` (teal `#0d9488`) and `--accent2` (indigo `#4f46e5`); everything else follows.

## Adding a publication

Copy an existing `<li>` in the relevant `<ol class="publist">` and edit in place. Bold your own
name with `<b>Li Q</b>`, mark joint first authorship with `*`, and link the PMID to
`https://pubmed.ncbi.nlm.nih.gov/<PMID>/`.

If you add a publication, update the `<div class="stat">` counters in the hero so they stay
consistent with the list.

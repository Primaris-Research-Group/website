# www.primaris-research.org

The Primaris Research Group home page: one static page, served by GitHub Pages from this repository's `main` branch.

- `index.html` is the page. It loads nothing from other sites: the fonts (Montserrat and Geist Mono, under the SIL Open Font
  License; see `assets/fonts/OFL-*.txt`) and the marks are in `assets/`.
- `contribute/index.html` is the Contribute page (www.primaris-research.org/contribute/). It shares the home page's styles,
  header and footer by copy; keep them in step by hand.
- `CNAME` holds the custom domain. DNS: `www` is a CNAME to `primaris-research-group.github.io`.
- PROCURATOR's own site and documentation are at https://docs.primaris-research.org/procurator/ (built from
  `procurator-core`).

To change the page, edit `index.html` and push to `main`; Pages publishes it within a minute or two.

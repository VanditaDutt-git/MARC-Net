# MARC-Net

**MARC-Net: Masked Anticipatory Reconstruction with Contrastive Learning for Accident Anticipation**
Vandita Dutt, Sachin Kumar Bairwa, Dinesh Singh — IIT Mandi. WACV 2027.

Project page: https://vanditadutt-git.github.io/MARC-Net/

## Updating the project page

The site is a static page served by GitHub Pages from the `main` branch root.

- `index.html` — all content. Marker comments (`[TITLE]`, `[AUTHORS]`, `[LINKS]`, `[ABSTRACT]`, `[VIDEO]`, `[METHOD]`, `[RESULTS]`, `[QUALITATIVE]`, `[ABLATION]`, `[BIBTEX]`) show where to edit.
- `static/images/` — figures (`architecture.png` was rendered from `marc_net/architecture.pdf`). `static/videos/` — videos (e.g. `teaser.mp4`).
- `static/css/index.css` — styling.
- To enable a link button (Paper / arXiv / Supplementary), set its `href` and remove the `is-static` class.

Edit, commit and push to `main`; the site redeploys within about a minute.
Preview locally with `python3 -m http.server` and open http://localhost:8000.

The page layout is adapted from [Nerfies](https://github.com/nerfies/nerfies.github.io) (CC BY-SA 4.0).

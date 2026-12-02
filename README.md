# librebraille.github.io

The LibreBraille website, built with [Hugo](https://gohugo.io/) and the
[Hextra](https://github.com/imfing/hextra) theme. Pushing to `main` deploys it
to GitHub Pages through `.github/workflows/pages.yml`.

## Build

Hextra is a Git submodule. Clone with it, then build:

```sh
git clone --recurse-submodules https://github.com/LibreBraille/librebraille.github.io
hugo server     # preview at http://localhost:1313
hugo --minify   # writes the site to public/
```

## Layout

| Path | Contents |
| --- | --- |
| `content/_index.md` | Home page. |
| `content/cellshock/_index.md` | Cellshock. |
| `content/sdk/_index.md` | Bread SDK. |
| `content/docs/` | Documentation: the index of every guide, plus the install guide, FAQ and firmware research. |
| `layouts/landing.html` | Page layout with the hero, driven by each page's `hero` front matter. |
| `layouts/_partials/braille-display.html` | The braille display graphic: a word in 8-dot braille on a 20-cell display. |
| `layouts/_shortcodes/` | `actions` and `button` for link buttons. |
| `assets/css/custom.css` | Colors, fonts and the graphic's animation. |
| `static/fonts/` | Atkinson Hyperlegible Next and Mono, under the SIL Open Font License. |

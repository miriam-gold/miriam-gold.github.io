# Bulletin

The theme for Miriam Gold's site. To preview it without changing anything, run
this from the repository folder:

    hugo server --theme bulletin

To make it the real theme, set `theme = "bulletin"` in `config.toml`.

## Where things are edited

- Bio and CV link: `content/sections/aboutme.md`. The CV link in the panel
  always opens `static/pdf/cv.pdf`.
- Email, at the end of About: `content/sections/contact.md`
- Publications: `data/publications/`
- Working papers: `data/working_papers/`
- Work in progress: `data/work_in_progress/`
- Subtitle under your name: `layouts/partials/panel.html`
- Photo: `logo` in `config.toml`, with the file in `content/`. Hugo crops and
  shrinks it, so a full-size original is fine.
- Colors: the first lines of `static/css/style.css`

Papers use the same fields as before: title, pdflink, coauthors, book, note,
links, abstract. They appear under Research, and a
subheading with nothing under it disappears.

The typeface is TeX Gyre Heros, a free version of Helvetica, under the GUST Font
License.

<div align="center">

# FixDL — front end

**Static front end for a software download portal** — built with HTML, Tailwind CSS and a touch of jQuery.

</div>

## About

FixDL (short for _Fix Download_) is a lightweight landing layout for a software download site: top navigation, a notice bar, a featured download card (title, publish date, comment count, description, preview image) and a download button that points at the live article.

The interface copy is Persian and right-to-left, so the layout is wired for RTL from the start. All copy, links and sample entries live directly in `index.html` for now.

## Stack

- **HTML5** — one `index.html` page
- **Tailwind CSS 3** — utility classes plus a small custom layer in `input/input.css`
- **jQuery 3** — loaded locally from `node_modules` (placeholder for future interactions)
- **Font Awesome 6** webfonts and **IranYekan** font files, bundled under `fonts/`

## Project layout

```
index.html            the page (markup + copy)
input/input.css       Tailwind source + custom components and theme variables
css/style.css         compiled stylesheet
js/index.js           small jQuery entry point
img/                  icons, patterns and product previews
fonts/                IranYekan (text) and Font Awesome webfonts
tailwind.config.js    Tailwind config
package.json          scripts and dev dependencies
```

## Getting started

```bash
npm install
npm run dev      # watch Tailwind and rebuild css/style.css on change
npm run build    # one-off minified build of css/style.css
```

Then open `index.html` in a browser (or serve the folder with any static server, e.g. `python3 -m http.server`). `npm install` is required once because the page loads jQuery from `node_modules`.

## Notes

- The palette and shadows are defined as CSS variables at the top of `input/input.css`.
- The download button links to the live article on the main site; wire it to your own catalogue data when connecting a backend.
- `css/style.css` is generated from `input/input.css` — edit the source, then rebuild.

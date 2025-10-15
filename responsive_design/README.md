
Responsive Design Exercises
===========================

This folder contains a sequence of small responsive web design exercises used for learning layout, flexbox, grid, media queries, and responsive images.

Structure
---------

- `NN-index.html` — lesson HTML file (NN is a two- or three-digit lesson number)
- `NN-styles.css` — corresponding stylesheet for that lesson
- `images/` — supporting images used by the lessons (icons, photos, banners)

Quick start — preview locally
-----------------------------

1. From the repository root run a lightweight HTTP server (Python 3):

```bash
python3 -m http.server 8000
```

2. Open a lesson in your browser, for example:

```
http://localhost:8000/responsive_design/01-index.html
```

Notes and tips
--------------

- Many lessons include multiple source images sized for different breakpoints — inspect the HTML to see `srcset` and `sizes` usage.
- If you want to edit styles in the browser, open Developer Tools and try Live Edit or apply changes in the stylesheet files stored here.
- Some filenames in the folder may contain typos (for example `00-index.html.html`). Use the numbered `NN-index.html` files (like `01-index.html`) when previewing.

Adding new lessons
------------------

When adding a new exercise:

1. Use the next available lesson number (e.g., `11-index.html`, `11-styles.css`).
2. Keep image assets in the `images/` folder and reference them with relative paths.
3. Update this README with a short line describing the new lesson if it introduces a new concept.

Credits
-------

This collection was adapted from classic responsive web design practice exercises and includes images and assets for demonstration purposes.

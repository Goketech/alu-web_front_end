
alu-web_front_end
=================

Frontend exercises and examples used for ALU (Andela Learning Unit) responsive web design practice.

Overview
--------

This repository contains a collection of small responsive web design exercises and example pages. Each exercise demonstrates layout techniques, responsive patterns, and CSS approaches used to build modern, adaptable interfaces.

Repository structure
--------------------

- `responsive_design/` — a set of numbered exercises and supporting assets (HTML, CSS, images). Each lesson has its own HTML and CSS files named with a leading lesson number.

How to view the examples
------------------------

You can open any of the HTML files in a modern browser. From the project root, open a file such as:

 - `responsive_design/00-index.html.html` (note: this file name contains an extra `.html` in the original repository — use the lesson index files like `01-index.html`, `02-index.html`, etc.)

To preview quickly from the command line you can run a simple static server from the repository root (requires Python 3):

```bash
# from repository root
python3 -m http.server 8000
# then open http://localhost:8000/responsive_design/01-index.html
```

Contents of `responsive_design/`
--------------------------------

Each numbered pair follows the pattern:

- `NN-index.html` — the lesson HTML
- `NN-styles.css` — the lesson stylesheet

There is also a `images/` folder containing example images used by the pages.

Contributing
------------

If you'd like to contribute improvements, fixes, or new exercises:

1. Fork the repository and create a branch.
2. Add or update lesson files. Keep naming consistent with the `NN-` prefix.
3. Open a pull request with a short description of changes.

License
-------

This repository doesn't include an explicit license file. If you want to add one, consider adding an OSI-approved license (for open-source sharing) such as MIT or Apache-2.0 and update this README with the chosen license text.

Contact
-------

For questions about the exercises or repository structure, open an issue in this repository.

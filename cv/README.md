# CV

LaTeX source for Bharath Namboothiry's CV.

- `cv.tex`: content
- `cvstyle.sty`: layout (section style, entry macros, publication list)

Build with `make` from this folder. It runs `latexmk -pdf` and then copies `cv.pdf` to the repo root, where the website links to it. You can also upload both `.tex` and `.sty` to Overleaf.

To drop the one-line summaries under each paper, uncomment `\showsummariesfalse` near the top of `cv.tex`.

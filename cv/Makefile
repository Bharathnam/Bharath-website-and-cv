all: cv.pdf ../cv.pdf

cv.pdf: cv.tex cvstyle.sty
	latexmk -pdf -interaction=nonstopmode cv.tex

# The website links to cv.pdf at the repo root
../cv.pdf: cv.pdf
	cp cv.pdf ../cv.pdf

clean:
	latexmk -c

.PHONY: all clean

# Building the preprint

Use pdfLaTeX from a recent TeX Live installation. The source uses Latin Modern, geometry, the AMS packages, booktabs, xcolor, TikZ and hyperref.

In the directory containing **main.tex**, run the following three passes to resolve the contents, citations and cross-references.

~~~sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
~~~

The output is **main.pdf**. The bibliography is in **references.tex**. The figure is drawn directly in **lower.tex**. The build requires no BibTeX step, separate graphics files, network access or shell commands from the document.

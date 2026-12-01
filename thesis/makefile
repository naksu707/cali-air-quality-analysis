# Compilación local con XeLaTeX + Biber (en Overleaf no se usa).
# Las órdenes deben empezar con TAB, no con espacios.
# Si activa el paquete minted, cambie XELATEX a: xelatex -shell-escape

XELATEX = xelatex
DOC = main

.PHONY: all clean distclean

all:
	$(XELATEX) $(DOC).tex
	biber $(DOC)
	$(XELATEX) $(DOC).tex
	$(XELATEX) $(DOC).tex
	$(MAKE) clean

# borra los archivos auxiliares y conserva el PDF
clean:
	latexmk -c $(DOC)
	rm -f $(DOC).bbl $(DOC).run.xml $(DOC).xdv $(DOC).synctex.gz

# borra también el PDF
distclean: clean
	rm -f $(DOC).pdf

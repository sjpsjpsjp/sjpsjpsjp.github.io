# LaTeX sources for the PDFs linked from www.sethpruitt.net.
#
# Nothing in this directory is published. Jekyll skips underscore-prefixed
# directories, and _tex/ is also listed under `exclude` in ../_config.yml.
# Only the built PDFs, copied up to the repo root, are served by the website.
#
#   make          build everything (the CV included) and put the PDFs at the root
#   make docs     build only the standalone documents, not the CV
#   make clean    remove build artifacts (they are gitignored anyway)
#
# Nothing needs to be copied by hand. The PDF that pdflatex leaves in _tex/ is
# just working output; the copy at the repo root is the published one.
#
# To add a document: drop foo.tex here, add foo.pdf to PUBLISH below, run make,
# and link foo.pdf from the site. Commit both _tex/foo.tex and the root foo.pdf.

ROOT    := ..

# Documents promoted to the repo root, where the website serves them.
# Publishing is opt-in on purpose. _tex/ exists so that nothing reaches the
# public site by accident, and the two failure modes are not symmetric: forget
# to list a document and its link 404s, which you notice at once; publish one
# by accident and it sits on a public site indefinitely.
PUBLISH := \
  jfe2019_corrigendum.pdf \
  jfe2016_corrigendum.pdf \
  joe2015_corrigendum.pdf

# Every .tex here is compiled locally; only PUBLISH is copied to the root.
SOURCES := $(filter-out spcv.tex,$(wildcard *.tex))
LOCAL   := $(SOURCES:.tex=.pdf)

.PHONY: all docs clean
all: docs $(ROOT)/spcv.pdf

docs: $(LOCAL) $(addprefix $(ROOT)/,$(PUBLISH))

# Without this, make treats the local PDFs as intermediates of the copy rule
# below and deletes them after copying, forcing a full rebuild every run.
.SECONDARY: $(LOCAL)

%.pdf: %.tex
	latexmk -pdf -interaction=nonstopmode $<

$(ROOT)/%.pdf: %.pdf
	cp $< $@

# The CV is special. ../generate_pages.py compiles it *and* regenerates
# research.html, downloads.html, pruitt_bib.bib and the index.html bio/honors
# from the \web... metadata inside spcv.tex, then copies the PDF to the root.
# An explicit rule beats the pattern rule above, so make routes spcv through it.
$(ROOT)/spcv.pdf: spcv.tex $(ROOT)/maintained.json
	cd $(ROOT) && python3 generate_pages.py

clean:
	latexmk -C

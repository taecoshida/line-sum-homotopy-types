# The Logarithmic Order of the Number of Homotopy Types of Simplicial Complexes

**Published unreviewed preprint (Zenodo, 25 December 2026).**

**DOI:** https://doi.org/10.5281/zenodo.25616780  
**Zenodo record:** https://zenodo.org/records/25616780

Author: Tae Coshida · ORCID: 0009-0005-8592-8389 · Independent Researcher.

We prove that the base-two logarithm of the number h(n) of homotopy types of simplicial complexes on n vertices satisfies

`log_2 h(n) = Theta(binomial(n, floor(n/2)))`.

The upper bound follows from known Dedekind-number estimates; the contribution is an explicit construction yielding a matching-order lower bound.

## Files

- `paper.pdf` — manuscript
- `paper.tex` — LaTeX source
- `REFERENCES.bib` — bibliography
- `LICENSE.md` — CC BY 4.0 for the manuscript
- `SHA256SUMS.txt` — integrity checksums

## Build

Run `pdflatex paper.tex`, `bibtex8 paper` (or `bibtex paper`), and `pdflatex paper.tex` twice.

## Status and attribution

This is an **unreviewed preprint**, not a peer-reviewed publication. Anthropic Claude, OpenAI GPT, and Google Gemini model families contributed to the research workflow. The human author is responsible for the manuscript. No full formal proof-assistant verification is claimed.

The DOI above identifies the published Zenodo preprint. This GitHub repository may remain private until separately released.

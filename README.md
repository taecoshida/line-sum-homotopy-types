# The Logarithmic Order of the Number of Homotopy Types of Simplicial Complexes

**Version 2, 25 December 2026. Unreviewed preprint.**

**Hexagon:** https://hexagonmath.org/2612.07427v2

Author: Tae Coshida · ORCID: 0009-0005-8592-8389 · Independent Researcher.

We prove that the base-two logarithm of the number h(n) of homotopy types of simplicial complexes on n vertices satisfies

`log_2 h(n) = Theta(binomial(n, floor(n/2)))`.

The upper bound follows from known Dedekind-number estimates. The lower bound follows from an explicit construction that realizes prescribed finite abelian groups as the only homology of a complex with few vertices.

## Versions

| Version | Where | Main differences |
| --- | --- | --- |
| 2 | [hexagon:2612.07427v2](https://hexagonmath.org/2612.07427v2), the files in this repository | New and shorter construction. Realization theorem for all dimensions d with 3 ≤ d ≤ n − 13. Constant 3·2^(−15). Asymptotic number of vertices needed for given torsion (Theorem 1.5). |
| 1 | [hexagon:2612.07427v1](https://hexagonmath.org/2612.07427v1), [doi:10.5281/zenodo.25616780](https://doi.org/10.5281/zenodo.25616780), commit [`15a5e22`](https://github.com/taecoshida/line-sum-homotopy-types/tree/15a5e228fb4c4b1fa80fd82d2a740afa02db9660) | d = floor(n/2) + 1 and n ≥ 103. Constant 2^(−74). |

## Files

- `paper.pdf` — manuscript
- `paper.tex` — LaTeX source
- `REFERENCES.bib` — bibliography
- `LICENSE.md` — CC BY 4.0 for the manuscript
- `SHA256SUMS.txt` — integrity checksums

`UPLOAD_STATUS.md` and `ZENODO_METADATA_DRAFT.json` belong to the release of version 1.

## Build

Run `pdflatex paper.tex`, `bibtex paper`, and `pdflatex paper.tex` twice.

## Formal verification

Parts (i) and (ii) of Theorem 1.2, with the statements on the skeleton and the dimension, are verified in Lean 4 for all d with 3 ≤ d ≤ n − 13: [lean-proofs, commit `a3bfcd9`](https://github.com/taecoshida/lean-proofs/tree/a3bfcd9df0729bb5aedeb5cb009271f505236af5/homotopy-types). The other statements, including Theorem 1.1 as stated and Theorem 1.5, are not formally verified. Section 1.6 of the manuscript gives the details.

## Status and attribution

This is an **unreviewed preprint**, not a peer-reviewed publication. Anthropic Claude, OpenAI GPT, and Google Gemini model families contributed to version 1. Anthropic Claude found the construction of version 2, its extension to general d and Theorem 1.5, wrote the formal proof, and drafted the manuscript. The human author directed the project and is responsible for the manuscript. No priority is claimed.

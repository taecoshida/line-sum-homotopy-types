# The Logarithmic Order of the Number of Homotopy Types of Simplicial Complexes

**Version 3, 25 December 2026. Unreviewed preprint.**

**Hexagon:** https://hexagonmath.org/2612.07427v3

Author: Tae Coshida · ORCID: 0009-0005-8592-8389 · Independent Researcher.

We prove that the base-two logarithm of the number h(n) of homotopy types of simplicial complexes on n vertices satisfies

`log_2 h(n) = Theta(binomial(n, floor(n/2)))`.

The upper bound follows from known Dedekind-number estimates. The lower bound follows from an explicit construction that realizes prescribed finite abelian groups as the only homology of a complex with few vertices. The paper also determines, up to a factor 1 + o(1), the least number of vertices of a d-dimensional complex with given torsion in degree d − 1, uniformly in the group, as d tends to infinity (Theorem 1.7).

## Versions

| Version | Where | Main differences |
| --- | --- | --- |
| 3 | [hexagon:2612.07427v3](https://hexagonmath.org/2612.07427v3), the files in this repository | Construction with many blocks of auxiliary vertices (Theorem 1.3). All finite abelian groups in fixed dimension (Corollary 1.6). Asymptotic number of vertices for all nontrivial finite abelian groups (Theorem 1.7). Theorem 1.1 is unchanged. |
| 2 | [hexagon:2612.07427v2](https://hexagonmath.org/2612.07427v2), commit [`e664850`](https://github.com/taecoshida/line-sum-homotopy-types/tree/e6648506ace1784ca36baeb5f5dfa7f500dab6a3) | New and shorter construction. Realization theorem for all dimensions d with 3 ≤ d ≤ n − 13. Constant 3·2^(−15). Asymptotic number of vertices needed for given torsion (Theorem 1.5). |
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

The following is verified in Lean 4, in [lean-proofs, commit `89811eb`](https://github.com/taecoshida/lean-proofs/tree/89811ebbf97f2e6af7b8679792a18a10eb751ef3/homotopy-types):

- Theorem 1.2 (i) and (ii), with the statements on the skeleton and the dimension
- the same parts of Theorem 1.3, for d = 2, and for d ≥ 3 with a slightly smaller capacity
- Corollary 1.6 for fixed d, with a constant that depends on d

The other statements, including Theorem 1.1 as stated, Theorem 1.7 and Corollary 1.8, are not formally verified. Section 1.6 of the manuscript gives the details.

## Status and attribution

This is an **unreviewed preprint**, not a peer-reviewed publication. Anthropic Claude, OpenAI GPT, and Google Gemini model families contributed to version 1. Anthropic Claude found the constructions of versions 2 and 3, including Theorems 1.3 and 1.7, wrote the formal proof, and drafted both versions. A separate Claude session and Google Gemini audited the new results of version 3 starting from the written proofs; this is not independent human review. Corollary 1.6 answers a question of A. Newman that an unsigned manuscript, cited in the paper, had answered before. The human author directed the project and is responsible for the manuscript. No priority is claimed.

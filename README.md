# On the Arithmetic Complexity of Hypervolume Indicator Computation and Klee’s Measure Problem: Lower Bounds via Reduction from the Permanent

**Technical Report**

**Michael T.M. Emmerich** <br>
Faculty of Information Technology, University of Jyväskylä <br>
Revised 8 December 2026

[Read the Technical Report (PDF)](hypervolume_klee_permanent.pdf) · [LaTeX source](hypervolume_klee_permanent.tex) · [arXiv:2612.01636](https://arxiv.org/abs/2612.01636)

This repository contains the revision of 8 December 2026, based on [arXiv:2612.01636v1](https://arxiv.org/abs/2612.01636v1). The separate Related work section discusses exact algorithms and lower bounds for KMP and HVC, including fixed-dimensional, fine-grained, parameterized, counting, and arithmetic-circuit complexity. Two tables summarize the HVC bounds and the conditional KMP exponents. The revised report has 30 pages.

An earlier edition is archived on [Zenodo, DOI: 10.5281/zenodo.24559534](https://doi.org/10.5281/zenodo.24559534).

For a shorter exposition, see the companion WordPress article: [What Would VP ≠ VNP Mean for Hypervolume and Klee Measure?](https://emmerix.net/2026/11/26/what-would-vp-neq-vnp-mean-for-hypervolume-and-klee-measure/).

An explicit family of anchored boxes realizes the partial permanent as a residual volume. Coefficient extraction recovers the permanent, giving an unconditional arithmetic reduction from the permanent to the Hypervolume Indicator and the Klee Measure Problem.

**Conditional on VP ≠ VNP over the real numbers**, the constructed hypervolume family has no polynomial-size arithmetic circuits. The report gives self-contained proofs, the reverse reduction for rational inputs in the bit model, and connections with ordinary ℓ₁ magnitude. The row–column conflict graph and partial-permanent polynomial are due to Briquel and Koiran (2009).

A worked three-dimensional example illustrates how two conflict boxes leave five matching cells uncovered. The figures show both the distinction between Klee measure and hypervolume in two dimensions and the matching construction in three dimensions. The lower bound concerns growing dimension; for multiobjective optimization, where the number of objectives is normally fixed, its value is primarily theoretical.

## Build

The report is typeset on A4 paper in 12-point type. Run from the repository directory with a standard LaTeX installation; the bibliography is included in the source. [Additional and corrected BibTeX entries](additional_references.bib) are also supplied separately.

```sh
pdflatex -interaction=nonstopmode -halt-on-error hypervolume_klee_permanent.tex
pdflatex -interaction=nonstopmode -halt-on-error hypervolume_klee_permanent.tex
```

## Licence

Copyright © 2026 Michael T.M. Emmerich. The report, source, and original figures are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full text.

Suggested attribution: Michael T.M. Emmerich, *On the Arithmetic Complexity of Hypervolume Indicator Computation and Klee’s Measure Problem: Lower Bounds via Reduction from the Permanent*, Technical Report, revised 8 December 2026, [this repository](https://github.com/emmerichmtm/Hypervolume-Klee-Permanent), CC BY 4.0. Linked third-party works retain their own licences.

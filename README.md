# Products of Relatively Flat Modules for Non-Finitely Presented Test Modules (`FORM-20821`, Problem 11.6, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543047.svg)](https://doi.org/10.5281/zenodo.25543047)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](ProductsRelativelyFlat.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #5001](https://img.shields.io/badge/Unsolved%20Science-PR%20%235001-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5001)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) complete resolution of **Problem 11.6 (Products of Relatively Flat Modules for Non-Finitely Presented Test Modules)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, *Scholars Journal of Physics, Mathematics and Statistics* 13(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002` (catalog ID `FORM-20821`).

## Problem Statement (Problem 11.6, p. 344)

> Let $\mathcal{S}$ be a class of right modules that are not necessarily finitely presented, for instance all simple right modules. Characterise the rings over which the left modules $C$ with $`\operatorname{Tor}_1^R(X, C) = 0`$ for all $X \in \mathcal{S}$ are closed under direct products.

## Main Results

Let $R$ be an associative unital ring, $\mathcal{S}$ an arbitrary class of right $R$-modules (not necessarily finitely presented), and $`\mathcal{F}_{\mathcal{S}} = \{C \in R\text{-Mod} : \forall X \in \mathcal{S},\ \operatorname{Tor}_1^R(X, C) = 0\}`$.

1. **General Characterization (`tor1_prod_iff_syzygy_ML`, `tor1_prod_iff_uniform_PPStab`):**
   $`\mathcal{F}_{\mathcal{S}}`$ is closed under arbitrary direct products if and only if for every $X \in \mathcal{S}$ and every projective presentation $`0 \to K_X \to P_X \to X \to 0`$, the syzygy $`K_X`$ is $`\mathcal{F}_{\mathcal{S}}`$-Mittag-Leffler, if and only if $`K_X`$ satisfies uniform pp-stabilization on $`\mathcal{F}_{\mathcal{S}}`$.
2. **Cyclic & Simple / Max-Flat Specialization (`cyclic_tor1_prod_iff`, `maxFlat_prod_iff`):**
   For any class of cyclic right modules $`\mathcal{S} = \{R/I : I \in \mathcal{I}\}`$ (in particular all simple right modules, i.e., max-flat / $s$-flat left modules), product closure is equivalent to uniform pp-stabilization of every $I \in \mathcal{I}$ against the elementary linear equation $`\sum_{j=1}^n k_j c_j = 0`$ in $`C \in \mathcal{F}_{\mathcal{S}}`$.
3. **Recovery of Chase's Theorem & Proposition 3.1 (`fp_chase_recovery`):**
   When every $X \in \mathcal{S}$ is finitely presented, product closure is equivalent to $`R^I \in \mathcal{F}_{\mathcal{S}}`$ for all sets $I$, and to every $X \in \mathcal{S}$ being $`\mathrm{FP}_2`$.
4. **Sharp Separation 1 (`monoidRing_sharp_separation`):**
   Over the dyadic monoid domain $`R = \mathbb{F}_2[x^{D_{\ge 0}}]`$ (where $`D_{\ge 0} = \{a/2^k : a, k \in \mathbb{N}\}`$), $R^I$ is max-flat for every set $I$, yet max-flat left $R$-modules are **not** closed under direct products (witnessed by $`C_n = R / J_n`$).
5. **Sharp Separation 2 (`boolRing_maxFlat_closed_prod`, `boolRing_exists_non_fg_maxIdeal`):**
   Over the Boolean ring $`B = \prod_{n \in \mathbb{N}} \mathbb{F}_2`$, max-flat left $B$-modules are closed under arbitrary direct products, yet $B$ has a non-finitely-generated maximal ideal $M$ (so the simple module $B/M$ is not finitely presented, let alone $`\mathrm{FP}_2`$).

## Repository Contents

- [`ProductsRelativelyFlat.lean`](ProductsRelativelyFlat.lean) — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 6,041 lines, zero external imports, zero custom axioms, 8 audited main theorems).
- [`lean-toolchain`](lean-toolchain) — Pins `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py) — Portable Python 3 stdlib-only verification harness (live Lean 4 compilation, axiom audit, static hygiene, and independent computational checks).
- [`REPORT.md`](REPORT.md) — Full technical report with literature audit, proofs, and axiom table.
- [`LICENSE`](LICENSE) — MIT License.

## Verification

```bash
lean ProductsRelativelyFlat.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543047](https://doi.org/10.5281/zenodo.25543047)
- **Concept DOI (all versions):** [10.5281/zenodo.25543046](https://doi.org/10.5281/zenodo.25543046)
- **Zenodo Record:** https://zenodo.org/record/25543047

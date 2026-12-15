# Frobenius Compactness and Exponential Closedness for the Carlitz Exponential

Companion repository for the preprint **Frobenius Compactness and Exponential Closedness for the Carlitz Exponential** (Version 1), Zenodo, DOI [10.5281/zenodo.25217038](https://doi.org/10.5281/zenodo.25217038).

Let $\mathbb{F}_q$ be a finite field, $k=\mathbb{F}_q(\theta)$, let $\mathbb{C}_\infty$ be the completion of an algebraic closure of $\mathbb{F}_q((1/\theta))$, and let $e_C$ be the Carlitz exponential. We formulate a compactness principle for equations in which a Frobenius power dominates: an algebraic form (a valuative boundary bound that makes a projection proper), an analytic form (a finite free presentation over a Tate algebra in which the equations are perturbations of Frobenius powers), and a profinite form (a bounded loss in a compact dual). As a test of the principle we recover, with proofs that use it at the decisive step, Lang's theorem on torsors under connected algebraic groups over finite fields, the existence theorem of abelian class field theory for curves over finite fields without global class field input, Hayes's explicit class field theory for $\mathbb{F}_q(T)$, and the Galois action on Drinfeld--Heegner points in the maximal-order case. We then apply it to Zilber's existential closedness problem for $(\mathbb{C}_\infty,e_C)$. We prove that graph points of $e_C$ are Zariski dense on every irreducible variety of critical dimension whose input projection is dominant; we prove two tropical existence theorems, one under a finite test on recession fans and one for tropical complete intersections, together with analytic lifting at transverse points; and, assuming the Schanuel-type property of the Carlitz exponential conjectured by Denis, we prove strong exponential closedness for hypersurfaces over free input curves whose leading output form satisfies a transversality condition, for an arbitrary-dimensional class defined by a residual shell test, and genericity over $\overline{k}$ for every free variety of critical dimension whose input projection is a curve. Finally we prove that existential closedness for $e_C$ implies its dense form.  Version 1 (14 December 2026).

## Contents

| Folder | What | Licence |
|---|---|---|
| `paper/` | the posted LaTeX source and PDF, identical to the Zenodo record | CC BY 4.0 |
| `lean/` | the Lean 4 / Mathlib formalization, added as it compiles | Apache-2.0 |

## Formalization status

Honest status, updated as work lands. "Stated" means the statement compiles with `sorry`; "proved" means kernel-checked on the standard axioms; "audited" means the statement has passed an independent blind read-back and statement audit.

| Results in the paper | Stated in Lean | Proved | Audited |
|---|---|---|---|
| all numbered results | in progress | in progress | not yet |

The paper itself makes no claim of formalization; Version 1 is a preprint and has not been peer reviewed.

## Citation

Cite the paper by its DOI, 10.5281/zenodo.25217038. See `CITATION.cff`.

Copyright (c) 2026 Willamette Lab under Supercompensation.

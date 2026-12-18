# RH | NEXUS Research Programme

**Author: Fernando Zavala Zuloaga**

Research on the Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet L-functions, including a collective zero detector (DUG), an Alpöge-dependent conditional approach, independent arithmetic methods and Lean 4 verification objectives.

> **Research status:** This repository does not claim an unconditional proof of RH or GRH. The conditional zero-exclusion argument assumes the two external inputs A and B specified in the manuscript. No new Lean certification or independent peer review is claimed.

## Start here

| Document | Contents |
|---|---|
| [Research objectives](NEXUS/OBJECTIVES.md) | DUG, GRAM, RAM, PHASE and LATTICE goals |
| [Collective DUG detector](DUG/DETECTOR.md) | Orthogonality, residues, Mellin energy |
| [Conditional GRH argument](Alpoge/CONDITIONAL_GRH.md) | Explicit assumptions, Landau sign argument and all-modulus conclusion |
| [Independent deficit target](DUG/INDEPENDENT_DEFICIT.md) | Compact kernel and open arithmetic estimate |
| [Primary-source audit](audits/ALPOGE_SOURCE_AUDIT.md) | Input matching, corrections and Landau proof audit |
| [Mathematical audit register](audits/STATUS.md) | Status, adversarial controls and proof obligations |
| [Lean-Harness integration](Lean/README.md) | Formal verification workflow and [machine-readable obligations](Lean/obligations.json) |
| [References and provenance](references/README.md) | Internal sources, external leads and classical background |
| [Citation](CITATION.cff) | Author and citation metadata |

## Central mathematical mechanism

For every fixed modulus q≥1,

$$b_q(n)=\varphi(q)\Lambda(n)\mathbf{1}_{n\equiv1\pmod q}-1,$$

$$B_q(s)=-\sum_{\chi\bmod q}\frac{L'(s,\chi)}{L(s,\chi)}-\zeta(s).$$

In the open critical strip, the residue of B_q at a zero is the negative sum of its multiplicities over the characters modulo q. No cancellation between coincident zeros can hide a pole. The conditional branch derives zero exclusion using an imported one-sided arithmetic comparison and quadratic-twist selector. It then transfers zero-freeness to the DUG spectral energy bound.

The independent branch aims to prove a strict arithmetic power saving without assuming RH, GRH or the Alpöge inputs.

## Evidence levels

- **Classical derivation:** an analytic identity or consequence of standard results, with an argument in the notes. This is not a Lean certificate.
- **Conditional:** an implication from explicitly named hypotheses.
- **Open:** an unproved research objective.
- **Lean-certified:** reserved for a reproducibly checked theorem with audited dependencies. No results currently carry this designation in RH.

## Authorship and citation

Research author: **Fernando Zavala Zuloaga**. Cite the exact repository revision using [CITATION.cff](CITATION.cff). Imported results retain attribution to their original authors; the reference register distinguishes source-matched external statements from unverified proof dependencies and standard background.

No license has been selected.

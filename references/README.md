# Reference register

## Internal research provenance

- NEXUS: Research Objectives and a Conditional Route to the Generalized Riemann Hypothesis, Fernando Zavala Zuloaga, research manuscript, December 2026.
- DUG–ALPÖGE I, internal research note, sections 1–3 (arithmetic input, collective residues, detector transfer).
- DUG–ALPÖGE II, internal research note, sections 1–2 (compact one-sided deficit).
- NEXUS–DUG cumulative versions I–XLIII, internal research archive.

These internal notes motivate the statements in this repository; they are not independent published verification.

## External sources checked at statement level (17 December 2026)

- [Pinned readable edition](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207), [OneSidedBound.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean), eventually_primeRemainder_le_rpow.
- [Zeros/Criterion.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean), New.LFunction_ne_zero_of_primeRemainder_le and its invocation of exists_entireL_quadTwist_ne_zero.
- [Lean community repository](https://github.com/leanprover-community/riemann-hypothesis), confirming provenance of the readable edition and Alpöge's original announcement at https://alpo.ge/remark.pdf.
- [Michael Rubinstein's exposition and verification index](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/), including *An outline of the shortened proof of the Riemann Hypothesis*, v1.5.15, revised 11 December 2026, and reports of independent compiler/kernel checks.
- [Mathlib: character orthogonality](https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/DirichletCharacter/Orthogonality.html) and [von Mangoldt progression L-series](https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/LSeries/PrimesInAP.html).

See [the primary-source audit](../audits/ALPOGE_SOURCE_AUDIT.md) for what was and was not verified. A and B remain explicit conditional inputs in the NEXUS manuscript; the final upstream GRH declaration is not a premise. External proof-body dependency verification and independent NEXUS rebuild are still pending.

## Standard analytic background

- H. L. Montgomery and R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory*, Cambridge University Press, 2007 (Dirichlet L-functions, prime distribution and sign-based analytic arguments).

Any future source audit should record exact URLs, immutable revisions, theorem names, hypotheses and checked dependencies, distinguishing classical facts from new imported results.

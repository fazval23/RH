# Reference register

## Internal research provenance

- NEXUS: Research Objectives and a Conditional Route to the Generalized Riemann Hypothesis, Fernando Zavala Zuloaga, research manuscript, December 2026.
- DUG–ALPÖGE I, internal research note, sections 1–3 (arithmetic input, collective residues, detector transfer).
- DUG–ALPÖGE II, internal research note, sections 1–2 (compact one-sided deficit).
- NEXUS–DUG cumulative versions I–XLIII, internal research archive.

These internal notes motivate the statements in this repository; they are not independent published verification.

## External source leads requiring primary-source verification

As recorded in DUG–ALPÖGE I:

- Levent Alpöge, announcement dated 20 November 2026, https://alpo.ge/remark.pdf.
- Shortened Lean development attributed in the internal note to L. Sernau and collaborators, commit 72fead102f663d5c7a407964a13dc0cf9d977207. Reported paths: grh/src/New/Reduction/OneSidedBound.lean and Zeros/Criterion.lean; MainInequality.lean is a further dependency lead.
- Michael O. Rubinstein, *An outline of the shortened proof of the Riemann Hypothesis*, version 1.5.15, 11 December 2026, as cited by the internal note.

These bibliographic leads have not been independently checked for existence, exact contents, theorem statements or build status during initialization. A and B are conditional inputs regardless of their attribution; the final external GRH declaration is not used as a premise.

## Standard analytic background

- H. L. Montgomery and R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory*, Cambridge University Press, 2007 (Dirichlet L-functions, prime distribution and sign-based analytic arguments).

Any future source audit should record exact URLs, immutable revisions, theorem names, hypotheses and checked dependencies, distinguishing classical facts from new imported results.

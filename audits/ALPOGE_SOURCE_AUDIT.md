# Audit: Alpöge-dependent Dirichlet GRH transfer
**Research author:** Fernando Zavala Zuloaga  
**Audit date:** 17 December 2026

## Verdict

The English argument in [CONDITIONAL_GRH.md](../Alpoge/CONDITIONAL_GRH.md) is a conditional proof given A and B and the stated classical analytic results. Source inspection confirms the matching arithmetic input and twist-selector use. The Landau criterion itself occurs in the upstream development: NEXUS claims neither priority for it nor an independent unconditional proof of GRH. This is a manuscript-level audit, not a proof checking of the full external Lean dependency graph.

## Primary source cross-check

Pinned readable edition: [lsernau/grh-lean, 72fead102f663d5c7a407964a13dc0cf9d977207](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207).

| Obligation | Directly observed evidence | Disposition |
|---|---|---|
| EXT-A | [OneSidedBound.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean), declaration eventually_primeRemainder_le_rpow, including eventual real x and ε>0 | Statement matched; proof-body dependency audit pending |
| EXT-B | [Criterion.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean), invocation of exists_entireL_quadTwist_ne_zero with box height | Selector use and quantifiers matched; standalone selector proof not independently checked |
| Criterion | Same file, declaration New.LFunction_ne_zero_of_primeRemainder_le | Matches reduction via positivity on the real axis and collective zero multiplicities; not a new NEXUS invention |
| Extension | OneSidedBound.lean uses Q=18480q, intermediate frontier and character change of level | Matches the all-modulus argument |

The source uses (n/d), the Legendre character modulo the auxiliary prime d. The previous manuscript used (d/n). On the selected progression they agree by reciprocity (odd n≡1 mod 4, including zero character value when d divides n); outside the progression the weight is zero. The revised manuscript nevertheless uses (n/d) consistently for the twisted L-functions, eliminating a possible conductor mismatch. The conductor of this quadratic character is d, and coprimality with Q ensures every twist is nonprincipal.

## Analytic audit

1. **Quantifiers.** For a hypothetical zero ρ, choose α strictly between 1/2 and Re(ρ), then H=|Im(ρ)|. The selector is applied before the eventual bound to the now fixed auxiliary prime. There is no requirement that one prime work for all heights or that constants be conductor-uniform.
2. **Centering.** The fixed-conductor prime number theorem with an integrable error supplies the limiting constant; Abelian convergence and the Laurent expansion independently identify c=a₀−1/φ(Q).
3. **Mellin identity.** Interchange the series and integral only on Re(s)>1, using absolute convergence. The integral kernel is n^(−s)/(s(s−1)). The log and constant terms remove both principal coefficients at 1.
4. **Collective residues.** The logarithmic derivative of a meromorphic function has residue equal to its order. At an interior zero untwisted and twisted multiplicities enter with opposite signs in Φ. The selector is essential: no cancellation is possible on the selected box after all twisted orders vanish there.
5. **Landau.** Apply the nonnegative Mellin-transform theorem to g=x^(α−1)−R on its eventual positive tail. If its convergence abscissa exceeds α, the meromorphic formula implies a real simple pole, whose residue is positive by nonnegativity of the original integral. The selector excludes this sign on the real segment (α,1); at 1 the singularity is removable, and Re(s)>1 is already regular. Since the real axis is included even at H=0, exceptional real zeros are not excluded by hypothesis. Holomorphy then contradicts the nonzero residue at ρ.
6. **Induction and symmetry.** The extra local factors from enlarging the conductor do not vanish at positive real part. Since the modulus was arbitrary, apply the primitive functional equation to the conjugate character as necessary. This covers all nontrivial Dirichlet zeros, not zeros of general automorphic L-functions.
7. **Energy.** DUG's centered logarithmic-derivative series becomes holomorphic to the right of 1/2, and the Mellin contour gives the conditional upper bound. This is downstream of the zero exclusion; no independent spectral lower-bound closure follows.
8. **Hostile controls.** A bound only at isolated scales is insufficient for the Landau argument as stated. A selector only at the single complex point is insufficient to control real-axis poles. A sum with prime powers removed or a change to signed character weights requires a fresh residue audit. A one-sided upper bound cannot be squared to obtain an energy estimate.

## Remaining verification obligations

- Rebuild and audit the external readable proof or validate an independently checked proof artifact precisely matching the imported declarations.
- Formalize the local Laurent expansion of the actual logarithmic derivatives, the centered remainder and its Mellin transform, Landau's singularity theorem, the analytic contour shift, and the full character induction/functional equation chain.
- Keep the alternative independent arithmetic target IND-01 open.

External corroboration, not a NEXUS build: [Michael Rubinstein's exposition and verification index](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) reports independent checks of the original and shortened proofs. [Lean community repository](https://github.com/leanprover-community/riemann-hypothesis) confirms the provenance of the pinned readable edition. [Compact selector statement](https://nasqret.github.io/riemann-rev/writeup/browse/unit-127.html) provides a cross-check of the theorem's family quantifiers. These reports do not certify the new DUG formalization.

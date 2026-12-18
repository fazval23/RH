# DUG formalization receipt

**Research author:** Fernando Zavala Zuloaga.

Companion: [Lean-Harness](https://github.com/fazval23/Lean-Harness), private and accessible to authorized collaborators.

- Module: Project/DUG.lean, imported by Project.lean.
- Toolchain and Mathlib: v4.33.1 as pinned by the companion.
- Commit tested: bb37fa3118e736481ac83a11a63f566d5e35acf9.
- [GitHub Actions run 41](https://github.com/fazval23/Lean-Harness/actions/runs/50201594598).
- Run 41 reached Lean compilation and failed at centeredSeries_eq_logDeriv (simp made no progress). The other seven #print axioms outputs listed only the three allowed standard axioms; the failed declaration depended on sorryAx (Lean's error recovery), which was rejected by the allowlist. The module as a whole was not certified.
- Repair commit: ccdcff98684f1a9f87c06527f7df55ce576eba4b. [Run 42](https://github.com/fazval23/Lean-Harness/actions/runs/50202565557) completed with all eight declarations listing standard axioms only, and all eight executable allowlist checks passing. The whole build failed solely on an unused simp argument treated as an error. The suggested removal was applied without weakening warningAsError or the axiom gate.
- Second repair commit: cda2cad522dd7e5c39a600e2b0f2885943fa8311. [Run 43](https://github.com/fazval23/Lean-Harness/actions/runs/50203278400) is in progress. No successful project-level build has yet been observed.
- Source uses no sorry placeholders; its executable allowlist rejects all axioms except the standard three (propext, Classical.choice, Quot.sound). No external GRH theorem is imported.

| Declaration | Exact scope |
|---|---|
| DUG.character_orthogonality | Actual Mathlib Dirichlet character sum |
| DUG.centeredSeries_eq_logDeriv | Actual scaled von Mangoldt progression LSeries minus ζ equals the collective logarithmic derivative in Re(s)>1 |
| DUG.residue_nonpos | Nonpositivity of the sum of negative assigned multiplicities |
| DUG.residue_strict_neg | One positive assigned multiplicity gives strict negativity |
| DUG.residue_eq_zero_iff | Vanishing of the collective coefficient iff every assigned multiplicity vanishes |
| DUG.selected_mellin_residue_pos | Real-axis sign after twist orders vanish |
| DUG.centered_principal_coefficients | Elementary cancellation of centering coefficients |
| DUG.strict_energy_saving | Strict comparison of the two exponents, not the energy bound |

These declarations do not establish that the actual L-function Laurent residues equal the assigned multiplicities; that is a separate analytic obligation. Likewise the principal-coefficient algebra is not a theorem of removability. The complete Landau, Mellin, and GRH arguments are not formally certified in this module.

See [obligations](obligations.json) and [audit](../audits/ALPOGE_SOURCE_AUDIT.md).
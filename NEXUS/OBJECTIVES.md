# NEXUS Research Objectives and Formal Proof Register

**Author:** Fernando Zavala Zuloaga  
**Revision:** 17 December 2026

## 1. Central objective and scope

NEXUS investigates deterministic arithmetic correlations and quantitative cancellation capable of resolving problems about primes. RH is its Dirichlet L-function research repository. For each fixed positive modulus q, the ultimate independent objective is to rule out all nontrivial zeros ρ with Re(ρ)>1/2 without assuming RH, GRH or the Alpöge inputs; the functional equation then handles the reflected half of the critical strip. The scope includes ζ (q=1), all Dirichlet characters, every height, multiplicities, and possible exceptional real zeros. It does not include an asserted theorem for arbitrary automorphic L-functions.

Two logically separate programmes are maintained:

- **Conditional closure:** derive Dirichlet GRH from a specific one-sided arithmetic comparison and a quadratic-twist selection theorem. The English [conditional proof](../Alpoge/CONDITIONAL_GRH.md) is source-matched to the upstream published Landau criterion and [audited](../audits/ALPOGE_SOURCE_AUDIT.md).
- **Independent closure:** prove the relevant arithmetic power saving without importing either external input or the conclusion it is designed to establish. This remains open.

## 2. DUG: collective detection and arithmetic savings

The collective detector is based on

$$b_q(n)=\varphi(q)\Lambda(n)\mathbf1_{n\equiv1\pmod q}-1,$$

$$B_q(s)=-\sum_{\chi\bmod q}\frac{L'(s,\chi)}{L(s,\chi)}-\zeta(s).$$

The principal pole cancels at s=1. At an interior zero the analytic residue is the negative sum of the zero multiplicities. Establishing that identification analytically and bounding the actual spectral energy are separate tasks.

### DUG proof register

The companion module [Project/DUG.lean](https://github.com/fazval23/Lean-Harness/blob/main/Project/DUG.lean) uses Lean/Mathlib v4.33.1. The exact scope of submitted declarations is:

| Declaration | Mathematical objective | Evidence |
|---|---|---|
| DUG.character_orthogonality | Character orthogonality over ℂ, including nonunits | Run 42 passed axiom allowlist |
| DUG.centeredSeries_eq_logDeriv | Actual progression L-series identity on Re(s)>1 | Run 42 passed axiom allowlist |
| DUG.residue_nonpos | Negative finite multiplicity sum is nonpositive | Run 42 passed axiom allowlist |
| DUG.residue_strict_neg | One positive multiplicity forces strict negativity | Run 42 passed axiom allowlist |
| DUG.residue_eq_zero_iff | No cancellation: collective coefficient vanishes iff all multiplicities vanish | Run 42 passed axiom allowlist |
| DUG.selected_mellin_residue_pos | Real-axis sign of the selected Mellin coefficient | Run 42 passed axiom allowlist |
| DUG.centered_principal_coefficients | Double and simple coefficient cancellation, algebraic fragment | Run 42 passed axiom allowlist |
| DUG.strict_energy_saving | Strict exponent comparison for β>1/2 | Run 42 passed axiom allowlist |

**Verification qualification:** run 42 elaborated all eight declarations and the executable axiom gate passed for all eight, with only the three standard axioms. The build nevertheless failed because warnings are treated as errors and a simp argument was unused. The redundant argument was removed without weakening the controls; run 43 is pending. No successful full-project certificate is claimed. Consult the [live verification record](../Lean/VERIFICATION.md) for the subsequent result and exact commits.

### Actual Lean proofs submitted to the harness

The following is the mathematical portion of the companion module at repair commit cda2cad522dd7e5c39a600e2b0f2885943fa8311; it is reproduced here as a research proof snapshot. The companion's executable axiom allowlist and current build status are authoritative. These are not claims that the analytic continuation, contour shifts or GRH are completely formalized.

```lean
import Mathlib
import Lean.Util.CollectAxioms

set_option autoImplicit false
set_option warningAsError true

open scoped BigOperators
namespace DUG

/-- Exact finite character orthogonality, including the nonunit case. -/
theorem character_orthogonality (q : ℕ) [NeZero q] (a : ZMod q) :
    (∑ χ : DirichletCharacter ℂ q, χ a) =
      if a = 1 then (q.totient : ℂ) else 0 := by
  classical
  exact DirichletCharacter.sum_characters_eq ℂ a

/-- The centered progression series (the n=0 term of LSeries is ignored). -/
noncomputable def centeredSeries (q : ℕ) [NeZero q] (s : ℂ) : ℂ :=
  (q.totient : ℂ) *
    LSeries (fun n : ℕ => (ArithmeticFunction.vonMangoldt.residueClass (1 : ZMod q) n : ℂ)) s -
    riemannZeta s

/-- Actual Dirichlet L-functions, not an abstract collection of symbols. -/
theorem centeredSeries_eq_logDeriv (q : ℕ) [NeZero q] (s : ℂ) (hs : 1 < s.re) :
    centeredSeries q s =
      -(∑ χ : DirichletCharacter ℂ q, deriv χ.LFunction s / χ.LFunction s) -
      riemannZeta s := by
  classical
  unfold centeredSeries
  rw [ArithmeticFunction.vonMangoldt.LSeries_residueClass_eq (isUnit_one) hs]
  try simp only [map_one, inv_one, one_mul]
  have hq : 0 < q := Nat.pos_of_ne_zero (NeZero.ne q)
  have ht : (q.totient : ℂ) ≠ 0 := by
    exact_mod_cast (Nat.ne_of_gt (Nat.totient_pos.mpr hq))
  simp [ht]
  <;> field_simp [ht]
  <;> ring

/-- Sum of the Laurent coefficients, when each individual logarithmic
    derivative has residue given by its nonnegative zero multiplicity. -/
noncomputable def collectiveResidue {ι : Type*} [Fintype ι] (m : ι → ℕ) : ℝ :=
  -(∑ i, (m i : ℝ))

theorem residue_nonpos {ι : Type*} [Fintype ι] (m : ι → ℕ) :
    collectiveResidue m ≤ 0 := by
  unfold collectiveResidue
  have h : 0 ≤ ∑ i, (m i : ℝ) := Finset.sum_nonneg (fun i _ => Nat.cast_nonneg (m i))
  linarith

theorem residue_strict_neg {ι : Type*} [Fintype ι] (m : ι → ℕ)
    (i : ι) (hi : 0 < m i) : collectiveResidue m < 0 := by
  classical
  have h₁ : (m i : ℝ) ≤ ∑ j, (m j : ℝ) :=
    Finset.single_le_sum (fun j _ => Nat.cast_nonneg (m j)) (Finset.mem_univ i)
  have h₂ : (0 : ℝ) < (m i : ℝ) := by exact_mod_cast hi
  unfold collectiveResidue
  linarith

theorem residue_eq_zero_iff {ι : Type*} [Fintype ι] (m : ι → ℕ) :
    collectiveResidue m = 0 ↔ ∀ i, m i = 0 := by
  constructor
  · intro h i
    by_contra hn
    have hh := residue_strict_neg m i (Nat.pos_of_ne_zero hn)
    linarith
  · intro h
    simp [collectiveResidue, h]

/-- Real-axis sign of the untwisted Mellin residue, after a twist selector
    has eliminated every competing twisted multiplicity. -/
theorem selected_mellin_residue_pos (m : ℕ) (hm : 0 < m)
    (phi x : ℝ) (hp : 0 < phi) (hx : 0 < x) (hx1 : x < 1) :
    0 < (m : ℝ) / (phi * x * (1 - x)) := by positivity

/-- Cancellation of the double and simple principal coefficients at 1.
    This is algebra only, not the analytic Laurent expansion theorem. -/
theorem centered_principal_coefficients (k a : ℂ) :
    k - k = 0 ∧ (a - k) - (a - k) = 0 := by simp

/-- Exact arithmetic relation between an exterior zero's marginal energy
    and the exponent obtained by a smaller displacement. -/
theorem strict_energy_saving (β η : ℝ) (hβ : 1 / 2 < β)
    (hη : η = (β - 1 / 2) / 2) : 2 * η < 2 * β - 1 := by linarith

end DUG
```

### DUG-02: quantitative target

For a smooth compactly supported profile w, use

$$F_{q,P}(u)=\sum_n b_q(n)n^{-1/2}w(n/P)e^{-iu\log(n/P)},$$

$$\mathcal E_q(P)=\int_{-1}^1 |F_{q,P}(u)|^2\frac{du}{\pi\sqrt{1-u^2}}.$$

Against an exterior zero of real part β>1/2, the normalized marginal exponent is 2β−1. The comparison with η=(β−1/2)/2 has strictly positive gap

$$2\beta-1-2\eta=\beta-1/2>0.$$

Lean formalizes this real-number comparison, not the spectral lower-bound estimate or an unconditional upper bound for the energy. The latter require the actual arithmetic weights and interactions between zeros to be controlled. The conditional branch derives O(P^ε) only after zero-freeness.

An independent alternative is [the compact deficit target](../DUG/INDEPENDENT_DEFICIT.md):

$$\int_X^{2X}(D_q(x))_+\,dx\ll_{q,\epsilon}X^{1/2+\epsilon}.$$

This is an open arithmetic target. Do not prove it by assuming the zero-free statement equivalent to it.

## 3. DUG–ALPÖGE: conditional GRH transfer

Define Q=18480q and choose d prime with d≡Q/2−1 mod Q. The weighted remainder uses the Legendre character χ_d(n)=(n/d).

- **A:** the eventual one-sided estimate R_{d,Q}(x)≤x^(−1/2+ε) for every ε>0.
- **B:** for each α>1/2 and finite H, choose an admissible d so that the twisted family is zero-free in Re(s)≥α, |Im(s)|≤H.

Given A and B, Mellin transformation and Landau's sign theorem yield the exclusion of every off-line exterior zero, then induction and the functional equation give Dirichlet GRH. The selected real-pole coefficient is

$$r(x)=\frac{m_Q(x)}{\varphi(Q)x(1-x)}.$$

When 0<x<1 and m_Q(x)>0 this is positive, exactly the sign lemma encoded in DUG.selected_mellin_residue_pos. The substantive analytic steps (actual Laurent coefficients, Landau singularity, induction, functional equation) are not established by that lemma alone.

**Status:** conditional analytic argument, not independent closure. The upstream source already contains the one-sided Landau criterion; no exclusive priority is claimed. See [English proof](../Alpoge/CONDITIONAL_GRH.md) and [source audit](../audits/ALPOGE_SOURCE_AUDIT.md).

## 4. Independent research branches and next formal obligations

These objectives are mathematical research targets, not assertions of proved theorems.

| Branch | Quantitative research objective | Required formal evidence |
|---|---|---|
| GRAM | Use Gram matrices and off-diagonal cancellation to separate parity-sensitive contributions with a strict improvement over a marginal energy bound | Establish the precise Gram representation; prove positive semidefiniteness independently of arithmetic cancellation; then formalize a genuinely stronger off-diagonal estimate. A Gram identity alone does not break the sieve parity barrier. |
| RAM | Exploit modular correlations and cancellation between rows, including interactions between arithmetic structures in different moduli | Formalize the actual modular parametrization, complete finite-sum identities and uniform cancellation bound; show the gain survives summation and all discarded terms. |
| PHASE | Separate structured prime signals from oscillation or noise across scales | Formalize the phase statistic and its exact weighting, calibrate hostile sequences, and prove a uniform signed estimate with an explicit exponent. Finite experiments alone do not establish it. |
| LATTICE | Turn geometric bounds on angles, successive minima or slopes into arithmetic power savings | Define the precise lattice and arithmetical map; prove a quantitative geometric inequality and its transfer with controlled losses. A reversible change of representation is not itself a gain. |

No declarations from these four branches have been independently checked in the present DUG build. The absence of a certificate here does not rule out existing internal research notes; it prevents presenting such notes as verified theorems until their statements and actual proof artifacts are identified.

## 5. Roadmap and acceptance criteria

1. Complete the DUG module build and standard-axiom audit.
2. Formalize the local Laurent expansion of log derivatives of actual L-functions, proving that each coefficient is the corresponding multiplicity.
3. Formalize centering, analyticity at s=1, and the actual Mellin transform of the weighted remainder.
4. Formalize the Landau step, with explicit nonnegativity, convergence abscissa and real-residue sign; import A and B only with their precise quantifiers and provenance.
5. Formalize character induction, primitive functional-equation symmetry, and the full conditional Dirichlet GRH theorem.
6. Prove an independent arithmetic estimate with a strict power saving using the GRAM/RAM/PHASE/LATTICE programme, if successful; otherwise record exact obstructions. No RH, GRH, Alpöge, Elliott–Halberstam, Hardy–Littlewood or exclusion of exceptional zeros may be used in the independent branch.
7. Keep evidence for each declaration: commit, Lean version, compiler result, transitive axiom audit, and assumptions. Never equate an exponent comparison with an arithmetic estimate.

The [machine-readable obligation register](../Lean/obligations.json) tracks dependencies and the [verification record](../Lean/VERIFICATION.md) records build receipts. A successful Lean proof of a conditional implication does not discharge its hypotheses.


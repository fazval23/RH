# Conditional route to GRH via collective detection

**Author:** Fernando Zavala Zuloaga

This note reconstructs the analytic transfer described in DUG–ALPÖGE I. It does not import GRH as a premise. The two external inputs below are stated explicitly; the pinned published statements have now been checked against source code, but their proofs have not been independently rebuilt or exhaustively dependency-audited by NEXUS. This manuscript is a conditional exposition of the shared one-sided Landau criterion, not a claim of a distinct proof of GRH.

## External inputs

Fix q≥1, set Q=18480q, and choose an auxiliary prime d≡Q/2−1 (mod Q). This class is coprime to Q, with d≡7 (mod 8). Let χ_d(n) = (n/d) be the Legendre character modulo d, extended by zero on multiples of d. This is the convention of the published criterion. In the progression n≡1 (mod Q), quadratic reciprocity also identifies it with the earlier weight (d/n), since 4 divides Q. Use the Legendre character for the twists throughout. Put

$$\lambda_{d,Q}(n)=\mathbf1_{n\equiv1\pmod Q}\Lambda(n)(1-\chi_d(n)).$$

Define the centred remainder

$$R_{d,Q}(x)=\sum_{n\le x}\lambda_{d,Q}(n)(1/n-1/x)-\frac{\log x}{\varphi(Q)}-c_{d,Q},$$

where c is the limiting constant, obtained from the classical fixed-modulus prime number theorem with its integrable error term. More precisely, if S(t)=Σ_{n≤t} λ(n) and k=1/φ(Q), partial summation gives Σ_{n≤x} λ(n)(1/n−1/x)=∫₁ˣ S(t)t⁻²dt. The fixed-modulus PNT gives S(t)=kt+O(t exp(−c₁√log t)) for fixed Q,d, with constants allowed to depend on them (a possible fixed exceptional zero can be absorbed in this asymptotic). Hence the centered limit exists and equals ∫₁∞(S(t)−kt)t⁻²dt. Retain the full Λ weights, including prime powers and the term at the auxiliary prime if present.

**A (arithmetic comparison attributed to Alpöge).** For every admissible Q,d and every ε>0, eventually

$$R_{d,Q}(x)\le x^{-1/2+\epsilon}.$$

This is a one-sided bound, not an absolute-value bound. The pinned readable source, [OneSidedBound.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean), contains the declaration eventually_primeRemainder_le_rpow with these precise modulus, prime, congruence, and eventual-real-variable hypotheses.

**B (quadratic-twist selector).** For every admissible Q, every 1/2<α<1 and every finite H≥0, there is an admissible d for which none of the twists L(s,ψχ_d), ψ modulo Q, has a zero in Re(s)≥α, |Im(s)|≤H. This is an additional input, reported in DUG–ALPÖGE I as a consequence of quadratic-family zero density and primes in progressions. The selector is used explicitly in the pinned [Zeros/Criterion.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean), with the normalized entire L-function of each twist. Here each twist is nonprincipal because it is ramified at d, so normalization does not change the assertion. The selector proof is not reproduced here.

## Conditional theorem (ALP-01)

Assuming A and B, all nontrivial zeros of every Dirichlet L-function lie on Re(s)=1/2 (Dirichlet GRH).

### Transform and residues

In Re(s)>1, write A_{d,Q}(s)=Σ λ_{d,Q}(n)n^(−s). Orthogonality gives

$$A_{d,Q}(s)=\frac1{\varphi(Q)}\sum_{\psi\bmod Q}\left(-\frac{L'}{L}(s,\psi)+\frac{L'}{L}(s,\psi\chi_d)\right).$$

Since the integral of (1/n−1/x)x^(−s) over x≥n is n^(−s)/(s(s−1)), the Mellin transform of R is

$$\Phi(s)=\int_1^\infty R_{d,Q}(x)x^{-s}dx=\frac{A_{d,Q}(s)}{s(s-1)}-\frac1{\varphi(Q)(s-1)^2}-\frac{c_{d,Q}}{s-1}.$$

At 1 only the untwisted principal character contributes a pole (the quadratic twist is ramified at the auxiliary prime d, which does not divide Q, so no twisted character is principal). If A_{d,Q}=k/(s−1)+a₀+O(s−1), k=1/φ(Q), the limiting constant is c=a₀−k by the Abelian limit of the centred remainder: for H(x)=Σ_{n≤x} λ(n)(1/n−1/x)−k log x, we have H(x)→c, so lim_{σ↓1}(σ−1)∫₁∞H(x)x^(−σ)dx=c after splitting at a fixed large x. Expanding A_{d,Q}(s)/(s(s−1))−k/(s−1)² gives precisely a₀−k. Thus s=1 is removable. In the open critical strip,

$$\operatorname{Res}_{s=z}\Phi(s)=\frac{m_Q(z)-m_{d,Q}(z)}{\varphi(Q)z(1-z)},$$

where the second multiplicity counts the twists.

### Landau sign argument

Assume a zero ρ modulo Q with β=Re(ρ)>1/2. Choose 1/2<α<β and H=|Im(ρ)|. Select d by B and fix it. By A with ε=α−1/2, g(x)=x^(α−1)−R_{d,Q}(x)≥0 for x≥X₀. Its truncated Mellin transform is

$$G(s)=\int_{X_0}^\infty g(x)x^{-s}dx=\frac1{s-\alpha}-\Phi(s)+E(s),$$

where E(s)=(X₀^(α−s)−1)/(s−α)+∫₁^{X₀}R(x)x^(−s)dx is entire, with its apparent pole at α removable. The integral converges initially for Re(s)>1, by absolute convergence of the Dirichlet series and the integral identity.

If its real abscissa of convergence σ_c exceeded α, Landau's theorem for nonnegative Mellin transforms would force a real singularity there. The meromorphic continuation shows that this would be a simple pole. Its residue must be positive: a negative residue would make G(σ) negative as σ decreases to σ_c from the right. But if α<σ_c<1, B makes the twist multiplicity at σ_c zero, so the residue of G is nonpositive. There are no poles on [1,∞). Contradiction.

The abscissa is thus at most α (the case of convergence everywhere is harmless). Absolute convergence against a nonnegative g gives locally uniform holomorphy of G in Re(s)>α by domination on compact subsets. Consequently G, and therefore Φ, is holomorphic for Re(s)>α. At ρ, however, B gives m_{d,Q}(ρ)=0 and m_Q(ρ)>0. The residue of Φ is nonzero. This contradiction excludes every right-hand exterior zero modulo Q.

### From Q to all moduli and all nontrivial zeros

A character modulo q induces one modulo Q with

$$L(s,\widetilde\chi)=L(s,\chi)\prod_{p\mid Q,\ p\nmid q}(1-\chi(p)p^{-s}).$$

The local factors are nonvanishing for Re(s)>0. Since q was arbitrary, the exclusion holds for every conductor. Classical nonvanishing at Re(s)=1 and the Euler product for Re(s)>1 handle the outer boundary. Functional-equation symmetry for primitive characters excludes left-hand exterior zeros, and induction covers imprimitive nontrivial zeros. The proof permits H=0, hence also a hypothetical exceptional real zero. It includes ζ through q=1.

## DUG consequence

The conditional exclusion makes B_q in [DUG-01](../DUG/DETECTOR.md) holomorphic for Re(s)>1/2. Standard fixed-modulus logarithmic-derivative estimates away from the zeros give polynomial growth on the displaced contour, so DUG-02 yields energy O(P^ε) for every ε>0. This is a consequence of the exclusion and not a circular second argument.

## Provenance and limitation

The pinned sources linked above independently confirm the statement of A and the use of B. They also contain the one-sided criterion New.LFunction_ne_zero_of_primeRemainder_le and its Landau argument; the analytic reduction in this manuscript shares that mechanism. We do not claim priority for it. The final external GRH theorem is not used as a premise. The [source audit](../audits/ALPOGE_SOURCE_AUDIT.md) records precise scope, and [the reference register](../references/README.md) links external verification reports. No NEXUS rebuild of the external development or full proof certification has been performed.

**Status:** source-matched conditional analytic argument; full Lean formalization and external proof-body dependency audit remain pending. No claim of an unconditional or independent NEXUS proof of GRH.

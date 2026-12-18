# Conditional route to GRH via collective detection

**Author:** Fernando Zavala Zuloaga

This note reconstructs the analytic transfer described in DUG–ALPÖGE I. It does not import GRH as a premise. The two external inputs below are stated explicitly; their primary-source proofs and formal dependencies have not been independently certified in this repository.

## External inputs

Fix q≥1, set Q=18480q, and choose an auxiliary prime d≡Q/2−1 (mod Q). This class is coprime to Q, with d≡7 (mod 8). Let χ_d(n) be the quadratic Kronecker character (d/n), and put

$$\lambda_{d,Q}(n)=\mathbf1_{n\equiv1\pmod Q}\Lambda(n)(1-\chi_d(n)).$$

Define the centred remainder

$$R_{d,Q}(x)=\sum_{n\le x}\lambda_{d,Q}(n)(1/n-1/x)-\frac{\log x}{\varphi(Q)}-c_{d,Q},$$

where c is the limiting constant, obtained from the classical fixed-modulus prime number theorem. Retain the full Λ weights, including prime powers.

**A (arithmetic comparison attributed to Alpöge).** For every admissible Q,d and every ε>0, eventually

$$R_{d,Q}(x)\le x^{-1/2+\epsilon}.$$

This is a one-sided bound, not an absolute-value bound.

**B (quadratic-twist selector).** For every admissible Q, every 1/2<α<1 and every finite H≥0, there is an admissible d for which none of the twists L(s,ψχ_d), ψ modulo Q, has a zero in Re(s)≥α, |Im(s)|≤H. This is an additional input, reported in DUG–ALPÖGE I as a consequence of quadratic-family zero density and primes in progressions. Its proof is not reproduced here.

## Conditional theorem (ALP-01)

Assuming A and B, all nontrivial zeros of every Dirichlet L-function lie on Re(s)=1/2 (Dirichlet GRH).

### Transform and residues

In Re(s)>1, write A_{d,Q}(s)=Σ λ_{d,Q}(n)n^(−s). Orthogonality gives

$$A_{d,Q}(s)=\frac1{\varphi(Q)}\sum_{\psi\bmod Q}\left(-\frac{L'}{L}(s,\psi)+\frac{L'}{L}(s,\psi\chi_d)\right).$$

Since the integral of (1/n−1/x)x^(−s) over x≥n is n^(−s)/(s(s−1)), the Mellin transform of R is

$$\Phi(s)=\int_1^\infty R_{d,Q}(x)x^{-s}dx=\frac{A_{d,Q}(s)}{s(s-1)}-\frac1{\varphi(Q)(s-1)^2}-\frac{c_{d,Q}}{s-1}.$$

At 1 only the untwisted principal character contributes a pole (the quadratic twist is ramified at the auxiliary prime d, which does not divide Q, so no twisted character is principal). If A_{d,Q}=k/(s−1)+a₀+O(s−1), k=1/φ(Q), the limiting constant is c=a₀−k by the Abelian limit of the centred remainder. Thus s=1 is removable. In the open critical strip,

$$\operatorname{Res}_{s=z}\Phi(s)=\frac{m_Q(z)-m_{d,Q}(z)}{\varphi(Q)z(1-z)},$$

where the second multiplicity counts the twists.

### Landau sign argument

Assume a zero ρ modulo Q with β=Re(ρ)>1/2. Choose 1/2<α<β and H=|Im(ρ)|. Select d by B and fix it. By A with ε=α−1/2, g(x)=x^(α−1)−R_{d,Q}(x)≥0 for x≥X₀. Its truncated Mellin transform is

$$G(s)=\int_{X_0}^\infty g(x)x^{-s}dx=\frac1{s-\alpha}-\Phi(s)+E(s),$$

where E is entire (the terms from bounded intervals are entire after removing the apparent pole at α). The integral converges initially for Re(s)>1, by absolute convergence of the Dirichlet series and the integral identity.

If its real abscissa of convergence σ_c exceeded α, Landau's theorem for nonnegative Mellin transforms would force a real singularity there. The meromorphic continuation shows that this would be a simple pole. Its residue must be positive: a negative residue would make G(σ) negative as σ decreases to σ_c from the right. But if α<σ_c<1, B makes the twist multiplicity at σ_c zero, so the residue of G is nonpositive. There are no poles on [1,∞). Contradiction.

Consequently G, and therefore Φ, is holomorphic for Re(s)>α. At ρ, however, B gives m_{d,Q}(ρ)=0 and m_Q(ρ)>0. The residue of Φ is nonzero. This contradiction excludes every right-hand exterior zero modulo Q.

### From Q to all moduli and all nontrivial zeros

A character modulo q induces one modulo Q with

$$L(s,\widetilde\chi)=L(s,\chi)\prod_{p\mid Q,\ p\nmid q}(1-\chi(p)p^{-s}).$$

The local factors are nonvanishing for Re(s)>0. Since q was arbitrary, the exclusion holds for every conductor. Classical nonvanishing at Re(s)=1 and the Euler product for Re(s)>1 handle the outer boundary. Functional-equation symmetry for primitive characters excludes left-hand exterior zeros, and induction covers imprimitive nontrivial zeros. The proof permits H=0, hence also a hypothetical exceptional real zero. It includes ζ through q=1.

## DUG consequence

The conditional exclusion makes B_q in [DUG-01](../DUG/DETECTOR.md) holomorphic for Re(s)>1/2. Standard fixed-modulus logarithmic-derivative estimates away from the zeros give polynomial growth on the displaced contour, so DUG-02 yields energy O(P^ε) for every ε>0. This is a consequence of the exclusion and not a circular second argument.

## Provenance and limitation

The internal DUG–ALPÖGE I note attributes A to a shortened Lean development at commit 72fead102f663d5c7a407964a13dc0cf9d977207, mentioning OneSidedBound.lean and eventually_primeRemainder_le_rpow; it identifies Zeros/Criterion.lean for B. These are traceability leads from that note, not independently verified citations or build evidence here. See [reference register](../references/README.md).

**Status:** conditional analytic argument, pending independent source audit and Lean formalization. No claim of unconditional GRH.

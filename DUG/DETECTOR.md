# DUG: collective zero detector

**Author:** Fernando Zavala Zuloaga

## DUG-01 — Character orthogonality and collective residues

Fix an integer q ≥ 1. Write Λ for the von Mangoldt function and φ for Euler's totient. Define

$$b_q(n)=\varphi(q)\Lambda(n)\mathbf{1}_{n\equiv1\pmod q}-1.$$

For Re(s)>1, absolute convergence and character orthogonality give

$$B_q(s)=\sum_{n\ge1}b_q(n)n^{-s}=-\sum_{\chi\bmod q}\frac{L'(s,\chi)}{L(s,\chi)}-\zeta(s).$$

At s=1 the principal character contributes residue +1 and the subtraction of ζ contributes −1. The remaining characters are nonzero there by classical nonvanishing. In the open critical strip, at a zero ρ,

$$\operatorname{Res}_{s=\rho} B_q(s)=-m_q(\rho),\qquad m_q(\rho)=\sum_{\chi\bmod q}\operatorname{ord}_{\rho}L(s,\chi).$$

All contributing multiplicities have the same sign. Coincident zeros cannot cancel. This detects poles collectively, not individual character labels. The identity includes imprimitive characters and q=1; the extra Euler factors have no zeros for Re(s)>0.

**Status:** classical analytic derivation recorded here. Companion Lean-Harness now contains actual Dirichlet-character and centered-series declarations plus the finite residue-sign calculus. The analytic bridge from L-function zero order to Laurent coefficient and removability at 1 is not formalized. See [verification record](../Lean/VERIFICATION.md) for build and axiom status.

## DUG-02 — Spectral energy

Let w be smooth with compact support in (1/2,2). For P≥2 and |u|≤1 set

$$F_{q,P}(u)=\sum_{n\ge1}\frac{b_q(n)}{\sqrt n}w(n/P)e^{-iu\log(n/P)},$$

$$\mathcal E_q(P)=\int_{-1}^{1}|F_{q,P}(u)|^2\frac{du}{\pi\sqrt{1-u^2}}.$$

The arcsine measure has total mass one. The historical DUG-X energy scale associated with a hypothetical zero of real part β>1/2 is P^(2β−1); a lower-bound argument must control interactions among all contributing zeros, not simply square one residue.

If B_q is holomorphic in Re(s)>1/2 with the standard polynomial growth on fixed vertical strips bounded away from 1/2, put f_u(x)=x^(−1/2−iu)w(x). Mellin inversion gives

$$F_{q,P}(u)=\frac{P^{-1/2}}{2\pi i}\int_{(2)} B_q(s)P^s\widehat f_u(s)\,ds.$$

Rapid Mellin decay is uniform for |u|≤1. Shifting to Re(s)=1/2+η yields F=O(P^η) and therefore

$$\mathcal E_q(P)\ll_{q,w,\epsilon}P^\epsilon\quad(\epsilon>0).$$

This holds for all scales under the stated holomorphy and growth hypotheses. Choosing ε<2β−1 would give a strict saving relative to the marginal exponent. In the Alpöge branch the zero exclusion is proved first; the energy bound is a consequence, **not a second independent proof**. An independent arithmetic estimate and the corresponding rigorous spectral lower bound remain separate obligations.

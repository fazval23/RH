# Compact deficit and independent arithmetic target

**Author:** Fernando Zavala Zuloaga

Following DUG–ALPÖGE II, define a compact continuous nonnegative kernel k on [1,4] by

- k(y)=1−1/y for 1≤y≤2;
- k(y)=2/y−1/2 for 2<y≤4;
- k(y)=0 otherwise.

Set D_q(x)=−x^(−1) Σ b_q(n) k(n/x). Its Mellin transform in Re(s)>1 is −K(s)B_q(s), where

$$K(s)=\int_1^4 k(y)y^{s-1}dy=\frac{(1-2^{s-1})(2^s-1)}{s(1-s)}.$$

The apparent singularities at 0 and 1 are removable, K has no zeros in the open critical strip, and K is positive on the real interval (0,1).

## IND-01 — Open bound

For every fixed q, 1/2≤b<1, and each ε>0, the sufficient target is

$$\int_X^{2X}(D_q(x))_+\,dx\ll_{q,b,\epsilon} X^{b+\epsilon}\qquad(X\ge2).$$

At b=1/2 this implies Dirichlet GRH when established for every q. Here is the analytic sufficiency argument: the dyadic bound implies convergence of the positive-part Mellin integral on Re(s)>b. The negative-part transform is the positive-part transform plus K(s)B_q(s) and an entire bounded-interval correction. If its abscissa exceeded b, Landau's theorem would force a real pole with positive residue. At a real zero in (b,1), K(s)B_q(s) has negative residue, and the point 1 is removable. This is impossible. Hence K(s)B_q(s), and therefore B_q(s) in the strip, has no poles in Re(s)>b.

Conversely, fixed-modulus zero-freeness in Re(s)>b gives the familiar prime number theorem error O(x^(b+ε)) via standard explicit-formula estimates; partial summation with the compact Lipschitz kernel gives D_q(x)=O(x^(b−1+ε)). This explains why the target is essentially equivalent to the zero-free frontier. The reverse estimate requires a full analytic justification if used formally.

**Research status:** the arithmetic inequality at b=1/2 is open within NEXUS. Equivalence is not a new arithmetic saving. No RH/GRH assumption is permitted in a proposed independent proof.

The earlier NEXUS–DUG dispersion programme also targets savings below the unnormalized marginal scale N^(2β). Keep the different normalizations distinct.

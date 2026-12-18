# Mathematical audit register

| ID | Statement | Mathematical status | Lean status |
|---|---|---|---|
| DUG-01 | Orthogonality, pole cancellation, collective residue | Classical derivation in detector note | Run 42 passed axiom gate for orthogonality, centered L-series and finite residue calculus; strict build pending, analytic residue bridge open |
| DUG-02 | Mellin energy estimate under holomorphy and growth | Conditional analytic lemma | Exponent comparison passed axiom gate in run 42; contour estimate not formalized |
| EXT-A | One-sided arithmetic comparison | External input; pinned statement matched | Not certified here |
| EXT-B | Quadratic-twist selection | External input; selector invocation and quantifiers matched | Not certified here |
| ALP-01 | A + B imply Dirichlet GRH | Conditional analytic argument, audited against upstream shared criterion | Not fully formalized |
| IND-01 | Independent dyadic positive-deficit bound at b=1/2 | Open arithmetic target | Not certified here |

## Hostile controls

- Coincident zeros of multiple characters: residues add with the same sign in B_q.
- Principal pole: explicitly cancel at s=1; do not count the pole as a zero.
- Real exceptional zeros: use H=0 in B; no assumption of their absence.
- Arbitrarily high or low imaginary part: the box depends on a hypothetical zero, with a fixed d after selection.
- Imprimitive characters: remove finite Euler factors, nonzero for Re(s)>0.
- Near-critical zeros: no fixed positive distance from the critical line is assumed.
- One-sided estimates: never square A to claim a two-sided energy bound.
- All scales: an eventual pointwise bound is stronger than an isolated favourable sequence.
- Contour shift: justify zero-freeness and growth before shifting; do not use the energy consequence to establish its own premise.
- Formal verification: a theorem declaration, successful syntax check, finite experiment or build containing sorry is insufficient.

## Change protocol

Every claimed advance must state its exact quantifiers, imported dependencies, proof location, possible counterexamples and revision. A formal status change additionally requires a reproducible build and axiom/dependency audit. See [the source audit](ALPOGE_SOURCE_AUDIT.md) and [the Lean receipt](../Lean/VERIFICATION.md). No claim has been independently peer reviewed; certification requires an actual successful build and dependency evidence.

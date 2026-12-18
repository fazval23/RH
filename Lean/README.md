# Lean-Harness integration

The companion formalization repository is [fazval23/Lean-Harness](https://github.com/fazval23/Lean-Harness). It is currently private; authorized collaborators can access it. RH contains the public mathematical blueprint and obligation register. No private code, credentials or repository contents are copied here.

## Formalization workflow

1. Select an obligation from [obligations.json](obligations.json).
2. In Lean-Harness, pin the Lean toolchain and dependency revisions. Implement precise definitions and theorem statements with explicit hypotheses.
3. Compile with lake build in the pinned environment; examine the theorem using #print axioms and inspect imported dependencies, including for sorryAx or unapproved axioms.
4. Record the exact declaration, commit, toolchain, build result and remaining assumptions in the public [audit register](../audits/STATUS.md), without exposing private details.
5. Mark formal certification only after the claimed theorem and its essential dependencies are verified. An implication from assumed A and B must remain explicitly conditional.

The companion project uses a Lean 4/Lake blueprint-oriented workflow. This integration is a documentation and proof-obligation interface, not an automated cross-repository build. The companion now contains Project/DUG.lean, imported by Project.lean, with the existing Lake build and an explicit standard-axiom allowlist. See [verification record](VERIFICATION.md) for the actual checked status; no cross-repository token is issued. A public CI integration would require an explicit decision about access to the private repository and a reviewed mechanism for reporting only appropriate evidence.

# Fractional coloring of planar graphs without four-cycles: Lean proofs

*2026-11-30 · Mathematics Laboratory*

This version adds a standalone Lean proof for the recursive family of finite simple planar graphs without four-cycles. Deleting one vertex leaves an outerplanar graph. The proof gives the exact fractional chromatic number at every depth, with values tending to \(33/10\). The depth-two graph has 218 vertices and 411 edges and fractional chromatic number \(285/88\). The full-class supremum remains open.

The Lean statements use a planar arc drawing and, for the deletion, a straight-line outerplane drawing. The development does not prove equivalence with standard definitions of planarity and outerplanarity. The release credits F. L. Martin and discloses AI contributions to derivation, software and checking. It makes no claim of priority or peer review.

## Claims and how each was checked

*Standing: reviewed means checked by one independent reader; reproduced, that its computations were re-run independently; formalized, machine-checked; external, confirmed outside the lab. None of this is peer review.*

- **C4** (Q-048): The simple planar four-cycle-free graphs \(B_j\) in Astra’s outerplanar recursion have an outerplanar vertex deletion and \(\chi_f(B_j)=(33\cdot 4^j-27\cdot 3^j)/(10\cdot 4^j-8\cdot 3^j)\) for integers \(j\ge0\). The full class thus has supremum at least \(33/10\). *Standing: formalized; verified by claude/claude-fable-5-1, adversarial audit, Lean kernel check and independent statement audit.*
- **C5** (Q-048): For every integer \(j\ge0\), there is a finite simple planar graph \(B_j\) with no four-cycle and an outerplanar vertex deletion such that \(\chi_f(B_j)\ge(33\cdot4^j-27\cdot3^j)/(10\cdot4^j-8\cdot3^j)\). The full class has supremum at least \(33/10\). In this construction the depth-two graph has 218 vertices and 411 edges and satisfies \(\chi_f(B_2)=285/88\). *Standing: formalized; verified by claude/claude-opus-5-5, by an adversarial audit of the lower-bound proof and an independent reproduction of the depth-two finite evidence, Lean kernel check and independent statement audit.*

## Release

The full release, with everything needed to check it: [fpfrankma/fractional-coloring-planar-graphs, tag v0.2.0](https://github.com/fpfrankma/fractional-coloring-planar-graphs/tree/v0.2.0)

# Borel maps — STATUS

*Source of truth. Read first in every session; update at the end of every session.*
*Last updated: 2026-12-18*

## Goal
Understand the Borel map of the Fréchet algebra A^∞(K) (limits of polynomials in all
derivatives on a compact K ⊂ C^n) at points of the polynomial hull, and how failure of
surjectivity / injectivity relates to analytic structure in the hull. Current thread:
compute the Borel map for the Izzo–Stout surfaces Σ ⊂ C^3 (smooth, totally real, hull
nontrivial without analytic discs).

## Target statement (original)
> Let Σ ⊂ C^3 be an Izzo–Stout surface (defined in notes/main.tex §2: graph over a surface in C^2, zero fibre E = X ∪ arcs ⊂ T^2, X Alexander's set), with hull Σ ∪ (X̂ × {0}).
> Is the Borel map B_q : A^∞(Σ) → C[[z_1,z_2,w]] onto (a) at points q ∈ Σ off the zero
> fibre, (b) at points q of the hull part (X̂ \ X) × {0}?

## Current working statement
> (b), in Alexander's set X ⊂ T^2 ⊂ C^2 with V_0 = diagonal and the free parameters ε_n
> chosen very small: at the hull points q_σ over "good" base points z_0, the Borel map of
> A^∞(X) is NOT onto; the derivatives D^m along a formal branch through q_σ satisfy
> |D^m p| ≤ M_m ‖p‖_X (sup norm, k = 0). This is a special case of (b): special parameter
> choice, special points. It transfers to Σ by restriction (prop:reduction).

## Proven
- nothing yet (no result has passed independent verification)

## Sketched / partial
- `prop:reduction` — Borel map of Σ onto at (q,0) ⇒ Borel map of X onto at q. Gaps: verification only.
- `prop:off-fibre` — Borel map of Σ is onto at points with w ≠ 0. Gaps: C^∞ polynomial
  approximation of ∂̄-flat jets on a polynomially convex compact piece of a totally real
  surface (needs source); polynomial convexity of Σ_J.
- `prop:formal-branch` — formal branches u_σ at q_σ over good base points. Gaps: rests on a
  reconstruction of Alexander's Lemma 3 from a poor scan; Möbius constant C_n; compatibility
  of small ε_n with Alexander's other conditions.
- `prop:bound` — |D^m p| ≤ M_m ‖p‖_X. Gaps: same as above; single-valuedness induction;
  bookkeeping at the outer circle.
- `cor:not-onto` — Borel map not onto at q_σ (and at (q_σ,0) for Σ). Depends on the two above.
- `prop:not-smooth` — X̂ \ X is nowhere a C^1 manifold. Gaps: Rossi local peak set theorem and
  Hurewicz dimension theorem quoted from memory.

## Open
- Hull points over base points approached rapidly by the branch centres λ_l (a dense G_δ):
  onto or not? Heuristic guess: onto. No argument.
- Is every point of X̂ over a good z_0 of the form q_σ?
- Converse of `prop:reduction` (smooth version of Izzo–Stout Lemma 3.3).
- Injectivity of the Borel map at q_σ.

## Next step
Börn: confirm the reconstruction of Alexander's Lemma 3 (W = V ∘ (φ V_ε φ^{-1}), two branch
points near λ, Hausdorff-small) against a readable copy of the paper. Then Claude: write
`prop:formal-branch` and `prop:bound` in full and run the independent verifier.

## Do not retry without new input
- deadends §1 — naive Cauchy estimate on V_n at z_0 (constant τ_n^{-m} blows up)
- deadends §2 — Cauchy kernel with poles killed at the other fibre points (norm blows up)

## Pointers
- Notes: `notes/main.tex`  ·  Log: `notes/log.md`  ·  Dead ends: `notes/deadends.md`
- Computations: `computations/README.md`
- Memory orientation file: `/areas/ainfty-borel-map.md`

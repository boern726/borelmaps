# Borel maps — STATUS

*Source of truth. Read first in every session; update at the end of every session.*
*Last updated: 2026-12-21*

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

## Second target (Börn, 2026-12-21) — the injective case
> Conjecture: for subanalytic compact K, the hull has complex structure through q ∈ K iff
> B_q is not onto. Special case posed: if B_q is injective, then K̂ contains an open
> neighbourhood of q.
> As posed this is FALSE for n ≥ 2 (ex:disc: K = closed disc × {0} ⊂ C^2). Working statement
> for n ≥ 2: B_q injective ⇒ the germ of K̂ at q is complex analytic of positive dimension.
> For n = 1 the posed statement is prop:planar (sketch).

## Current working statement
> (b), in Alexander's set X ⊂ T^2 ⊂ C^2 with V_0 = diagonal and the free parameters ε_n
> chosen very small: at the hull points q_σ over "good" base points z_0, the Borel map of
> A^∞(X) is NOT onto; the derivatives D^m along a formal branch through q_σ satisfy
> |D^m p| ≤ M_m ‖p‖_X (sup norm, k = 0). This is a special case of (b): special parameter
> choice, special points. It transfers to Σ by restriction (prop:reduction).

## Proven
*(All four items below re-derive known results: see CordaroEtAl2024, Corollary 1 and
Theorem 5. Kept as working versions.)*
- `prop:max-flat` — if H ∈ A^∞(K), |h_0| ≤ 1 on K, h_0(q) = 1, h_0 ≢ 1 on K, then there is a
  nonzero F ∈ A^∞(K) flat at q (any compact K, any n) (verified 2026-12-21)
- `cor:max-const` — B_q injective ⇒ every H ∈ A^∞(K) whose modulus is maximal at q is
  constant on K; same for Re p, p a polynomial (verified 2026-12-21)
- `cor:convex` — B_q injective ⇒ the real affine span of K is a complex affine subspace and
  q is in the relative interior of conv K (verified 2026-12-21)
- `ex:disc` — K = closed disc × {0} ⊂ C^2, q = 0: B_q injective, int K̂ = ∅ (verified 2026-12-21)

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

- `prop:planar` — planar subanalytic L with connected complement, a ∈ ∂L: zero-free flat
  element at a; hence the injective conjecture for n = 1. Gaps: curve selection, Łojasiewicz,
  argument-oscillation estimate, ∂̄ approximation not written out. Presumably in Börn's JFA paper.
- `prop:projection` — K subanalytic, B_q injective ⇒ p(q) ∈ int of the hull of p(K) for every
  polynomial p nonconstant on K. Depends on prop:planar.

## Open
- Injective case, n ≥ 2: given that the germ of K̂ at q is not complex analytic, produce
  H ∈ A^∞(K), nonconstant on K, with |h_0| maximal at q (smooth peak-type problem). This is
  where subanalyticity must enter. No idea yet beyond prop:projection.
- Hull points over base points approached rapidly by the branch centres λ_l (a dense G_δ):
  onto or not? Heuristic guess: onto. No argument.
- Is every point of X̂ over a good z_0 of the form q_σ?
- Converse of `prop:reduction` (smooth version of Izzo–Stout Lemma 3.3).
- Injectivity of the Borel map at q_σ.

## Next step
Börn: (1) fix the local (germ) formulation of the injectivity conjecture to work on; (2) confirm the reconstruction of Alexander's Lemma 3 against a readable copy;
(3) supply references for his papers on A^∞(K). Then Claude: write prop:planar in full, or
attack the peak-type existence problem in a first test case (K a real-analytic totally
real surface with boundary, q on it).

## Do not retry without new input
- deadends §1 — naive Cauchy estimate on V_n at z_0 (constant τ_n^{-m} blows up)
- deadends §2 — Cauchy kernel with poles killed at the other fibre points (norm blows up)

## Pointers
- Notes: `notes/main.tex`  ·  Log: `notes/log.md`  ·  Dead ends: `notes/deadends.md`
- Computations: `computations/README.md`
- Memory orientation file: `/areas/ainfty-borel-map.md`

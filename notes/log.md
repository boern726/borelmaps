# Session log — Borel maps

Newest entry at the top. One entry per session that did mathematics.

Outcome vocabulary: **proved / partial / failed / exploratory / computation / literature**

---

## 2026-12-21 — injective case: flat elements from maximum points; posed statement false for n ≥ 2
**Outcome:** partial
**Did:**
- Börn posed: subanalytic K, B_q injective ⇒ K̂ contains an open neighbourhood of q.
- Found that this fails for n ≥ 2: K = closed disc × {0} ⊂ C^2 (`ex:disc`). Working
  statement for n ≥ 2: germ of K̂ at q complex analytic of positive dimension.
- Proved `prop:max-flat`: an element of A^∞(K) whose modulus is maximal at q and which is
  not constant on K yields a nonzero element flat at q (compose with exp(−(1−ζ)^{-1/2})).
  Consequences `cor:max-const`, `cor:convex`.
- Sketched the planar case (`prop:planar`) and the reduction to one-variable projections
  (`prop:projection`).
- Noted that injectivity is a global condition (closed disc ∪ segment, sketch only).
**Result:** `prop:max-flat`, `cor:max-const`, `cor:convex`, `ex:disc` proved. The injective
conjecture for n ≥ 2 is reduced to a smooth peak-type existence problem, which is open.
**Verification:** one independent verifier run (fresh agent, statement + proof + allowed
results only) on `prop:max-flat`, `cor:max-const`, `cor:convex`, `ex:disc`. Verdict for each:
PASS-WITH-NOTES, first failing step "none", confidence high. Notes (all NOTE level):
(i) prop:max-flat Step 3 should say that the extension of F_α to K̂ is given by the formula;
(ii) "complete" should read "closed under limits in the seminorms"; (iii) the reason for
p_ν(K̂) ⊂ D(0,ρ) should be stated; (iv) cor:max-const: make the contrapositive use explicit;
(v) cor:convex (b): spell out the passage from an affine functional on S to a real-linear
functional on C^n; (vi) ex:disc: name Weierstrass' theorem and shorten the last step.
All six were incorporated as clarifying sentences after the run; no second run was made on
the edited text. No second model was used.
**Open:** the peak-type existence problem; which conclusion Börn intends for n ≥ 2.
**References touched:** added CordaroEtAl2020, DellaSalaEtAl2020, CordaroEtAl2024 (records
fetched). Candidates added: curve selection lemma, Łojasiewicz inequality, subanalyticity
of images and complementary components.
**Addendum (same day, after Börn's reply):** the peak-function arguments are already in
Cordaro–Della Sala–Lamel; `cor:max-const` ≈ Corollary 1 and `prop:projection` ≈ Theorem 5 of
CordaroEtAl2024. Today's "proved" items are therefore re-derivations, not new results.
Börn: the right injectivity statement is local (local hull, germs of A^∞); obstacle is the
topology of the germ space (projective and injective limits mixed, no compactness).

## 2026-12-18 — project seeded; hull of the Izzo–Stout examples is not smooth
**Outcome:** partial
**Did:**
- Seeded the repo from the template and wrote up the chat session of 2026-12-17/18.
- Answered: is the hull in the Izzo–Stout examples smooth? No.
- Börn: Σ was not defined on p. 1 of the notes. Added a definition (§2.2, properties
  (Σ1)–(Σ4)) after re-reading Izzo–Stout Theorems 1.1, 1.2, Cor. 3.2, Lemma 3.3, Lemma 6.1.
- Correction found while doing so: the graphing function is complex-valued with range in
  R ∪ iR, so w is NOT real on Σ (as assumed on 2026-12-17). `prop:off-fibre` now uses
  cut-offs in w^2, which is real. Also: the zero fibre is E = X ∪ arcs, not X; statements
  adjusted (`prop:reduction`, `cor:not-onto`).
**Result:** `prop:not-smooth` (sketch): X̂ \ X is nowhere a C^1 manifold of any dimension;
Σ is C^∞ and totally real but not subanalytic (`rem:not-subanalytic`).
**Verification:** none (sketch only)
**Open:** see STATUS.md. Next: Börn checks the reconstruction of Alexander's Lemma 3.
**References touched:** added Alexander1998, IzzoStout2015, IzzoEtAl2016, HarzEtAl2012;
candidates added (Eidelheit, Rossi, Hurewicz, C^∞ approximation on totally real sets,
Harz–Shcherbina–Tomassini defining functions, Börn's own papers on A^∞).

## 2026-12-17 — Borel map for the Izzo–Stout surfaces: not onto at good hull points (sketch)
**Outcome:** partial
**Did:**
- Literature: Wermer type sets with smooth boundary (Harz–Shcherbina–Tomassini) vs. smooth
  manifolds with discless hulls (Izzo–Samuelsson Kalm–Wold, Izzo–Stout). Börn means the latter.
- Read the structure of Izzo–Stout (arXiv:1505.03939) via a fetched copy: Σ̂ = Σ ∪ (Ê × {0}),
  E from Alexander's subset of the torus, Σ totally real, Lemma 3.3 for P(Γ_f).
- Off the zero fibre: reduction to a polynomially convex totally real piece via cut-offs
  χ(w); surjectivity modulo an approximation theorem (`prop:off-fibre`).
- Hull part: trivial reduction to Alexander's set X ⊂ T^2 (`prop:reduction`).
- Reconstructed Alexander's inductive step as V_n = V_{n-1} ∘ Φ_n with Φ_n a two-valued
  near-identity correspondence with two branch points near λ_n.
- Formal branches at hull points over good base points (`prop:formal-branch`).
- Bound |D^m p| ≤ M_m ‖p‖_X via Cauchy's formula on the disc minus small holes; key point:
  both branch points of Φ_n lie in one small hole, so there is no monodromy outside the
  holes (`prop:bound`). Consequence: Borel map not onto there (`cor:not-onto`).
**Result:** all of the above as sketches in main.tex. Nothing verified.
**Verification:** none (sketch only)
**Open:** hull points over rapidly approached base points; whether all hull points over a
good z_0 are q_σ; converse reduction; injectivity.
**References touched:** fetched arXiv:1006.1059 (abs), arXiv:1505.03939 (abs + PDF),
arXiv:1401.2249 (PDF header) and its Math. Ann. record, Alexander's paper (Numdam record +
PDF, OCR poor).

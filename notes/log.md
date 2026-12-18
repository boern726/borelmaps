# Session log — Borel maps

Newest entry at the top. One entry per session that did mathematics.

Outcome vocabulary: **proved / partial / failed / exploratory / computation / literature**

---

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

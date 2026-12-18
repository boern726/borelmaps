# Dead ends — Borel maps

Every failed approach gets an entry *in the session it failed*. The point is
the obstruction: a future reader (human or Claude) should be able to see in
thirty seconds why not to retry this without new input.

---

## §2  Cauchy kernel on V_n with the poles at the other fibre points removed   (2026-12-17)
**Goal:** `prop:bound` — bound D^m p at q_σ by a norm of p on X.
**Approach:** Use a kernel g(w)/(z − z_0)^{m+1} on V_n, with g a polynomial in w equal to 1
at the fibre point q_n and vanishing (to order m+1) at the other 2^n − 1 points of the fibre
over z_0, so that only q_n contributes.
**Where it fails:** sup_{V_n} |g| is of the size of a product over the other fibre points of
(diameter / gap)^{m+1}. The fibre converges to a perfect totally disconnected set, so
infinitely many fibre points lie at every small distance from q and the product is
unbounded in n.
**What would rescue it:** nothing needed — the kernel 1/(ζ − z_0)^{m+1} in the base variable
works once one notices that each branch u_n^σ is single-valued on the disc minus small
holes (see `prop:bound`).
**Salvage:** the fibre-averaged functionals p ↦ ∂_z^m ∫ p dμ_z are sup-norm bounded; not
used so far.

## §1  Naive Cauchy estimate on V_n at z_0   (2026-12-17)
**Goal:** `prop:bound`.
**Approach:** u_n^σ is analytic on Δ(z_0, ρ_n); apply Cauchy's estimate on that disc to
p(z, u_n^σ(z)).
**Where it fails:** ρ_n → 0 because the branch centres λ_l accumulate at every point, so the
constant m! ρ_n^{-m} is unbounded in n.
**What would rescue it:** replace the disc by the full disc minus the holes H_l and use
that the holes are much smaller than their distance to z_0 (done in `prop:bound`).
**Salvage:** the local Cauchy estimate does give convergence of the jets of u_n^σ at z_0
(`prop:formal-branch`), because there it is applied to the small differences u_n − u_{n-1}.

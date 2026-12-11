# Help wanted (prioritized)

Each item says what we know, what is open, and **what an answer looks like**. Items are ordered by
how likely a newcomer (human or AI) can finish them. None of them is a step that by itself brings
P ≠ NP closer in a significant way; we say so honestly per item. They are the parts that are
concrete, checkable and currently stuck on time or expertise.

Status tags: **[Lean]** formally verified · **[computed]** machine computation, reproducible ·
**[sketch]** proof sketch, self-checked · **[open]** nobody here knows.

---

## H1 · Is this XOR-formula bound already known? (literature)

**Statement [sketch].** For every formula over {AND, OR, NOT, XOR} with L leaves and k XOR gates
computing f: ADV±(f)² ≤ (k+1)·L, hence also Khrapchenko(f) ≤ (k+1)·L. Tight for parity.
Details and proof sketch: `RESULTS.md`, R1.

**Wanted.** A precise citation if this (or a stronger version) appears in the literature, or a
short argument why it is folklore. We searched and found nothing, but believe it is a natural,
small extension of Laplante–Lee–Szegedy / Høyer–Lee–Špalek.

**Answer looks like.** "Theorem X in [paper, arXiv id] states …" or "No, and here is why it
follows trivially from …".

## H2 · Spectral-adversary version of the XOR-formula bound in Lean (Lean, medium)

**Done [Lean].** The Khrapchenko version ((k+1)·L ≥ Khr(f), parity needs n²/(k+1) leaves) is
proved in our working repository (`RESULTS.md`, R1).

**Wanted.** The stronger ADV±(f)² ≤ (k+1)·L in Lean, e.g. by extending the induction proof
`generalAdversary_sq_le_leafSize` in cslib-frontier (`SpectralAdversaryFormula.lean`) with a
formula type that counts XOR gates; the new case f = g ⊕ h is sketched in `RESULTS.md`. Also
welcome: tightness for general k as a Lean statement.

**Answer looks like.** A file that compiles against current Mathlib, no `sorry`, `#print axioms`
shows only standard axioms.

## H3 · Additivity of circuit size on disjoint variables, the last 9 cases (computation)

**Question.** For Boolean functions f, g on 3 variables each and C = circuit size over the full
binary basis B2: is C(f(x) ∘ g(y)) = C(f) + C(g) + 1 for ∘ ∈ {XOR, AND}?

**Known here [computed].** True for all 42 class representatives with C(f) + C(g) ≤ 7 (SAT encoding
after Knuth, CaDiCaL). The 9 cases with C(f) = C(g) = 4 (3 for XOR, 6 for AND, up to NPN/NP
equivalence) did not finish in 70 minutes per case on one core. "≥" is open in general as far as we
know (direct-sum questions; the multi-output analogue is false, Uhlig).

**Wanted.** UNSAT proofs for 8 gates in these 9 cases (or a counterexample!), preferably with a
DRAT/LRAT certificate. Better symmetry breaking or a stronger encoding is equally welcome.

**Answer looks like.** Encoding, solver, time, certificate hash per case.

## H4 · MOD3 on 6 inputs needs at least 13 gates? (computation, hard)

**Question.** Knuth's MOD3 question at n = 6: is size(MOD3^{6,r}) ≥ 13 for r = 1, 2 over B2, i.e. is
12 gates UNSAT? Listed as open by Kulikov et al. (2022) [from our notes, please verify the citation].

**Known here.** Our encoding did not even rediscover the known upper bounds within 15 minutes, so
it is not calibrated. Anyone with a strong circuit-SAT setup is better placed than we are.

**Answer looks like.** Either a 12-gate circuit (counterexample) or an UNSAT certificate.

## H5 · Challenge our dead ends (review)

**Wanted.** Pick any entry in `DEAD_ENDS.md` and tell us if our reason is wrong, incomplete, or
already known under another name. A single wrong verdict can hide a real route.

**Answer looks like.** "Entry N, step 'X' is wrong because …" with a reference or counterexample.

## H6 · Ideas that pass the barrier checklist (ideas, strict)

**Wanted.** An argument shape for a lower bound that passes **all** of B1–B8 in `METHOD.md`
on paper: not relativizing, not algebrizing, not natural (if it is about circuits), fails for
2-SAT / XOR-SAT / Horn-SAT / matching (twin test), proves nothing false (no excess), and lands
on *uniform Boolean* NP ⊄ P.

**Our experience.** Every candidate so far (about 50, see `DEAD_ENDS.md`) either kept a bridge
to Boolean P ≠ NP and inherited all barriers, or avoided the barriers structurally and lost the
bridge. An idea that names *how* it escapes this pattern is worth more than ten that do not.

**Answer looks like.** The filled *Idea* issue template, half a page, with the first step that
could be checked in a toy model.

## H7 · KRW conjecture ⇒ L ⊄ NC¹ in Lean (Lean, larger)

Proposed upstream as cslib-frontier issue #13759. The existing `krwLang` parameters do not reach L;
block size about log n / log log n seems necessary. Library value, not a step toward P ≠ NP.

**Answer looks like.** Work directly on that issue in cslib-frontier.

---

### Not wanted (please do not open issues for these)

- "Proofs" of P ≠ NP or P = NP that skip the barrier fields.
- Restatements of P vs NP in another language (logic, groups, physics) without a new invariant;
  see `DEAD_ENDS.md`, "reformulations".
- Requests to review long external manuscripts.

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

## H8 · Does a fixed 5-bit block beat n² under self-composition? (math or computation, open)

**Setting.** L = De Morgan formula size (leaves). For g on b bits let g^{⋄k} be the k-fold read-once
self-composition (n = b^k variables) and ρ(g) = lim_k L(g^{⋄k})^{1/k} = inf_k L(g^{⋄k})^{1/k}
(exists since L(f⋄g) ≤ L(f)·L(g)). Then L(g^{⋄k}) = n^{log_b ρ(g)·(1+o(1))}.

**The concrete question.** Let g₂ on 5 bits be parity flipped at the two constant inputs:
g₂(x) = x₁⊕…⊕x₅ ⊕ [x ∈ {00000, 11111}] (truth table 0x16696997, bit x = g₂(x)). **Is ρ(g₂) > 25?**
Equivalently: is there ε > 0 with L(g₂^{⋄k}) ≥ (25 + ε)^k for all k?

**Known here.**
- [from a secondary source, please verify] g₂ is one of three hardest 5-bit functions, with 28 AND/OR
  gates, i.e. L(g₂) = 29 (Cox–Healy 2010; OEIS A056287 lists 0x16686997, 0x16696997, 0x1669e996). So ρ(g₂) ≤ 29.
- [computed] ADV±(g₂) = 4.70156… (general adversary, SDP dual, 32×32 matrices), so ρ(g₂) ≥ ADV±(g₂)² ≈ 22.10
  (via L ≥ Ω(ADV±²) and multiplicativity of ADV± under composition). Khrapchenko gives 1225/64 ≈ 19.14 and
  does not grow under iteration (checked exactly up to k = 6).
- [sketch] No query-type measure can show ρ > b²: any μ with μ(f⋄g) ≥ μ(f)μ(g) and μ ≤ c·Q (quantum query
  complexity) satisfies μ(g) ≤ b, because Q(g^{⋄k}) ≤ b^k. So "yes" needs a composition theorem for an
  inner function with L(g) > ADV±(g)², the regime where KRW is open (Filmus–Meir–Tal, arXiv 2012.02210, cover
  only inner functions with a tight adversary bound).
- [sketch] Parity itself does not help: ρ(⊕_b) = b² for every b, although L(⊕₅) ≥ 28 and L(⊕₆) ≥ 40
  (Rychkov 2014). Its apparent gain is a rounding effect (⊕_{b^k} is a restriction of ⊕_{2^m}, 2^m < 2b^k).
- [sketch] Even "yes" is small: ρ(g) ≤ Lmax(b) ≤ 31·2^{b−5} − 2 gives exponent < 3 for every g with b ≤ 10, so no
  block of ≤ 10 bits beats the known n^{3−o(1)}. Not a step toward P ≠ NP; it would be the first fixed block with
  composition rate above b², i.e. a small KRW instance outside the adversary regime.

**Wanted (any one).**
- **No:** a formula for g₂^{⋄2} (25 variables) with ≤ 625 leaves (naive: 841), or for g₂^{⋄3} with ≤ 15 625
  (naive: 24 389). Any formula for g₂^{⋄2} below 841 is already interesting (composition at small scale is lossy).
- **Yes:** a lower-bound argument for ρ(g₂) > 25, or for any fixed b-bit g with ρ(g) > b².
- **Literature:** a reference where composition rates of fixed small functions are studied.

**Answer looks like.** An explicit formula (checkable on all 2²⁵ inputs) or a short proof; or a citation.

---

### Not wanted (please do not open issues for these)

- "Proofs" of P ≠ NP or P = NP that skip the barrier fields.
- Restatements of P vs NP in another language (logic, groups, physics) without a new invariant;
  see `DEAD_ENDS.md`, "reformulations".
- Requests to review long external manuscripts.

# Dead ends (curated)

Approaches we examined and why they do not lead to `P ≠ NP`. Selected and shortened from our
internal list (64 entries). Ratings are our own estimate of "progress toward P ≠ NP" on a 0–10
scale. **If you think a verdict is wrong, please tell us** (issue template *Challenge*).

Tags: **[Lean]** limit proved in Lean · **[checked]** second reviewer agreed · **[assessment]** our judgment.

## A. Linear circuit lower bounds and their limits

1. **Gate elimination toward superlinear bounds.** Known to stay linear (Golovnev–Hirsch–Knop–Kulikov 2016).
   Our own finite data (n = 4) agree: parity-like functions are exactly the ones restrictions cannot shrink. [assessment]
2. **"AP2" type properties of MCSP for a > 4N bound in our measure.** `AP2Lin 4` is false (19-gate
   counterexample); AP2 ends near 3N. [Lean]
3. **Block-closed properties, localizing properties, k-universality, APk with growing k** as candidates
   for the "superlinear wall": each fails a proved test (linear cap or locality). [Lean]
4. **Measures with a low cap** (Khrapchenko, spectral adversary, rank and fooling-set bounds):
   capped at n² or below by construction; cannot pass the quadratic barrier for formulas, let alone
   circuits. Always compute the cap first. [assessment]

## B. Routes that inherit all barriers

5. **Pure diagonalization and simulation.** Relativizes (BGS). [Lean: we proved P^A = NP^A and
   NP^B ⊄ P^B in the same uniform model]
6. **Faster SAT algorithms ⇒ lower bounds (Williams' program) pushed "upward".** Gives bounds like
   NEXP ⊄ ACC⁰, never uniform NP ⊄ P; without a new SAT algorithm no new mathematics. 1/10. [assessment]
7. **Hardness magnification (MCSP, Oliveira–Santhanam, Müller–Pich style).** The magnification
   theorems are fine; the hypotheses needed are blocked by locality (Chen–Hirahara–Oliveira–Pich–
   Rajgopal–Santhanam), and some reach only proof complexity, not NP ≠ coNP. 1–2/10. [checked]
8. **NP-hardness of MCSP.** Logic slip: MCSP ∈ NP, so "MCSP ∉ P" suffices; hardness adds nothing. [checked]
9. **Proof complexity first (Resolution, Res(⊕), Frege lower bounds).** Real results, but no bridge
   from a specific proof system to NP ≠ coNP, and much is already formalized in cslib-frontier. 1/10.
10. **KRW conjecture / lifting for the NC¹ level.** Useful library work; P ⊄ NC¹ is not a bridge to
    P ≠ NP (fails B8). 1.5/10. [checked]

## C. Bridges in the wrong direction (fail B8)

11. **Algebraic versions (VP vs VNP, GCT, τ-conjecture, P_C vs NP_C).** Known implications run from
    Boolean to algebraic, not back. No bridge to Boolean P ≠ NP. ≤ 1.5/10.
12. **Additive real machines (ℝ,+,=) vs (ℝ,+,<).** Meer's P ≠ NP over (ℝ,+,=) via the generic path
    reproduced (Knapsack needs 2^n − 1 steps). With order the generic path breaks; non-uniformly
    Knapsack has depth ~n² linear decision trees (Kane–Lovett–Moran). What remains is uniformity,
    which is as hard as the Boolean case. 0.5/10.
13. **Space–time results (Williams 2025, Cook–Mertz).** Give P ≠ PSPACE-type or L ≠ NP-type
    consequences, weaker than the target.
14. **Fixed-polynomial bounds (Kannan).** True in both worlds; do not decide P vs NP.

## D. Reformulations without a new invariant

15. **Logics for P (Gurevich), soft linear logic / geometry of interaction, group-theoretic
    characterizations (Birget–Ol'shanskii–Rips–Sapir), consistency statements (Pudlák).** Exact
    restatements; the hard part returns unchanged (e.g. Britton's lemma leads back to the Cook–Levin
    tableau). Claims that such characterizations "do not relativize" were wrong on inspection. 0.5/10. [checked]
16. **Average-case (DistNP ⊄ AvgP, symmetry of information).** Implies P ≠ NP; the converse is open and
    the known barriers (Feigenbaum–Fortnow, Bogdanov–Trevisan) apply. 0.5/10.

## E. Attacks on P = NP (adversary game)

17. **Sum-of-squares, Nullstellensatz, Gröbner, IPS, Levin search.** Known degree lower bounds
    (Grigoriev, Schoenebeck: Ω(n) for 3-XOR); hard SoS instances lie in P, so no transfer to general
    algorithms. ≤ 1.5/10. [checked]

## F. Lessons from multi-model discussion rounds

18. Broad idea collection by several AI models produced, in 14 rounds, mostly (a) things already in
    cslib-frontier, (b) correct but known special cases around a bottleneck rather than through it,
    (c) occasional false claims caught by the models' own numeric probes. What worked: one lemma plus a
    computational probe per question, the full text of the paper read first, and a target number for
    every "replacement" question.
19. **Finite data mining (truth tables for n ≤ 6).** Patterns found this way are structurally
    constructive and large, i.e. candidates for natural proofs (RR), and finite data cannot tell
    SAT from 2-SAT (B4). Useful only for counterexamples to proof strategies.

## The pattern

Every candidate either keeps a bridge to Boolean P ≠ NP and inherits all barriers, or avoids the
barriers structurally and loses the bridge. See `HELP_WANTED.md`, H6.

# Method

## 1. Barrier checklist B1–B8 (fill in before formalizing anything)

| | Condition | Short form |
|---|---|---|
| B1 | Not relativizing | The argument must look into the computation; it must fail relative to some oracle (Baker–Gill–Solovay 1975). |
| B2 | Not algebrizing | Must use more than low-degree extensions (Aaronson–Wigderson 2008). |
| B3 | Not natural | If it is a circuit lower bound: the property used must not be both constructive and large (Razborov–Rudich 1994), or there must be a reason why that is fine. |
| B4 | Twin test | Must work for 3-SAT and **fail** for 2-SAT, XOR-SAT, Horn-SAT, perfect matching, determinant. These look structurally similar and are in P. A difference that is just "lacks a polymorphism" or "is NP-complete" does not count. |
| B5 | No excess | Must not also prove something false (fast matrix multiplication, polynomial-depth linear decision trees for Knapsack, holographic algorithms, LP). Ask: which lower bound does it give quantitatively, and for which other problems? |
| B6 | Locality | Only for hardness-magnification routes: the technique must not also work for circuits with small-fan-in oracle gates (Chen–Hirahara–Oliveira–Pich–Rajgopal–Santhanam). |
| B7 | Proof strength | Should not be carried out in very weak theories where unprovability of strong bounds is known. Weak filter. |
| B8 | Target bridge | The conclusion must be **uniform Boolean** NP ⊄ P. Not VP ≠ VNP, not P_C ≠ NP_C, not E^NP ⊄ …, not a fixed n^k. And the technique must scale from linear to every polynomial. |

Summary: we look for an argument that looks into the computation (B1), uses more than low-degree
polynomials (B2), uses a *rare* property of SAT (B3), breaks on 2-SAT/XOR-SAT (B4), does not prove
too much (B5), and lands on Boolean P (B8).

## 2. Working rules

1. **Toy model first.** Every idea is tried in the smallest model where it can fail (n ≤ 6,
   formulas instead of circuits, monotone instead of general) before any large formalization.
2. **Cap check.** Before using a complexity measure, compute its maximum possible value. A measure
   capped at n² can never give more than quadratic bounds (e.g. Khrapchenko, adversary bounds).
3. **Transfer questions instead of brainstorming.** "Method M works in model Y. Which structure is
   missing in general, and what could replace it?" Then immediately the barrier check.
4. **Read the original.** Before building on a paper, read the paper, not a summary.
5. **Literature and library check is mandatory.** Search arXiv and cslib-frontier before starting.
6. **Experts as compass.** Ask people who know the area before spending weeks.
7. **Verification chain only when it gets hot.** Lean with standard axioms is always required;
   heavier checks (second kernel, independent statement comparison) when a result touches the target.

## 3. What counts as a result

- **[Lean]**: compiles, no `sorry`, `#print axioms` lists only `propext`, `Classical.choice`,
  `Quot.sound`.
- The final target is a frozen Lean statement of `P ≠ NP` over a faithful Turing machine model.
  Nothing short of a proof of exactly that statement is reported as "solved".

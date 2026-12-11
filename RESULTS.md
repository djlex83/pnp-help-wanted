# Small results

Small, honest results. None of them is a step toward P ≠ NP in a strong sense; each says why.

## R1 · Khrapchenko / spectral adversary bound for formulas with k XOR gates  [Lean for Khrapchenko, sketch for ADV±]

**Statement.** Let F be a formula over {AND, OR, NOT, XOR} with L leaves and k XOR gates computing
f. Then ADV±(f)² ≤ (k+1)·L. In particular Khr(f) ≤ (k+1)·L (Khrapchenko measure).

**Tightness.** Parity on n = (k+1)·2^j variables: k+1 blocks, each a De Morgan formula of size
(n/(k+1))², combined by k XOR gates. Total size n²/(k+1), and Khr = n².

**Proof sketch.** Induction over the formula as in the known proof of ADV² ≤ L
(Laplante–Lee–Szegedy; Høyer–Lee–Špalek for ADV±). New case f = g ⊕ h: for every pair (x, y) with
f(x) ≠ f(y), exactly one of g, h changes. So Γ = Γ_g + Γ_h, where Γ_g consists of two blocks on
disjoint row and column sets (f⁻¹(0)∩g⁻¹(a) × f⁻¹(1)∩g⁻¹(1−a)); hence Γ_g is admissible for g,
and Γ_g∘D_i is a block sum of submatrices of Γ∘D_i (norm does not grow). With α = k_g+1,
β = k_h+1 and Cauchy–Schwarz:
‖Γ‖² ≤ (‖Γ_g‖ + ‖Γ_h‖)² ≤ (α+β)(‖Γ_g‖²/α + ‖Γ_h‖²/β) ≤ (k_f+1)·Σ_leaves.

**Checks.** Exhaustive at n = 3: max Khr/L_k equals k+1 for k = 0, 1, 2 [computed].
No hit in cslib-frontier or in our literature search (see `HELP_WANTED.md`, H1).

**Why it is not a step to P ≠ NP.** The measure is capped at n² (ADV(f) ≤ n), so the bound is at
most quadratic; the measure is natural in the sense of Razborov–Rudich.

**Lean status.** The Khrapchenko version is proved in Lean 4 in our working repository
(`haupt`: for all A ⊆ f⁻¹(0), B ⊆ f⁻¹(1), edges(A,B)² ≤ (k+1)·L·|A|·|B|; corollary `paritaet`:
parity needs n²/(k+1) leaves with k XOR gates; about 430 lines, Mathlib only). The file will be
published here after its CI axiom check. Open: the ADV± version and tightness for general k
(`HELP_WANTED.md`, H2).

## R2 · Additivity for small circuits  [computed]

C(f(x) ∘ g(y)) = C(f) + C(g) + 1 over B2 for ∘ ∈ {XOR, AND} and all pairs of 3-variable
functions with C(f) + C(g) ≤ 7 (42 nontrivial class pairs). SAT encoding after Knuth, CaDiCaL,
3–158 s per case. Open: 9 cases with C(f) = C(g) = 4 (`HELP_WANTED.md`, H3).

## R3 · Restriction profile of all 4-variable functions  [computed]

For every 4-variable function f with full support (64 594 functions), every variable x_i and
every constant c with f|x_i=c non-constant: C(f|x_i=c) + 2 ≤ C(f) in the gate measure of our Lean
model. No violation in all 513 264 cases (data, not a proof). Over B2: exactly 26 functions
(parity-like, C = 3) cannot be shrunk by more than one gate by any single restriction, while all
2 720 hardest functions (C = 7) lose at least 4 gates under some restriction. Known in principle
(parity defeats gate elimination), here counted completely.

## R4 · Machine-checked limits of linear methods  [Lean, in the private working repository]

In our own circuit measure, several natural routes from linear to superlinear lower bounds for
MCSP are proved closed in Lean (e.g. a property "AP2" ends near 3N; `AP2Lin 4` is false, witnessed
by a 19-gate circuit). The statements are listed in the public registry:
<https://millennium-lean-verified.aged-surf-1e49.workers.dev>. They show which roads are closed,
not that P ≠ NP is unprovable.

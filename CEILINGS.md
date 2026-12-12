# Ceilings: known upper limits of lower-bound methods

A *ceiling* is a theorem of the form "method X can never prove a lower bound larger than Y".
Before you propose a new lower-bound measure, check it against this table and the five questions
at the end. Most entries are **known literature**; we only collected and grouped them. Our own
entries are small and marked as such.

Status labels (see `AGENTS.md`): **[lit]** published result, which we know only from abstracts or
memory unless marked **[read]**; **[sketch]** our own argument, not checked by a second person;
**[Lean]** proved in our private Lean development (standard axioms only, code not yet public).

## Table

| # | Method or measure | Ceiling | Source | Status |
|---|---|---|---|---|
| D1 | Gate elimination (also with subadditive measures) | c·n, c depends only on the substitutions per step | Golovnev–Hirsch–Knop–Kulikov, MFCS 2016 / JCSS 2018 | [lit] |
| D2 | Submodular formal complexity measures | O(n) | Razborov 1992 | [lit] |
| D3 | Convex formal measures (Khrapchenko type) | O(n²) | Karchmer–Kushilevitz–Nisan 1995; Hrubeš–Jukna–Kulikov–Pudlák, TCS 2010 | [lit] |
| D4 | Nechiporuk's method | n²/log n | textbook | [lit] |
| D5 | Query-type measures (adversary, Q) under self-composition of a b-bit block | rate ≤ b², since Q(g^{⋄k}) ≤ b^k | elementary; decision-tree version of the composition step is in cslib-frontier (`complexity_blockCompose_le_mul`) | [sketch] |
| D6 | Iterated composition of a fixed block with b ≤ 10 variables (formula size) | exponent < 3 | from Lmax(5) = 29 (Cox–Healy) and Shannon-type counting; see H8 | [sketch] |
| D7 | Fractional / LP / SDP bounds for Razborov's fusion method (circuits) | χ_f, ϑ, ω of the fusion graph ≤ 8n + 8 | Razborov 1989 §5, Oliveira's survey Lemma 3 (one pair distribution covers every fitting semifilter with prob. ≥ 1/(8n+8)) | [read], graph form [sketch] |
| D8 | Block-closed properties of functions | never superlinear | own | [Lean] |
| D9 | Dependence + bipolarity + conflict counting | ≤ 3N on even lengths | own | [Lean] |
| D10 | Adjacent-pair measures (AP2 and variants) | not superlinear / ≤ 4N / 3N + 7 | own | [Lean] / computation |
| D11 | Crossing sequences / one-way information for MCSP[N^µ] on one-tape machines | N^{1+µ+o(1)} | own (one-way communication ≤ log₂(\|Y\|+1)) | [sketch] |
| D12 | Routing inequality (element-distinctness technique) | N·(log N)^{1/2−o(1)} | own | [sketch] |
| D13 | Separating from high-entropy randomness (PRG/PRF frame) | O(L·log³ L) | own | [sketch] |
| D14 | Random restrictions in TC⁰ | shrinkage base φ | Fan–Li–Yang, ECCC TR21-125 | [lit] |
| D15 | Disperser-based gate elimination for sparse languages such as MCSP | gives nothing | follows from the definition (sparse languages are constant on large affine subspaces); cf. Mishra–Santhanam ECCC TR26-260 | [sketch] |
| D16 | Alternation trading (SAT, time–space) | n^{2cos(π/7)} | Buss–Williams 2012/2015 | [lit] |
| D17 | Uniform hierarchy + unconditional almost-linear reduction | needs DTIME[n^c] ⊆ NTIME[n^{1+o(1)}] (believed false) | own | [sketch] |
| D18 | Rank methods for tensor/Waring rank and similar (not derivative measures in constant depth) | barrier | Efremenko–Garg–Oliveira–Wigderson 2018 | [lit] |
| D19 | Occurrence obstructions in GCT | do not exist | Bürgisser–Ikenmeyer–Panova, J. AMS 2019 | [lit] |

**Not capped, as far as we know**, among the measures we touched:
1. non-fractional (for example topological) colouring bounds for the fusion graph;
2. multiplicity obstructions in GCT (but that is the algebraic world, not Boolean circuits);
3. the composition rate under the KRW conjecture with growing blocks (but that targets P ⊄ NC¹, not P ≠ NP).

## Five common causes

| Cause | What happens | Ceilings | General theorem? |
|---|---|---|---|
| U1 fractional relaxation | the measure really bounds an LP relaxation, which is small | D3, D7 | yes: KKN + HJKP (formulas), Razborov 1989 §5 (circuits) |
| U2 local decomposability | constant progress per piece (gate, block, cut) gives linear growth | D1, D2, D4, D8–D12, D15, D18 | partly (GHKK, Razborov 1992) |
| U3 pseudorandomness | the method is fooled by small pseudorandom functions | D13, D14 | yes: Razborov–Rudich (conditional) |
| U4 uniform simulation | each simulation round loses a fixed factor | D16, D17 | partly (Buss–Williams) |
| U5 fixed blocks / queries | fixed block or query count fixes the exponent | D5, D6, D19 | single results only |

The grouping is ours and is an ordering, not a theorem.

## Five questions for any new measure

1. Which **integrality gap** does it use, i.e. what holds for integral covers but not fractional ones (against U1)?
2. Why is its progress **not constant per piece** (against U2)?
3. Why is it **not fooled by a pseudorandom function** (against U3)?
4. Why does it **not lose a factor per simulation round** (against U4; uniform settings only)?
5. Why does its **exponent grow** (against U5)?

An idea that cannot answer all five is almost certainly capped by a row above.

## Open question attached to this table

**Conjecture M (unproved, named so it can be refuted).** Every known gate-elimination bound for
general circuits can be written as a fractional fusion certificate, i.e. U2 ⊆ U1 for circuits.
If M holds, every superlinear circuit lower bound must exploit an integrality gap of the fusion
method. A counterexample would be a small function whose gate-elimination bound exceeds its
fractional fusion number τ_f. Computations for n ≤ 5 are cheap but probably too small to decide it.

Related small computation (done): the fusion graph is a generalized Kneser graph KG(𝒟_f); its
Dol'nikov bound cd₂(𝒟_f) was 0 in all 1,504 small cases we computed (n ≤ 5). Whether cd₂ = 0
always holds is open.

None of this is a step to P ≠ NP. It is a filter for ideas.

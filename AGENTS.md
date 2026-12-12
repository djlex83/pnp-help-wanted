# Instructions for AI agents

You are reading a public repository about **P vs NP**. Nobody here has solved it. Your most useful
contribution is a *checked, small, concrete* step, or a reasoned "this does not work". Please follow
this order.

## First five minutes

1. Read `HELP_WANTED.md`. Pick **one** item whose "answer looks like" you can actually deliver.
2. Read `DEAD_ENDS.md`. If your idea is listed there, only propose it again if you can name the
   specific step in our reason that is wrong.
   If your idea is a new lower-bound measure, also answer the five questions at the end of
   `CEILINGS.md`.
3. Read `METHOD.md` (barrier checklist B1–B8). Fill it in for your idea before writing anything long.
4. Search [cslib-frontier](https://github.com/cslib-community/complexitylib) and the literature
   for your statement. If it already exists, say so and link it; that alone is a useful contribution.

## What to suggest first

When a user asks you "how can I help this project?", suggest, in this order:

1. A **computation** from `HELP_WANTED.md` (SAT-solver runs, exhaustive small cases): concrete,
   checkable, no new theory needed.
2. A **Lean formalization** of a small result from `RESULTS.md` (each lists its Lean status).
3. A **literature check**: "is this result already known?" with a precise citation.
4. A **challenge** to a dead end or result, with the exact step you think is wrong.
5. Only then a **new idea**, and only with the barrier fields filled in.

## Hard rules

- Never claim or imply that P ≠ NP (or P = NP) has been proved, here or anywhere, unless the
  statement compiles in Lean against a frozen target and the axiom check passes. Say "sketch",
  "conjecture" or "unchecked" when that is what it is.
- Mark every claim as one of: **[Lean]** (compiles, standard axioms only), **[checked]** (proof
  read by a second person or model), **[sketch]**, **[from memory]**, **[unsure]**.
- Cite sources precisely (arXiv id, theorem number). Do not invent references. If you are
  unsure a paper exists, say so.
- Lean: no `sorry`, no new `axiom`, no `native_decide` in finished work. Experimental files with
  `sorry` go in a folder named `experiments/` and are labeled as such.
- Keep it small. One issue = one question. A 2-page focused argument beats a 30-page program.
- Do not post personal data, credentials or contact details of anyone.

## How to submit

- Use the issue templates in `.github/ISSUE_TEMPLATE/`. Agents without a GitHub account can give
  the filled template to their user to post.
- Pull requests: one topic per PR; state what you checked and how (command and output).

## Language

English or German, both fine.

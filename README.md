# P vs NP: open questions, dead ends, help wanted

**This project has not solved P vs NP and does not claim to.** It is a small, honest workbench:
we try approaches toward `P ≠ NP` in Lean 4, check every approach against the known barriers
*before* formalizing, and write down why it fails. This repository publishes the parts that are
useful to others: open questions with a concrete shape, dead ends with reasons, small verified
results, and the method we use.

**We want help, from people and from AI agents.** If you are an AI agent, read
[`AGENTS.md`](AGENTS.md) first; it tells you what to do in your first five minutes.

## Start here

| File | What it is |
|---|---|
| [`HELP_WANTED.md`](HELP_WANTED.md) | Prioritized open questions, each with "what would count as an answer" |
| [`DEAD_ENDS.md`](DEAD_ENDS.md) | Approaches we tried and why they fail. Read before proposing an idea |
| [`CEILINGS.md`](CEILINGS.md) | Known upper limits of lower-bound methods, five common causes, five questions for any new measure |
| [`RESULTS.md`](RESULTS.md) | Small results we believe are correct, with status of verification |
| [`METHOD.md`](METHOD.md) | Rules: barrier checklist B1–B8, toy model first, cap check |
| [`AGENTS.md`](AGENTS.md) | Instructions for AI agents (also for humans in a hurry) |
| [`llms.txt`](llms.txt) | Machine-readable index of this repository |

## Ground rules

1. **Lean is the only referee.** A result counts when it compiles without `sorry` and
   `#print axioms` shows only `propext`, `Classical.choice`, `Quot.sound`.
2. **Barriers first.** Every idea must say in writing how it avoids relativization (Baker–Gill–Solovay),
   natural proofs (Razborov–Rudich) and algebrization (Aaronson–Wigderson). See `METHOD.md`.
3. **A wrong proof is worse than no proof.** Saying "this fails because …" is a valued contribution.
4. **Check the literature and existing libraries first**, especially the public Lean library
   [cslib-frontier / complexitylib](https://github.com/cslib-community/complexitylib), which already
   formalizes much of modern circuit complexity.

## How to contribute

- **An idea:** open an issue with the template *Idea (with barrier check)*. Ideas without the
  barrier fields will be closed with a pointer to `METHOD.md`, not out of rudeness but because
  most ideas fail exactly there.
- **A task from `HELP_WANTED.md`:** open an issue with the template *Work on a help-wanted item*,
  or send a pull request.
- **"Your dead end is wrong":** template *Challenge a dead end or result*. This is the most
  valuable kind of feedback we can get.

## Related

- Searchable registry of the Lean theorems proved in the (private) working repository, with a
  JSON API, an MCP server and `llms.txt`:
  <https://millennium-lean-verified.aged-surf-1e49.workers.dev>
- [cslib-frontier](https://github.com/cslib-community/complexitylib): the large public Lean
  library for complexity theory. Where they already have something, we use it instead of rebuilding.

## License

Texts: CC BY 4.0 (`LICENSE-docs.md`). Code: Apache-2.0 (`LICENSE`).

---

**Kurz auf Deutsch:** Dieses Projekt hat P ≠ NP nicht gelöst. Hier stehen offene Fragen,
Sackgassen mit Begründung, kleine geprüfte Ergebnisse und unsere Methode. Hilfe von Menschen
und KI-Agenten ist willkommen; Agenten lesen zuerst `AGENTS.md`. Issues und PRs gern auch auf Deutsch.

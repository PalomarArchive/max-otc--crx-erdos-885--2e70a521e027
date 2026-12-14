# Erdős Problem #885: negative answer

Lean 4 proof of the negative answer to Erdős Problem #885, with no hypothesis. `Erdos885.not_erdos_885` is the negation of formal-conjectures `Erdos885.erdos_885` (commit `80b5e12`, `ErdosProblems/885.lean`), with the body verbatim. Version 1 (PALOMAR-2026-12-09-000014, commit `5e43caf`) derived the negative answer from L. Alpöge's released `UniformBombieriLang.Statement`, taken as a hypothesis; this version has no hypothesis.

**Statement.** With D(N) = {|a − b| : N = ab}, it is not true that for every k ≥ 1 there are k positive integers N whose sets D(N) have at least k common elements.

**Proof.** If d ∈ D(N), then d² + 4N is a square. `GridChart.obstruction` shows that one nonzero rational polynomial in ten variables vanishes on every 5 by 5 grid of rationals whose mixed differences are squares. `transfer` applies the Combinatorial Nullstellensatz to the grid −4N, d² and bounds k by the degree. `Proof.md` gives the argument.

**Credit.** The rational Jacobian estimate is OpenAI's: `Jacobian.integerJacobianBound` and `Menu.bound_charge` from the [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1) Vojta development (commit `0a7d702`). `Access.lean` applies the bound through `import all`. Alon, Angel, Benjamini and Lubetzky (Israel J. Math. 188 (2012)) showed in substance that the Bombieri–Lang conjecture gives the negative answer. An earlier written proof, public before this Lean proof: peilinliu66-dev, *The threshold for common factor differences* ([number-theory-notes `fdc5771`](https://github.com/peilinliu66-dev/number-theory-notes/blob/fdc57710bf96fc8580b889d2f22027fa7c308edb/JSP-000736.md), 12 December 2026); not used here.

**Files.** `Challenge.lean` (statement), `Definitions.lean` (the formal-conjectures definition, with the imports of `Challenge.lean`), `Solution.lean` and `Grid*.lean` (proof), `Access.lean`, and `OAI/` (the 521 files of the openai/math import closure, unchanged, with `OAI/SHA256SUMS` and `OAI/LICENSE`).

**Axioms.** `Erdos885.not_erdos_885` depends on propext, Classical.choice and Quot.sound.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`). The definition and the statement come from formal-conjectures, Apache-2.0.

AI systems (Claude, Anthropic; GPT, OpenAI) wrote the Lean proof in a research process run by CRX. No human mathematician has yet checked the proofs. Max Guillabert (CRX), 12 December 2026.

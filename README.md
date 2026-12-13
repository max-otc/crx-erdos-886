# Erdős Problem #886: Lean proof from openai/math

**Status (17:48 ET, 12 Dec 2026).** The Lean build passes against openai/math commit 0a7d702 on Lean v4.35.0-rc2 with Mathlib `0653561`: `Erdos886.erdos_886` depends only on `propext`, `Classical.choice` and `Quot.sound`. An independent AI reader checked a paper proof of the same statement from Theorem A of the same release; the Lean follows the route below. No human referee has reviewed the proof.

**Result.** `Challenge.lean` states, and `Solution.lean` gives the Lean proof of, Erdős Problem 886 in its formal-conjectures form (`Erdos886.erdos_886`, commit 599cfdf): for every ε > 0 there is K such that, for all large n, n has at most K divisors in (n^(1/2), n^(1/2) + n^(1/2−ε)). This is the main statement. Palomar entry [PALOMAR-2026-12-09-000029](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000029) formalizes the two Rosenfeld variants (`Erdos886.erdos_886.variants.rosenfeld_infinite`, `Erdos886.erdos_886.variants.rosenfeld_bound`), not the main statement.

**Proof.** Let d₀ be the least such divisor and d₁, …, d_k others, k = ⌈4/ε⌉ + 1. Write d_i/d₀ = A_i/B_i in lowest terms. Then A_i and B_i divide n, A_i/(A_i − B_i) = d_i/(d_i − d₀) > n^ε, and every prime of z_i(1 − z_i), z_i = A_i/B_i, divides n·∏(A_i − B_i). The joint radical bound of openai/math (`OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound`, commit 0a7d702) then gives log n < C off a hypersurface P = 0, for a constant C. P excludes at most deg P values of each coordinate (Mathlib `MvPolynomial.eq_zero_of_eval_zero_at_prod_finset`), so K = deg P + 1 works. `Derivations.lean` holds the derivation (`Erdos886Route.main`).

**OAI/.** The import closure of the openai/math modules used (646 files), copied from `lean/` of openai/math at commit 0a7d702 under its Apache-2.0 licence (`OAI/LICENSE`). `OAI/PATCHES.md` lists the changes for Lean v4.35.0-rc2 (Mathlib renames, no statement changes). `OAI/SHA256SUMS` lists the files.

**Build.** Lean v4.35.0-rc2, Mathlib `0653561`: `lake exe cache get && lake build`.

**License.** Apache-2.0 (`LICENSE`). Definitions and statements copied from formal-conjectures (Google DeepMind) are under its Apache-2.0 licence.

Max Guillabert (CRX), 12 December 2026.

# Prior-work search log (Theorem D)

**Result: no prior statement of Theorem D was found** ("the nine points `(cos kθ, sin kθ)`,
`k = 0, …, 8`, are Euclidean Ramsey iff `e^{iθ}` is algebraic", or its non-Ramsey half for
transcendental `tan(θ/2)`). This is a search result, not a proof of novelty. The searches were
made by AI agents (Claude Sonnet 5.5; see `DISCLOSURE.md`) for the spherical-ramsey release, on
2026-10-13, with a follow-up on 2026-10-14 and a re-check on 2026-10-15 (below).

## What was searched

- arXiv API (about 25 queries), OpenAlex (5), zbMATH (4);
- GitHub repository and code search (about 12 queries), including the forks of openai/math;
- the Palomar registry's recent entries (200 entries, 2026-09-28 to 2026-10-13);
- openai/math at its then HEAD (`1581d4cb`; the mathematics is unchanged since `fd4aeeb2`);
- MathOverflow and Mathematics Stack Exchange (through the Stack Exchange API; a weak search);
- about 12 general web searches.

**Not searched:** Lean Zulip, Google Scholar, HAL.

## Nearest work found

- **OpenAI, result 172**, Proposition 7.6: nine points on a circle whose parameters are
  algebraically independent are not Ramsey. Theorem D is the one-parameter case of the same
  argument (one transcendental parameter `tan(θ/2)` instead of nine independent ones), and its
  Lean proof mirrors OpenAI's `EuclideanRamseyNine`. Proposition 7.6 does not apply directly,
  because the nine angles `kθ` depend on a single parameter. Their Proposition 7.7 (a 12-point
  three-squares set with a Liouville parameter, not Ramsey) and Corollary 7.5 (kites with a
  transcendental parameter, Ramsey) are earlier explicit examples with a transcendental parameter;
  Theorem D instead gives an iff for a whole one-parameter family.
- **The converse** (algebraic coordinates ⇒ Ramsey) is prior work: JD-Jones-ASES/six-concyclic-lean,
  Rogerhu12/openai-math-extensions and atimics/math2 (credited in `README.md`).
- **The θ = 1 corollary** rests on Lindemann–Weierstrass (classical). Whether the nine points at
  `0, e, 2e, …, 8e` radians are Ramsey is equivalent, by Theorem D, to whether `e^{ie}` is
  algebraic, which we believe is open: no proof is known to us, and Schanuel's conjecture would
  settle it (Waldschmidt, arXiv:math/0312440, §3.1). That remark is spherical-ramsey's, not
  part of this package.
- The searches' verdict for Theorem D was "novel as far as found", with the converse credited as
  above and the method credited to Proposition 7.6. A follow-up on 2026-10-14 found no change.

## Re-check before release

Re-checked on 2026-10-15 (Claude Sonnet 5.5; arXiv API, newest first and by submission window
2026-10-13 to 2026-10-15, about 12 queries, index current to submissions of 2026-10-15; GitHub
repository and code search, about 10 queries, including `radianConfig`; the Palomar registry's
`recent.json` feed and search API, current to 2026-10-16 01:05 UTC; MathOverflow and Mathematics
Stack Exchange through the Stack Exchange API; openai/math, no commits since 2026-10-13, HEAD
`1581d4cb`): no change. No new Euclidean Ramsey paper, repository, registry entry or question
since 2026-10-13 states Theorem D or a criterion for radian progressions; the only new related
registry entry is mobius-ramsey's (PALOMAR-2026-10-14-000008), the sibling package.

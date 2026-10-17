# Fidelity of the advertised statements

This file checks, one line per item, that the seven advertised Lean statements in
`Challenge.lean` say what `README.md` says they do. It is the fidelity note of rope AV3 of
spherical-ramsey (the same statements at Lean v4.34.1), which had a non-builder AI review
(faithful; documentation fixes applied), adapted to this package. Each line ends with how it was
checked:
- **Lean**: a named theorem in this package, built with the three standard axioms only;
- **Comparator**: `lake comparator`'s statement and definition match, or a negative control;
- **inspection**: reading the statement text in `Challenge.lean`;
- **hand**: a short written argument, given in the line.

The statements: `radian_configuration`, `radian_not_ramsey`, `radian_ramsey_iff`,
`radian_ramsey_iff_tan` (namespace `OAI.EuclideanRamsey.Radian`), and
`radian_configuration_mathlib`, `radian_ramsey_iff_mathlib`, `radian_ramsey_iff_tan_mathlib`
(namespace `RadianRamsey`).

## Definitions

| Item | Finding | Checked by |
|---|---|---|
| `Space`, `Congruent`, `Ramsey` | OpenAI's definitions, character for character, from their `Model.lean` at `fd4aeeb2` (which is also the text of OpenAI's own Comparator challenge for result 172). Nothing here redefines them. No formal-conjectures statement exists for Euclidean Ramsey sets, so OpenAI's challenge text is the vocabulary | inspection; Comparator's definition match (control `redef-ramsey` is refused) |
| `radianConfig` | The only definition beyond Mathlib and OpenAI: two lines, `radianConfig θ k = (cos (k θ), sin (k θ))` in `Space 2`, `k : Fin 9` cast to `ℕ` then `ℝ`. Proof-internal definitions (in `RadianRamsey/Radian*.lean`, including the 12-line integer certificate `Lcert`) occur in no statement | inspection; Comparator's definition match (control `redef-radian` is refused) |
| Mathlib-vocabulary statements | No definitions at all. The nine points are written out with a `let` (definitionally `radianConfig θ`), "on the unit circle" is `Metric.sphere 0 1`, and `Ramsey` is unfolded with Mathlib's `Congruent`. OpenAI's `Congruent` (`dist (b i) (b j) = dist (a i) (a j)`) and Mathlib's (`edist`, other argument order) differ in form and are proved equivalent (`RadianRamsey.oai_congruent_iff`, `oai_ramsey_iff`) | inspection; Lean |

## Hypotheses and the junk value of `tan`

| Hypothesis | Role | Checked by |
|---|---|---|
| `ht : Transcendental ℚ (Real.tan (θ / 2))` | the non-Ramsey direction | Mathlib's `Real.tan x = sin x / cos x` with `x / 0 = 0`, so at `cos (θ/2) = 0` (`θ ≡ π mod 2π`) `tan (θ/2) = 0`, which is algebraic. So `ht` excludes `θ ≡ π`, where the points alternate between `(1, 0)` and `(−1, 0)`. The junk value makes the statement more restrictive there, never wrong. Inspection; the exclusion is Lean (`cos_half_ne`) |
| `hinj : Function.Injective (radianConfig θ)` | the iffs only | needed for the ⇐ direction (`ramsey_of_algebraic` requires distinct points). For the non-Ramsey direction distinctness is a **conclusion** (`radian_configuration`), not a hypothesis. Deleting `hinj` gives a different statement, which Comparator refuses (control `drop-injective`) |

The iffs need no condition on `θ` besides `hinj`. At `θ ≡ π`, the only place where `tan (θ/2)`
takes its junk value, `hinj` fails and the iffs say nothing (hand). No other hypothesis is used,
and OpenAI's `Ramsey` is not modified.

## Checklist items

| Item | Finding | Checked by |
|---|---|---|
| **Ramsey quantifiers** | `Ramsey a`: for every `r ≥ 2` there is `D ≥ 1` such that for every colouring `c : Space D → Fin r` there is `b` with `Congruent a b` and `c ∘ b` constant. `D` depends on `r` only; colourings are arbitrary functions; congruence is at scale 1. So `¬ Ramsey` says: for some `r ≥ 2`, every `D ≥ 1` has an `r`-colouring of `Space D` with no monochromatic congruent copy. This is the quantifier order of Erdős, Graham, Montgomery, Rothschild, Spencer and Straus (1973) | inspection |
| **Ordered versus unordered pairs** | `Congruent` quantifies over all ordered pairs, including `i = j`; since `dist` is symmetric and `dist x x = 0`, this is the condition on unordered pairs of distinct indices | inspection; hand |
| **Set versus tuple** | `radianConfig θ` is a 9-tuple. When it is injective, `Ramsey` is a property of its range (invariant under permuting the indices). When it is not injective (`θ` a rational multiple of `π` with small denominator), the iffs do not apply (`hinj`), and the non-Ramsey theorem cannot apply either, since it proves injectivity | hand |
| **Metric** | `Space 2 = EuclideanSpace ℝ (Fin 2)`, the Euclidean (`ℓ²`) metric, not the sup metric of `Fin 2 → ℝ`; `dist (radianConfig θ k) 0 = 1` is the Euclidean unit circle | inspection; Lean (`radianConfig_on_circle`) |
| **Faithful versus non-faithful embeddings** | `Ramsey` quantifies over every dimension `D ≥ 1` and every congruent copy in `Space D`, measured by `dist`; no embedding `Space 2 → Space D` is chosen, so none can be unfaithful | inspection |
| **Junk values** (division, `sSup`) | No `sSup`, `iSup` or `BddAbove`. The only junk value is that of `tan` (above) | inspection |
| **ℕ subtraction and division** | None in the statements. `(k : ℕ) * θ` casts the index to `ℕ`, then to `ℝ`; `k` ranges over `0, …, 8` | inspection |
| **Vacuous or contradictory hypotheses** | `ht` holds for all but countably many `θ` (the algebraic reals are countable and `θ ↦ tan (θ/2)` is injective on `(−π, π)`). **Not exhibited in Lean**: `θ = 1` needs Lindemann–Weierstrass, which is not in Mathlib; an explicit witness is available in principle (`θ = 2·arctan L` with `L` a Liouville number, via Mathlib's `Liouville.transcendental`), but it is not done. `hinj` holds, for example, at `θ = 1` | hand |
| **Vacuous conclusion** | `Ramsey` is not trivially true or false: both sides of each iff occur (algebraic `θ`-points with distinct points are Ramsey; transcendental ones are not), and `¬ Ramsey` comes from OpenAI's linear obstruction with a nonzero determinant | hand; Lean (both directions) |

## Edge cases

| Case | Finding | Checked by |
|---|---|---|
| `θ ≡ 0 (mod 2π)` | All nine points equal `(1, 0)`: not injective; `tan 0 = 0` is algebraic, so `ht` fails. Every theorem is silent | hand |
| `θ ≡ π (mod 2π)` | Covered above: `tan (θ/2)` takes its junk value `0`, the points are not distinct, every theorem is silent | hand; Lean (`cos_half_ne`) |
| `θ` a rational multiple of `π` | `tan (θ/2)` is algebraic, so the non-Ramsey theorem is silent, as it must be: the points have algebraic coordinates and, when distinct, are Ramsey | hand; Lean (`radian_ramsey_iff_tan`) |

## Scope remarks

- **Normal form.** The points are in the standard frame, on the unit circle about `0`, starting
  at `(1, 0)`. `Ramsey` is invariant under congruence, so the theorems cover every congruent copy
  (any centre, any starting angle `θ₀`: the points `θ₀ + kθ` on any unit circle). Hand; only the
  normalized form is stated.
- **Scope over ℚ.** Non-Ramsey: a transcendental parameter, `tan (θ/2)`. The iff: any real `θ`
  with distinct points. "Real" alone is not a scope: the verdict flips between algebraic and
  transcendental `θ`, as the iff shows.
- **The `ℂ` form.** "`e^{iθ}` is algebraic" is not stated in Lean; it is equivalent to "`cos θ`
  and `sin θ` are algebraic" by a one-line hand step (real and imaginary parts, and
  `cos θ = (z + z̄)/2`, `sin θ = (z − z̄)/(2i)` with `z̄ = 1/z`).

## Review

The source of this table, rope AV3's `FIDELITY.md`, was self-assessed by the agent that assembled
the rope, then reviewed by an agent that did not build it (Claude Opus 5.5, read-only: faithful,
fixes to the note only, applied). The adaptation to this package (the Mathlib-vocabulary statements
in the same Challenge, the module-system port, the controls of this package) was self-assessed by
the assembling agent, then reviewed by a further agent that did not build it (Claude Opus 5.5,
read-only: statements identical to the rope's, faithful; fixes to the documentation only, applied).
No human has reviewed it.

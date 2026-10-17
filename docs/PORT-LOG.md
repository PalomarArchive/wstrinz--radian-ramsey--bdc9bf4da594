# Port log: OpenAI's EuclideanRamsey files and the radian nine-gon proof, Lean v4.35.0-rc2

**Pins.**
- OpenAI: openai/math `fd4aeeb2ee4fc729c18d98444fed42fd0529eeeb`, the 35 modules listed in
  `NOTICE` (the import closure of this proof within OpenAI's development), copied byte-exact from
  upstream before the port.
- This project's proof: rope AV3 of spherical-ramsey v1.1.0 (doi:10.5281/zenodo.23396387),
  `ropes/av3/Rope/{RadianAlgebra,Radian,MathlibBridge,MathlibStatement}.lean`, and
  `ramsey_of_algebraic` as published in mobius-ramsey v1.0.0
  (`MobiusRamsey/AlgebraicRamsey.lean`, already ported).
- From: Lean v4.34.1 / Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612` (OpenAI's pin).
- To: Lean **v4.35.0-rc2** / Mathlib **`065356127b1dc0016f66b7283ce0ce2c4055aa55`** (Mathlib tag
  `v4.35.0-rc2`, the PalomarTemplate pin). All nine Lake packages are pinned to full SHAs in
  `lake-manifest.json` (the same manifest as mobius-ramsey's).

Why: Palomar requires every `.lean` file to use the Lean module system and a toolchain of at least
v4.35.0-rc2, and its judge is the toolchain's own `lake comparator`.

## 1. OpenAI's files: header-only changes

`python3 scripts/port_to_modules.py --notice-oai OAI/Combinatorics/EuclideanRamsey/*.lean` (run once,
on the byte-exact upstream files) made, in each of the 35 files:

| Change | Lines per file | Why |
|---|---|---|
| Apache-2.0 modification notice, a plain comment before `module` | +8 | Apache-2.0 §4(b); Palomar allows ordinary comments before the header |
| `module` before the imports | +1 | every file must use the module system |
| `import X` → `public import X` | ±1 per import (31 files have one import, one has two, three have three) | dependants see the imported declarations |
| `@[expose] public section` after the imports | +1 | every declaration stays public and every definition keeps its body visible downstream: the pre-module behaviour |
| blank lines around those | +2 | layout |

**No other line changed.** The 28 modules of `Main.lean`'s closure are byte-identical to the
ported files of mobius-ramsey v1.0.0. The seven further modules (`CircleExtension`,
`CircleGeometry`, `CircleInterpolation`, `CircleSpan`, `IndependentTensor`, `NineGeometry`,
`NineLinearObstruction`) went through the same pass. `REPRODUCE.md` §5 replays it from upstream
and compares by `diff -r`.

## 2. This project's files (`RadianRamsey/`)

| Before (rope AV3, Lean v4.34.1) | Module now | Changes |
|---|---|---|
| `Rope.RadianAlgebra` | `RadianRamsey.RadianAlgebra` | header pass; doc comment |
| `Rope.Radian` | `RadianRamsey.Radian` | header pass, imports renamed; doc comments |
| `Rope.AlgebraicRamsey` | `RadianRamsey.AlgebraicRamsey` | taken from mobius-ramsey v1.0.0 as published (already ported; its code equals the rope's, its comments credit prior work) |
| `Rope.MathlibBridge` | `RadianRamsey.MathlibBridge` | header pass; namespace `SphericalRamsey` → `RadianRamsey`; doc comment |
| `Rope.MathlibStatement` | `RadianRamsey.MathlibStatement` | header pass, imports renamed; namespace `SphericalRamsey` → `RadianRamsey`; doc comments |

1. **Header pass.** `python3 scripts/port_to_modules.py RadianRamsey/{RadianAlgebra,Radian,MathlibBridge,MathlibStatement}.lean`:
   `module`, `public import` (with the `Rope.*` → `RadianRamsey.*` renames of the table),
   `@[expose] public section`. No Apache notice: these are this project's files (the two
   adaptations of OpenAI's code they contain are attributed in their headers and in `NOTICE`).
2. **Namespace.** `SphericalRamsey` → `RadianRamsey` (the namespace of the Mathlib-vocabulary
   statements and of the `oai_congruent_iff` / `oai_ramsey_iff` bridge). In the spherical-ramsey
   release copy, the same namespace had already been renamed from the development's name, with
   statements and proofs unchanged.
3. **Comments.** Doc comments only: "AV3" and "AV1" labels replaced by "Theorem D" and
   `ramsey_of_algebraic`; `Rope.RadianAlgebra` → `RadianRamsey.RadianAlgebra`; the note referred to
   as spherical-ramsey's, with its DOI; "vendored unmodified" corrected to "header-only changes".
4. **Nothing else.** No statement, proof, `open`, `variable`, option or `#print` line changed.
   Checked mechanically: with comments, blank lines and header lines removed, and
   `SphericalRamsey` read as `RadianRamsey`, each file's code equals the rope's (or, for
   `AlgebraicRamsey`, mobius-ramsey's), line for line.

## 3. New files

| File | What |
|---|---|
| `Challenge.lean` | Mathlib-only statement surface: OpenAI's `Space`, `Congruent`, `Ramsey` verbatim from `Model.lean`; `radianConfig` verbatim from `RadianRamsey/Radian.lean`; the four OpenAI-vocabulary statements of rope AV3's `AV3Challenge/Main.lean` and the three Mathlib-vocabulary statements of its `AV3Challenge/Mathlib.lean`, verbatim up to the namespace, with `sorry` |
| `Solution.lean` | `public import RadianRamsey.Radian` and `RadianRamsey.MathlibStatement`, and `#print axioms` for the seven theorems |
| `comparator.json` | the seven theorems, no definition holes, the three standard axioms |
| `tests/controls/` | five negative controls, each `Challenge.lean` with one edit, and their runner (mobius-ramsey's, with this package's list) |
| `scripts/port_to_modules.py` | the header pass above (mobius-ramsey's, with this package's renames) |
| `scripts/check-lean-sources.py`, `scripts/verify-comparator.sh` | PalomarTemplate `2891de4c`, unmodified |

## 4. Statement-level comparison with rope AV3

Rope AV3 had two Comparator challenges for its own theorems, `main` (OpenAI's vocabulary) and
`mathlib` (Mathlib vocabulary), each a separate module; Palomar requires exactly one
`comparator.json`, so both sets of statements are now in the one `Challenge.lean`. Every statement
is character-for-character the rope's, except that `namespace SphericalRamsey` is now
`namespace RadianRamsey` (so the Mathlib-vocabulary theorems are `RadianRamsey.*`) and the
docstrings were reworded. The rope's third challenge, `equiv` (the OpenAI/Mathlib bridge
`oai_congruent_iff`, `oai_ramsey_iff`), is not advertised: it is proved and used
(`RadianRamsey/MathlibBridge.lean`), and the Mathlib-vocabulary statements make it unnecessary as
a trusted statement. OpenAI's own two challenges, which the rope also replayed, are OpenAI's
results and are not advertised here. No hypothesis was added and none was removed.

## 5. Proof changes needed at the new pin

**None.** All 35 OpenAI modules and the five `RadianRamsey` modules built at the new pin on the
first attempt, with no proof edits and no errors. The Mathlib drift between `d13f23b7` and
`065356127b` touches no name these files use. The only warnings are the seven intended
`declaration uses 'sorry'` in `Challenge.lean` and two `This simp argument is unused` in
`RadianRamsey/AlgebraicRamsey.lean` (line 120; already present in mobius-ramsey). The kernel
certificate (`decide +kernel` on the 9×9 integer matrices in `RadianAlgebra.lean`) needed no change
under the module system.
The auxiliary-constant mismatch that mobius-ramsey had to work around for `circ` (its
`docs/PORT-LOG.md`, item 5) did not arise: Comparator's definition match accepted `radianConfig`
as is. (`radianConfig` is the first declaration of `RadianRamsey/Radian.lean` and the first
definition after `Ramsey` in `Challenge.lean`; that this is why is inferred, not tested.)

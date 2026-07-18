# GeometryBase Reference

This page provides a concise mathematical reference for the main axioms and theorems defined in `GeometryBase.lean`.

Its purpose is not to reproduce Lean code, but to explain the geometric meaning of each declaration using the same notation and argument names as in the source file.

| Lean Declaration | Arguments | Geometry | Mathematical Meaning |
|------------------|-----------|----------|----------------------|
| `ParallelogramRecognition` | `A B C E F G P` | `BP ∥ CG`, `PC ∥ BG` | Recognition criterion for the parallelogram `BPCG`. |
| `MidsegmentParallel` | `A B C D E` | `D` midpoint of `AC`, `E` midpoint of `BC`, `DE ∥ AB` | Midsegment theorem. |
| `MidpointSymmetry` | `M A B` | `M` midpoint of `AB` ⇒ `M` midpoint of `BA` | Symmetry of the midpoint relation. |
| `CollinearRotate` | `A B C` | `Col(A,B,C)` ⇒ `Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearSymmetry` | `A B C` | `Col(A,B,C)` ⇒ `Col(C,B,A)` | Reversing the order of points preserves collinearity. |
| `CongruentSymmetry` | `A B C D` | `AB ≅ CD` ⇒ `CD ≅ AB` | Symmetry of segment congruence. |
| `CongruentReverseBoth` | `A B C D` | `AB ≅ CD` ⇒ `BA ≅ DC` | Reversing both segments preserves congruence. |
| `parallel_collinear_left` | `A B C D E` | `AB ∥ CD`, `E ∈ AB` ⇒ `EB ∥ CD` | Parallelism is preserved when one endpoint is replaced by a collinear point. |
| `parallel_collinear_right` | `A B C D E` | `AB ∥ CD`, `E ∈ CD` ⇒ `AB ∥ CE` | Parallelism is preserved when the second line is replaced by a collinear point. |

## Notes

- The **Arguments** column follows the Lean declaration.
- The **Geometry** column summarizes the mathematical hypotheses and conclusions using standard notation.
- The **Mathematical Meaning** column gives an informal interpretation of the declaration.

This page is intended to serve as a quick reference while reading `GeometryBase.lean`.
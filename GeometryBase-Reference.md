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

# Definitions

This section summarizes the basic geometric definitions used throughout `GeometryBase.lean`.

| Lean Definition | Arguments | Geometry | Mathematical Meaning |
|-----------------|-----------|----------|----------------------|
| `Collinear` | `A B C` | `A`, `B`, `C` lie on one line | Three points are collinear. |
| `Parallel` | `A B C D` | `AB ∥ CD` | The lines determined by `AB` and `CD` are parallel. |
| `Congruent` | `A B C D` | `AB ≅ CD` | The segments `AB` and `CD` have equal length. |
| `Between` | `A B C` | `A-B-C` | Point `B` lies between `A` and `C`. |
| `IsMidpoint` | `M A B` | `M ∈ AB`, `MA ≅ MB` | `M` is the midpoint of segment `AB`. |
| `IsMedian` | `A B C D` | `D` midpoint of `BC`, `AD` median | `AD` is a median of triangle `ABC`. |
| `IsParallelogram` | `A B C D` | `AB ∥ CD`, `BC ∥ AD` | Quadrilateral `ABCD` is a parallelogram. |
| `OppositeSidesCongruent` | `A B C D` | `AB ≅ CD`, `BC ≅ AD` | Opposite sides of quadrilateral `ABCD` are congruent. |
| `OppositeAnglesCongruent` | `A B C D` | `∠ABC ≅ ∠CDA`, `∠BCD ≅ ∠DAB` | Opposite angles of quadrilateral `ABCD` are congruent. |
| `SASResult` | `A B C D E F` | SAS conclusion | Structure collecting the conclusions of the SAS congruence theorem. |

## Notes

- The **Arguments** column follows the Lean declaration.
- The **Geometry** column uses standard mathematical notation.
- The **Mathematical Meaning** column provides an informal interpretation of the definition.
- Definitions are listed before the axioms and theorems that use them.

# Axioms

This section summarizes the primitive geometric properties assumed by `GeometryBase.lean`.

Each entry gives the Lean declaration together with its mathematical interpretation.

| Lean Axiom | Arguments | Geometry | Mathematical Meaning |
|------------|-----------|----------|----------------------|
| `CollinearRotate` | `A B C` | `Col(A,B,C) ⇒ Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearSymmetry` | `A B C` | `Col(A,B,C) ⇒ Col(C,B,A)` | Collinearity is invariant under reversing the order of the points. |
| `CongruentSymmetry` | `A B C D` | `AB ≅ CD ⇒ CD ≅ AB` | Segment congruence is symmetric. |
| `CongruentReverseLeft` | `A B C D` | `AB ≅ CD ⇒ BA ≅ CD` | Reversing the first segment preserves congruence. |
| `CongruentReverseRight` | `A B C D` | `AB ≅ CD ⇒ AB ≅ DC` | Reversing the second segment preserves congruence. |
| `CongruentReverseBoth` | `A B C D` | `AB ≅ CD ⇒ BA ≅ DC` | Reversing both segments preserves congruence. |
| `parallel_collinear_left` | `A B C D E` | `AB ∥ CD`, `E ∈ AB ⇒ EB ∥ CD` | Parallelism is preserved when one defining point is replaced by a collinear point. |
| `parallel_collinear_right` | `A B C D E` | `AB ∥ CD`, `E ∈ CD ⇒ AB ∥ CE` | Parallelism is preserved when one point on the second line is replaced by a collinear point. |
| `ParallelogramRecognition` | `A B C E F G P` | `BP ∥ CG`, `PC ∥ BG ⇒ BPCG` is a parallelogram | Recognition criterion for a parallelogram. |
| `AA_similarity` | `A B C D E F` | Two equal corresponding angles imply similarity | Angle-Angle similarity criterion. |
| `MidsegmentParallel` | `A B C D E` | `D` midpoint of `AC`, `E` midpoint of `BC ⇒ DE ∥ AB` | Midsegment theorem. |

# Theorems

This section summarizes the theorems currently available in `GeometryBase.lean`.

Unlike axioms, the statements listed here have been formally proved within the library.

| Lean Theorem | Arguments | Geometry | Mathematical Meaning |
|---------------|-----------|----------|----------------------|
| `MidpointSymmetry` | `M A B` | `M` midpoint of `AB` ⇒ `M` midpoint of `BA` | The midpoint relation is symmetric. |
| `MidsegmentTheorem` | `A B C D E` | `D` midpoint of `AC`, `E` midpoint of `BC` ⇒ `DE ∥ AB` | Compatibility theorem replacing the former axiom. |
| `ParallelogramOppositeSidesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ `AB ≅ CD`, `BC ≅ AD` | Opposite sides of a parallelogram are congruent. |
| `ParallelogramOppositeAnglesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ opposite angles are congruent | Opposite angles of a parallelogram are congruent. |
| `CollinearRotate` | `A B C` | `Col(A,B,C) ⇒ Col(A,C,B)` | Rotation of collinear points. *(If proved rather than assumed.)* |
| `CollinearSymmetry` | `A B C` | `Col(A,B,C) ⇒ Col(C,B,A)` | Symmetry of collinearity. *(If proved rather than assumed.)* |


## Notes

- Every theorem listed on this page has a formal Lean proof.
- When an axiom is replaced by a theorem, it should be moved from the **Axioms** section to this section.
- This page documents the growing mathematical strength of the geometry library.
## Notes

- The **Geometry** column expresses the statement in standard mathematical notation.
- The **Mathematical Meaning** column summarizes the role of the axiom within the library.
- As axioms are replaced by formal proofs, this page should be updated to reflect the current status of the library.

## Notes

- The **Arguments** column follows the Lean declaration.
- The **Geometry** column summarizes the mathematical hypotheses and conclusions using standard notation.
- The **Mathematical Meaning** column gives an informal interpretation of the declaration.

This page is intended to serve as a quick reference while reading `GeometryBase.lean`.
# GeometryBase Reference

## Introduction

**GeometryBase Reference** is a mathematical companion to `GeometryBase.lean`.

Its purpose is not to reproduce Lean code, but to explain the geometric meaning of the public declarations using the same notation and argument names as in the source file.

The reference is organized in the same logical order as the library itself.

---

# Primitive Relations

These are the primitive geometric relations provided by the `Geometry` structure.

| Lean Relation | Arguments | Geometry | Mathematical Meaning |
|---------------|-----------|----------|----------------------|
| `Collinear` | `A B C` | `Col(A,B,C)` | Points `A`, `B` and `C` are collinear. |
| `Parallel` | `A B C D` | `AB ∥ CD` | Lines `AB` and `CD` are parallel. |
| `Congruent` | `A B C D` | `AB ≅ CD` | Segments `AB` and `CD` are congruent. |
| `Between` | `A B C` | `A-B-C` | Point `B` lies between `A` and `C`. |

---

# Derived Definitions

These definitions are constructed from the primitive relations.

| Lean Definition | Arguments | Geometry | Mathematical Meaning |
|-----------------|-----------|----------|----------------------|
| `IsMidpoint` | `M A B` | `M ∈ AB`, `MA ≅ MB` | `M` is the midpoint of segment `AB`. |
| `IsMedian` | `A B C D` | `D` midpoint of `BC`, `AD` median | `AD` is a median of triangle `ABC`. |
| `IsParallelogram` | `A B C D` | `AB ∥ CD`, `BC ∥ AD` | Quadrilateral `ABCD` is a parallelogram. |
| `OppositeSidesCongruent` | `A B C D` | `AB ≅ CD`, `BC ≅ AD` | Opposite sides of a quadrilateral are congruent. |
| `OppositeAnglesCongruent` | `A B C D` | Opposite angles are congruent | Opposite angles of a quadrilateral are congruent. |

---

# Structures

The following structures collect related geometric information.

| Lean Structure | Purpose |
|----------------|---------|
| `Geometry` | Primitive geometry interface. |
| `SASResult` | Structure collecting the conclusions of the SAS congruence theorem. |

---

# Axioms

These are the primitive assumptions currently used by the library.

| Lean Axiom | Arguments | Geometry | Mathematical Meaning |
|------------|-----------|----------|----------------------|
| `CollinearRotate` | `A B C` | `Col(A,B,C) ⇒ Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearSymmetry` | `A B C` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order of the points preserves collinearity. |
| `CongruentSymmetry` | `A B C D` | `AB ≅ CD ⇒ CD ≅ AB` | Segment congruence is symmetric. |
| `CongruentReverseLeft` | `A B C D` | `AB ≅ CD ⇒ BA ≅ CD` | Reversing the first segment preserves congruence. |
| `CongruentReverseRight` | `A B C D` | `AB ≅ CD ⇒ AB ≅ DC` | Reversing the second segment preserves congruence. |
| `CongruentReverseBoth` | `A B C D` | `AB ≅ CD ⇒ BA ≅ DC` | Reversing both segments preserves congruence. |
| `parallel_collinear_left` | `A B C D E` | `AB ∥ CD`, `E ∈ AB ⇒ EB ∥ CD` | Parallelism is preserved when a defining point is replaced by a collinear point. |
| `parallel_collinear_right` | `A B C D E` | `AB ∥ CD`, `E ∈ CD ⇒ AB ∥ CE` | Parallelism is preserved when a defining point on the second line is replaced by a collinear point. |
| `ParallelogramRecognition` | `A B C E F G P` | `BP ∥ CG`, `PC ∥ BG ⇒ BPCG` is a parallelogram | Recognition criterion for a parallelogram. |
| `AA_similarity` | `A B C D E F` | *(see Lean declaration)* | Angle-Angle similarity criterion. |

---

# Theorems

These declarations have been formally proved within the library.

| Lean Theorem | Arguments | Geometry | Mathematical Meaning |
|--------------|-----------|----------|----------------------|
| `MidpointSymmetry` | `M A B` | `M` midpoint of `AB` ⇒ `M` midpoint of `BA` | The midpoint relation is symmetric. |
| `MidsegmentTheorem` | `A B C D E` | `D` midpoint of `AC`, `E` midpoint of `BC` ⇒ `DE ∥ AB` | Midsegment theorem. |
| `ParallelogramOppositeSidesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ `AB ≅ CD`, `BC ≅ AD` | Opposite sides of a parallelogram are congruent. |
| `ParallelogramOppositeAnglesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ opposite angles are congruent | Opposite angles of a parallelogram are congruent. |

---

# Notes

- The **Arguments** column follows the Lean declaration.
- The **Geometry** column expresses the corresponding mathematical statement using standard geometric notation.
- The **Mathematical Meaning** column gives a concise informal interpretation.
- Every entry should correspond exactly to the current version of `GeometryBase.lean`.
- As the library evolves, new declarations should be added to the appropriate section rather than appended at the end of the page.
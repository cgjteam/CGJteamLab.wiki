# GeometryBase Reference

## Introduction

**GeometryBase Reference** is a mathematical companion to `GeometryBase.lean`.

Its purpose is to explain the geometric meaning of the public declarations of the library using standard mathematical notation while preserving the original Lean argument names.

The reference follows the logical structure of the library.

---

# Primitive Relations

The primitive geometric relations provided by the `Geometry` structure.

| Lean Relation | Arguments | Geometry | Meaning |
|---------------|-----------|----------|---------|
| `Collinear` | `A B C` | `Col(A,B,C)` | Points `A`, `B` and `C` are collinear. |
| `Parallel` | `A B C D` | `AB ∥ CD` | Lines `AB` and `CD` are parallel. |
| `Congruent` | `A B C D` | `AB ≅ CD` | Segments `AB` and `CD` are congruent. |
| `Between` | `A B C` | `A-B-C` | Point `B` lies between `A` and `C`. |

---

# Derived Definitions

Definitions constructed from the primitive relations.

| Lean Definition | Arguments | Geometry | Meaning |
|-----------------|-----------|----------|---------|
| `IsMidpoint` | `M A B` | `M ∈ AB`, `MA ≅ MB` | `M` is the midpoint of segment `AB`. |
| `IsMedian` | `A B C D` | `D` midpoint of `BC`, `AD` median | `AD` is a median of triangle `ABC`. |
| `IsParallelogram` | `A B C D` | `AB ∥ CD`, `BC ∥ AD` | Quadrilateral `ABCD` is a parallelogram. |
| `OppositeSidesCongruent` | `A B C D` | `AB ≅ CD`, `BC ≅ AD` | Opposite sides are congruent. |
| `OppositeAnglesCongruent` | `A B C D` | Opposite angles congruent | Opposite angles are congruent. |

---

# Structures

Supporting structures used by the library.

| Lean Structure | Purpose |
|----------------|---------|
| `Geometry` | Primitive geometry interface. |
| `SASResult` | Collection of conclusions of the SAS congruence theorem. |

---

# Axioms

Primitive assumptions currently used by the library.

| Lean Axiom | Arguments | Geometry | Meaning |
|------------|-----------|----------|---------|
| `CollinearRotate` | `A B C` | `Col(A,B,C) ⇒ Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearSymmetry` | `A B C` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |
| `CongruentSymmetry` | `A B C D` | `AB ≅ CD ⇒ CD ≅ AB` | Congruence is symmetric. |
| `CongruentReverseLeft` | `A B C D` | `AB ≅ CD ⇒ BA ≅ CD` | Reverse the first segment. |
| `CongruentReverseRight` | `A B C D` | `AB ≅ CD ⇒ AB ≅ DC` | Reverse the second segment. |
| `CongruentReverseBoth` | `A B C D` | `AB ≅ CD ⇒ BA ≅ DC` | Reverse both segments. |
| `parallel_collinear_left` | `A B C D E` | `AB ∥ CD`, `E ∈ AB ⇒ EB ∥ CD` | Replace one endpoint by a collinear point. |
| `parallel_collinear_right` | `A B C D E` | `AB ∥ CD`, `E ∈ CD ⇒ AB ∥ CE` | Replace one endpoint on the second line. |
| `ParallelogramRecognition` | `A B C E F G P` | `BP ∥ CG`, `PC ∥ BG ⇒ BPCG` parallelogram | Recognition criterion for a parallelogram. |
| `AA_similarity` | `A B C D E F` | *(see declaration)* | Angle-Angle similarity criterion. |

---

# Theorems

Declarations formally proved within the library.

| Lean Theorem | Arguments | Geometry | Meaning |
|--------------|-----------|----------|---------|
| `MidpointSymmetry` | `M A B` | midpoint(`AB`) ⇒ midpoint(`BA`) | Symmetry of the midpoint relation. |
| `MidsegmentTheorem` | `A B C D E` | `D`,`E` midpoints ⇒ `DE ∥ AB` | Midsegment theorem. |
| `ParallelogramOppositeSidesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ `AB ≅ CD`, `BC ≅ AD` | Opposite sides of a parallelogram are congruent. |
| `ParallelogramOppositeAnglesCongruent` | `A B C D` | `ABCD` parallelogram ⇒ opposite angles congruent | Opposite angles of a parallelogram are congruent. |

---

## Maintenance

This page should always reflect the current version of `GeometryBase.lean`.

Each public declaration should appear exactly once in the appropriate section.
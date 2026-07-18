# GeometryBase Reference

## Introduction

**GeometryBase Reference** is a mathematical companion to `GeometryBase.lean`.

It documents the public interface of the geometry library using standard mathematical notation while preserving the original Lean names and argument order.

The sections follow the order of declarations in the source file.

---

# Primitive Relations

Primitive geometric relations defined by the `Geometry` structure.

| Lean Relation | Arguments | Geometry | Meaning |
|---------------|-----------|----------|---------|
| `Collinear` | `A B C` | `Col(A,B,C)` | Points `A`, `B` and `C` are collinear. |
| `Parallel` | `A B C D` | `AB ∥ CD` | Lines `AB` and `CD` are parallel. |
| `Congruent` | `A B C D` | `AB ≅ CD` | Segments `AB` and `CD` are congruent. |
| `AngleCongruent` | `A B C D E F` | `∠ABC ≅ ∠DEF` | Angles `ABC` and `DEF` are congruent. |

---

# Definitions

Definitions derived from the primitive relations.

| Lean Definition | Arguments | Geometry | Meaning |
|-----------------|-----------|----------|---------|
| `IsMidpoint` | `M A B` | `Col(A,M,B)`, `AM ≅ MB` | `M` is the midpoint of segment `AB`. |
| `IsIntersection` | `A B C D P` | `P ∈ AB`, `P ∈ CD` | `P` is the intersection of the two lines. |
| `IsMedian` | `A M B C` | `M` midpoint of `BC` | `AM` is a median of triangle `ABC`. |
| `OppositeSidesParallel` | `A B C D` | `AB ∥ CD`, `BC ∥ AD` | Opposite sides are parallel. |
| `OppositeSidesCongruent` | `A B C D` | `AB ≅ CD`, `BC ≅ AD` | Opposite sides are congruent. |
| `IsParallelogram` | `A B C D` | Opposite sides parallel | `ABCD` is a parallelogram. |

---

# Basic Theorems

Simple theorems proved directly from the definitions.

| Lean Theorem | Arguments | Geometry | Meaning |
|--------------|-----------|----------|---------|
| `midpoint_collinear` | `A B M` | midpoint ⇒ collinear | Every midpoint is collinear with the endpoints. |
| `MidpointMedian` | `A B C M` | midpoint ⇒ median | Every midpoint determines a median. |

---

# Collinearity

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `CollinearSymmetry` | `A B C` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |
| `CollinearRotate` | `A B C` | `Col(A,B,C) ⇒ Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearTrans` | `A G P D` | common collinear point ⇒ `Col(A,G,D)` | Collinearity transitivity. |

---

# Congruence

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `CongruentSymmetry` | `A B C D` | `AB ≅ CD ⇒ CD ≅ AB` | Congruence is symmetric. |
| `CongruentReverseFirst` | `A B C D` | `AB ≅ CD ⇒ BA ≅ CD` | Reverse the first segment. |
| `CongruentReverseBoth` | `A B C D` | `AB ≅ CD ⇒ BA ≅ DC` | Reverse both segments. |
| `CongruentSwapSecond` | `A B C D` | `AB ≅ CD ⇒ AB ≅ DC` | Swap the endpoints of the second segment. |

---

# Angle Congruence

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `AngleCongruentReverse` | `A B C D E F` | `∠ABC ≅ ∠DEF ⇒ ∠CBA ≅ ∠FED` | Reversing both angles preserves congruence. |
| `VerticalAngles` | `C E D B F` | Vertical angles | Vertical angles are congruent. |

---

# Parallelism

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `ParallelSymmetry` | `A B C D` | `AB ∥ CD ⇒ CD ∥ AB` | Parallelism is symmetric. |
| `ParallelSwapFirstLine` | `A B C D` | `AB ∥ CD ⇒ BA ∥ CD` | Reverse the first line. |
| `ParallelSwapSecondLine` | `A B C D` | `AB ∥ CD ⇒ AB ∥ DC` | Reverse the second line. |
| `ParallelCollinearLeft` | `A B C D E` | `AB ∥ DE`, `C ∈ AB ⇒ CB ∥ DE` | Replace one endpoint by a collinear point. |
| `collinear_parallel_trans` | `A B C D E` | Collinear substitution | Parallelism under collinear substitution. |
| `parallel_from_equal_angles` | `A C D B E F` | Equal angles ⇒ parallel | Criterion for parallel lines from equal angles. |

---

# Triangle Congruence

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `TriangleCongruenceResult` | `A B C D E F` | SAS conclusions | Structure collecting all consequences of SAS. |
| `SAS` | `A B C D E F` | SAS | Side-Angle-Side congruence criterion. |
| `TriangleCongruentFromSAS` | `A B C D E F` | SAS | Alternative SAS interface. |

---

# Parallelograms

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `OnePairParallelCongruent` | `A B C D` | `AD ∥ BC`, `AD ≅ BC` | One pair of opposite sides is parallel and congruent. |
| `OnePairParallelCongruentCriterion` | `A B C D` | one pair parallel + congruent ⇒ parallelogram | Recognition criterion for parallelograms. |
| `ParallelogramOppositeSidesParallel` | `A B C D` | parallelogram ⇒ opposite sides parallel | Basic property of parallelograms. |
| `ParallelogramOppositeSidesCongruent` | `A B C D` | parallelogram ⇒ opposite sides congruent | Basic property of parallelograms. |
| `ParallelogramDiagonals` | `A B C D M` | diagonals bisect each other | The diagonals of a parallelogram bisect each other. |

---

# Auxiliary Axioms

| Lean Declaration | Arguments | Geometry | Meaning |
|------------------|-----------|----------|---------|
| `ExtendSegment` | `A B` | Extend segment | Construction of a point extending a segment. |
| `IntersectionOnSameLine` | `A G P B C D` | Transfer of intersection | Intersection remains valid after replacing one point by a collinear point. |
| `congruent_transitivity` | `A D C B F` | Congruence transitivity | Transitivity of segment congruence. |
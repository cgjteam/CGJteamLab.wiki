# Geometry Library

The `GeometryBase` module defines the core interface of the geometry library.

Its purpose is to provide a small, reusable collection of primitive geometric relations, derived definitions, and fundamental theorems upon which higher-level developments can be built.

The library is organized into the following sections.

---

# Primitive Relations

The primitive relations of the geometry.

| Relation | Meaning |
|----------|---------|
| `Collinear` | Three points are collinear. |
| `Parallel` | Two lines are parallel. |
| `Congruent` | Two segments are congruent. |
| `AngleCongruent` | Two angles are congruent. |

---

# Derived Definitions

Definitions built from the primitive relations.

| Definition | Geometry | Meaning |
|------------|----------|---------|
| `IsMidpoint` | `Col(A,M,B)`, `AM ≅ MB` | `M` is the midpoint of segment `AB`. |
| `IsIntersection` | `P ∈ AB`, `P ∈ CD` | `P` is the intersection of two lines. |
| `IsMedian` | `M` midpoint of `BC` | `AM` is a median of triangle `ABC`. |
| `OppositeSidesParallel` | `AB ∥ CD`, `BC ∥ AD` | Opposite sides are parallel. |
| `OppositeSidesCongruent` | `AB ≅ CD`, `BC ≅ AD` | Opposite sides are congruent. |
| `IsParallelogram` | Opposite sides parallel | Definition of a parallelogram. |

---

# Basic Theorems

The first theorems proved directly from the definitions.

| Theorem | Geometry | Meaning |
|----------|----------|---------|
| `midpoint_collinear` | midpoint ⇒ collinear | Every midpoint is collinear with the endpoints. |
| `MidpointMedian` | midpoint ⇒ median | Every midpoint determines a median. |

---

# Collinearity

Elementary properties of collinear points.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `CollinearSymmetry` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |
| `CollinearRotate` | `Col(A,B,C) ⇒ Col(A,C,B)` | Cyclic permutation preserves collinearity. |
| `CollinearTrans` | Two collinear relations with a common line | Transitivity of collinearity. |

---

# Congruence

Elementary properties of segment congruence.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `CongruentSymmetry` | `AB ≅ CD ⇒ CD ≅ AB` | Symmetry of congruence. |
| `CongruentReverseFirst` | `AB ≅ CD ⇒ BA ≅ CD` | Reverse the first segment. |
| `CongruentReverseBoth` | `AB ≅ CD ⇒ BA ≅ DC` | Reverse both segments. |
| `CongruentSwapSecond` | `AB ≅ CD ⇒ AB ≅ DC` | Reverse the second segment. |

---

# Angle Congruence

Elementary properties of angle congruence.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `AngleCongruentReverse` | `∠ABC ≅ ∠DEF ⇒ ∠CBA ≅ ∠FED` | Reversing both angles preserves congruence. |
| `VerticalAngles` | Vertical angles | Vertical angles are congruent. |

---

# Parallelism

Elementary properties of parallel lines.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `ParallelSymmetry` | `AB ∥ CD ⇒ CD ∥ AB` | Symmetry of parallelism. |
| `ParallelSwapFirstLine` | `AB ∥ CD ⇒ BA ∥ CD` | Reverse the first line. |
| `ParallelSwapSecondLine` | `AB ∥ CD ⇒ AB ∥ DC` | Reverse the second line. |
| `ParallelCollinearLeft` | Replace one endpoint by a collinear point | Parallelism is preserved. |
| `collinear_parallel_trans` | Collinear substitution | Parallelism is preserved under collinear substitution. |
| `parallel_from_equal_angles` | Equal corresponding angles | Criterion for parallel lines. |

---

# Triangle Congruence (SAS)

The Side-Angle-Side congruence principle.

| Declaration | Meaning |
|-------------|---------|
| `TriangleCongruenceResult` | Structure collecting the six conclusions of the SAS theorem. |
| `SAS` | Side-Angle-Side congruence criterion. |
| `TriangleCongruentFromSAS` | Alternative interface to the SAS criterion. |

---

# One Parallel Side + One Congruent Side

Recognition criterion used for parallelograms.

| Declaration | Meaning |
|-------------|---------|
| `OnePairParallelCongruent` | One pair of opposite sides is both parallel and congruent. |
| `OnePairParallelCongruentCriterion` | Such a quadrilateral is a parallelogram. |

---

# Parallelograms

Basic properties of parallelograms.

| Declaration | Meaning |
|-------------|---------|
| `ParallelogramOppositeSidesParallel` | Opposite sides are parallel. |
| `ParallelogramOppositeSidesCongruent` | Opposite sides are congruent. |
| `ParallelogramDiagonals` | The diagonals bisect each other. |

---

# Auxiliary Axioms

Auxiliary construction principles used by the library.

| Declaration | Meaning |
|-------------|---------|
| `ExtendSegment` | Segment extension construction. |
| `IntersectionOnSameLine` | Preservation of an intersection under collinear substitution. |
| `congruent_transitivity` | Transitivity of segment congruence. |
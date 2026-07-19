# Hilbert Incidence Layer

The `HilbertAxioms` module introduces the first axiomatic layer of the Geometry library.

Its purpose is to replace primitive collinearity by an incidence-based definition while preserving the public interface of the geometry library. The module provides the minimal logical infrastructure required to derive elementary properties of collinear points from point-line incidence.

The library is organized into the following sections.

---

# Primitive Objects

The primitive geometric objects introduced by the geometry kernel.

| Object | Meaning |
|--------|---------|
| `Point` | Primitive point type. |
| `Line` | Primitive line type. |

---

# Primitive Relations

The primitive incidence relation.

| Relation | Meaning |
|----------|---------|
| `OnLine` | Point `A` is incident with line `l`. |

---

# Derived Definitions

Definitions built directly from the primitive incidence relation.

| Definition | Geometry | Meaning |
|------------|----------|---------|
| `PrimCollinear` | `∃ l, OnLine A l ∧ OnLine B l ∧ OnLine C l` | Three points are collinear whenever they are incident with a common line. |

---

# Constructors

Basic constructors and eliminators for incidence-based collinearity.

| Declaration | Meaning |
|-------------|---------|
| `PrimCollinear.mk` | Constructs a proof of collinearity from a witnessing line. |
| `PrimCollinear.exists_line` | Extracts the witnessing line from a proof of collinearity. |

---

# Collinearity

Elementary properties proved directly from the definition of `PrimCollinear`.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `PrimCollinearRotate` | `Col(A,B,C) ⇒ Col(A,C,B)` | Rotation preserves collinearity. |
| `PrimCollinearSwap` | `Col(A,B,C) ⇒ Col(B,A,C)` | Swapping the first two points preserves collinearity. |
| `PrimCollinearCycle` | `Col(A,B,C) ⇒ Col(B,C,A)` | Cyclic permutation preserves collinearity. |
| `PrimCollinearSymm` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |

---

# Relation to GeometryBase

The incidence layer provides the logical foundation of `GeometryBase`.

| GeometryBase | Hilbert Incidence Layer | Meaning |
|--------------|-------------------------|---------|
| Primitive relation `Collinear` | Derived definition `PrimCollinear` | Collinearity is defined from incidence rather than introduced as a primitive relation. |
| `CollinearRotate` | `PrimCollinearRotate` | Rotation becomes a theorem instead of a primitive assumption. |
| `CollinearSymmetry` | `PrimCollinearSymm` | Symmetry is proved directly from the existential definition. |
| Primitive ternary relation | Primitive binary incidence relation | The logical kernel is reduced by replacing a primitive relation with a derived definition. |

---

# Library Architecture

The incidence layer forms the foundation of the synthetic geometry library.

```
GeometryCore
        ↓
HilbertAxioms
        ↓
GeometryBase
        ↓
MidsegmentParallel
        ↓
FinlayProof
```

The public API exposed by `GeometryBase` remains unchanged, allowing higher-level developments to compile without modification.

---

# Mathematical Commentary

Classical axiomatic geometry distinguishes between primitive and derived concepts. In Hilbert's incidence axioms, the primitive notions are points, lines and the incidence relation between them. Collinearity is not introduced as an independent primitive predicate; instead, it is defined by the existence of a line incident with the given points.

The `HilbertAxioms` module follows this mathematical viewpoint. Rather than assuming a primitive ternary relation for collinearity, it derives collinearity from the primitive incidence relation `OnLine`. As a consequence, elementary properties such as symmetry, cyclic permutation and rotation become ordinary Lean theorems obtained by unpacking the witnessing line.

From the perspective of formalization, this represents a reduction of the logical kernel of the geometry library. A primitive geometric relation has been replaced by a derived definition while preserving the external interface expected by `GeometryBase` and the complete formalization of Finlay's proof. This demonstrates that the incidence layer is sufficient to support the current synthetic development without introducing additional primitive assumptions.

---

# Future Development

The current module establishes only the incidence interface and the basic theory of collinearity.

Future work will extend this layer with additional Hilbert-style axiom classes, including order, betweenness and congruence, providing a progressively richer axiomatic foundation while maintaining compatibility with the existing Geometry library.
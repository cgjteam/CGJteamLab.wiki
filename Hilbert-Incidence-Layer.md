# Hilbert Incidence Layer

The `HilbertAxioms` module introduces the incidence layer of the Geometry library.

Its purpose is to replace primitive collinearity with an incidence-based definition while preserving the public interface used by higher-level developments. Instead of assuming a primitive ternary relation for collinearity, the module derives it from a primitive point-line incidence relation.

This refactoring reduces the logical kernel of the library while remaining fully compatible with the existing synthetic geometry modules.

The library is organized into the following sections.

---

# Motivation

The original version of the Geometry library contained a primitive ternary relation

```lean
Collinear : Point → Point → Point → Prop
```

Although convenient, this relation hides a more fundamental geometric concept: three points are collinear because they lie on a common line.

The Hilbert Incidence Layer makes this dependency explicit by introducing a primitive point-line incidence relation. Collinearity then becomes a derived notion rather than an independent primitive predicate.

Besides being mathematically more natural, this approach allows elementary properties of collinearity to be proved directly from the definition instead of being introduced as separate axioms.

---

# Mathematical Background

In Hilbert's incidence geometry the primitive notions are

- points,
- lines,
- incidence between a point and a line.

Collinearity is not primitive. Instead,

```
A, B and C are collinear

        if and only if

there exists a line l such that

A ∈ l
B ∈ l
C ∈ l
```

The Lean definition follows this mathematical idea directly.

```lean
PrimCollinear Geo A B C :=
  ∃ l : Geo.Line,
    OnLine A l ∧
    OnLine B l ∧
    OnLine C l
```

Once this definition is available, many familiar properties of collinearity become immediate consequences of the common witnessing line.

---

# Design Philosophy

The Hilbert Incidence Layer illustrates the general design philosophy of the Geometry library.

Whenever possible,

- primitive notions are replaced by derived definitions,
- elementary axioms are replaced by Lean theorems,
- the logical kernel is reduced,
- higher-level modules remain unchanged.

The objective is not to change the mathematical interface of the library, but to simplify its logical foundations.

---

# Primitive Objects

The primitive geometric objects.

| Object | Meaning |
|--------|---------|
| `Point` | Primitive point type. |
| `Line` | Primitive line type. |

---

# Primitive Relations

The primitive incidence relation.

| Relation | Geometry | Meaning |
|----------|----------|---------|
| `OnLine (A l)` | `A ∈ l` | Point `A` is incident with line `l`. |

Unlike the previous version of the library, collinearity is not introduced as a primitive relation.

---

# Derived Definitions

Definitions built directly from incidence.

| Definition | Geometry | Meaning |
|------------|----------|---------|
| `PrimCollinear (A B C)` | `∃ l, A ∈ l ∧ B ∈ l ∧ C ∈ l` | Three points are collinear iff there exists a common incident line. |

This definition captures the mathematical meaning of collinearity directly from incidence.

---

# Constructors

Introduction and elimination principles for `PrimCollinear`.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `PrimCollinear.mk (A B C l)` | `A ∈ l ∧ B ∈ l ∧ C ∈ l ⇒ PrimCollinear(A,B,C)` | Builds a proof of collinearity from a common incident line. |
| `PrimCollinear.exists_line (A B C)` | `PrimCollinear(A,B,C) ⇒ ∃ l, A ∈ l ∧ B ∈ l ∧ C ∈ l` | Extracts the witnessing line from a proof of collinearity. |

These declarations provide the natural introduction and elimination rules associated with the existential definition of collinearity.

---

# Collinearity

Elementary properties proved directly from the definition of `PrimCollinear`.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `PrimCollinearRotate (A B C)` | `Col(A,B,C) ⇒ Col(A,C,B)` | Rotation preserves collinearity. |
| `PrimCollinearSwap (A B C)` | `Col(A,B,C) ⇒ Col(B,A,C)` | Swapping the first two points preserves collinearity. |
| `PrimCollinearCycle (A B C)` | `Col(A,B,C) ⇒ Col(B,C,A)` | Cyclic permutation preserves collinearity. |
| `PrimCollinearSymm (A B C)` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |

Each theorem is obtained by reusing the same witnessing line appearing in

```
PrimCollinear(A,B,C)

      =
∃ l,
A ∈ l ∧
B ∈ l ∧
C ∈ l
```

Only the order of the incidence hypotheses changes. No additional geometric axioms are required.

---

# Relation to GeometryBase

The incidence layer provides the logical foundation for `GeometryBase`.

| GeometryBase | Hilbert Incidence Layer | Meaning |
|--------------|-------------------------|---------|
| Primitive `Collinear` | Derived `PrimCollinear` | Collinearity becomes a derived geometric notion. |
| `CollinearRotate` | `PrimCollinearRotate` | Derived directly from incidence. |
| `CollinearSymmetry` | `PrimCollinearSymm` | Derived directly from incidence. |
| Primitive ternary relation | Primitive binary incidence relation | Simpler logical kernel. |

From the user's perspective the Geometry library still provides the familiar notion of collinearity.

Internally, however, the logical dependency becomes

```
OnLine
      ↓
PrimCollinear
      ↓
Rotate
Swap
Cycle
Symm
      ↓
GeometryBase
```

The higher layers therefore depend only on the primitive incidence relation, while collinearity itself is recovered as an ordinary mathematical definition.

---

# Library Architecture

The current dependency structure is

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

The Hilbert Incidence Layer forms the bridge between the primitive geometry kernel and the synthetic geometry developed in the higher modules.

---

# Discussion

The Hilbert Incidence Layer represents the first architectural refactoring of the Geometry library.

Rather than introducing new mathematical results, it reorganizes the logical structure of the project. A primitive geometric relation has been replaced by an equivalent mathematical definition, while preserving the complete formal development built on top of it.

This module also illustrates a general methodology that will guide future development of the library: whenever possible, primitive notions should be replaced by formally justified definitions, allowing elementary geometric properties to be established as Lean theorems rather than assumed as axioms.

The incidence layer is the first completed example of this methodology.
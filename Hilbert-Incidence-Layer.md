# Hilbert Incidence Layer

The `HilbertAxioms` module introduces the first axiomatic layer of the Geometry library.

Its primary purpose is to separate primitive geometric notions from derived concepts by introducing an explicit point-line incidence relation. Instead of treating collinearity as a primitive relation, the library derives it from incidence in the spirit of Hilbert's axioms.

This refactoring reduces the logical kernel of the library while preserving the public API used by higher-level developments. Existing modules such as `GeometryBase`, `MidsegmentParallel`, and `FinlayProof` continue to work without modification.

The library is organized into the following sections.

---

# Motivation

The original version of the Geometry library contained a primitive ternary relation

```lean
Collinear : Point → Point → Point → Prop
```

Although convenient, this relation hides a more fundamental geometric concept: three points are collinear because they lie on a common line.

The Hilbert Incidence Layer makes this structure explicit by introducing a primitive point-line incidence relation. Collinearity then becomes a derived notion rather than an independent primitive predicate.

Besides being mathematically more natural, this approach allows elementary properties of collinearity to be proved directly from the definition instead of being introduced as separate axioms.

---

# Mathematical Background

In Hilbert's incidence axioms, the primitive concepts are

- points,
- lines,
- incidence between a point and a line.

Collinearity is not a primitive notion. It is defined by the existence of a line containing the three points.

This idea is captured directly in Lean by

```lean
PrimCollinear A B C :=
  ∃ l,
    OnLine A l ∧
    OnLine B l ∧
    OnLine C l
```

Once collinearity is defined in this way, elementary properties such as symmetry, rotation and cyclic permutation become immediate consequences of the existential witness.

---

# Design Philosophy

The Hilbert Incidence Layer illustrates the general design philosophy of the Geometry library.

Whenever possible,

- primitive notions are replaced by derived definitions,
- auxiliary axioms are replaced by formal Lean proofs,
- the logical kernel is reduced,
- the external API remains unchanged.

This approach keeps the foundations of the library as small as possible while preserving compatibility with existing developments.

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

| Relation | Meaning |
|----------|---------|
| `OnLine` | Point `A` is incident with line `l`. |

Unlike the previous version of the library, collinearity is **not** introduced as a primitive relation.

---

# Derived Definitions

Definitions built directly from incidence.

| Definition | Geometry | Meaning |
|------------|----------|---------|
| `PrimCollinear` | `∃ l, OnLine A l ∧ OnLine B l ∧ OnLine C l` | Three points are collinear iff they lie on a common line. |

This definition becomes the logical foundation of the public `Collinear` relation used throughout the Geometry library.

---

# Constructors

Basic constructors associated with incidence-based collinearity.

| Declaration | Meaning |
|-------------|---------|
| `PrimCollinear.mk` | Constructs a proof of collinearity from a witnessing line. |
| `PrimCollinear.exists_line` | Extracts the witnessing line from a proof of collinearity. |

Together these declarations provide the introduction and elimination principles for `PrimCollinear`.

---

# Collinearity

Elementary properties proved directly from the definition.

| Declaration | Geometry | Meaning |
|-------------|----------|---------|
| `PrimCollinearRotate` | `Col(A,B,C) ⇒ Col(A,C,B)` | Rotation preserves collinearity. |
| `PrimCollinearSwap` | `Col(A,B,C) ⇒ Col(B,A,C)` | Swapping the first two points preserves collinearity. |
| `PrimCollinearCycle` | `Col(A,B,C) ⇒ Col(B,C,A)` | Cyclic permutation preserves collinearity. |
| `PrimCollinearSymm` | `Col(A,B,C) ⇒ Col(C,B,A)` | Reversing the order preserves collinearity. |

Unlike the original library, these are no longer primitive assumptions. They are ordinary Lean theorems obtained by unpacking the common incident line.

---

# Relation to GeometryBase

The incidence layer provides the logical foundation of `GeometryBase`.

| GeometryBase | Hilbert Incidence Layer | Meaning |
|--------------|-------------------------|---------|
| Primitive `Collinear` relation | Derived `PrimCollinear` | Collinearity is defined from incidence. |
| `CollinearRotate` | `PrimCollinearRotate` | Derived theorem. |
| `CollinearSymmetry` | `PrimCollinearSymm` | Derived theorem. |
| Primitive ternary predicate | Primitive binary incidence relation | Simpler logical kernel. |

From the perspective of users of the Geometry library, nothing changes. Existing proofs continue to use the familiar `Collinear` interface.

Internally, however, the logical foundations become closer to classical axiomatic geometry.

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

The Hilbert Incidence Layer serves as the bridge between the primitive geometry kernel and the higher-level synthetic developments.

---

# Discussion

The introduction of the Hilbert Incidence Layer represents the first architectural refactoring of the Geometry library.

Rather than adding new mathematical results, it reorganizes the logical foundations of the project. A primitive geometric relation has been replaced by a mathematically equivalent derived definition, while preserving every higher-level formal development.

This demonstrates a methodology that will guide future development of the library: whenever possible, primitive notions should be replaced by formally justified definitions, and axioms should be replaced by Lean theorems.

The incidence layer is the first completed example of this methodology.
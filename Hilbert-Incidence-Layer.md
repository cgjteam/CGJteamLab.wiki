# Hilbert Incidence Layer

The Hilbert Incidence Layer introduces a new logical foundation for the Geometry library.

Its primary goal is to separate primitive geometric objects from derived geometric concepts by replacing primitive collinearity with an incidence-based definition inspired by Hilbert's axioms.

---

# Motivation

The original version of the library treated collinearity as a primitive relation stored directly in the geometry object.

```lean
structure Geo where
  Point : Type u
  Collinear : Point -> Point -> Point -> Prop
```

Although convenient, this design merged two different logical levels.

From the viewpoint of axiomatic geometry, points and lines are primitive objects, while collinearity is a derived notion stating that three points belong to the same line.

The purpose of this refactoring was to make this distinction explicit.

---

# Geometry Core

The geometry kernel was simplified to contain only primitive geometric objects.

```lean
structure Geo where
  Point : Type u
  Line  : Type u
```

No geometric relations are built directly into the core structure.

The Geometry Core now serves only as the minimal container for primitive objects.

---

# Primitive Incidence

The incidence relation is introduced through a typeclass.

```lean
class HilbertIncidence where
  OnLine :
    Geo.Point ->
    Geo.Line ->
    Prop
```

This relation becomes the only primitive geometric relation required for the incidence layer.

Different models of geometry may provide different implementations of this class.

---

# Defining Collinearity

Collinearity is no longer primitive.

Instead it is defined as the existence of a line passing through the three points.

```lean
def PrimCollinear
    [HilbertIncidence Geo]
    (A B C : Geo.Point) : Prop :=
  ∃ l : Geo.Line,
    OnLine A l ∧
    OnLine B l ∧
    OnLine C l
```

The public interface continues to expose

```lean
Collinear Geo A B C
```

which is now simply an abbreviation for the incidence-based definition.

This preserves backward compatibility for all existing developments.

---

# Derived Properties

Several properties that were previously postulated as axioms are now ordinary Lean theorems.

Examples include

- symmetry of collinearity,
- cyclic permutation,
- rotation,
- existence of a witnessing line.

These theorems are obtained directly from the existential definition of collinearity and therefore no longer need to be assumed.

---

# Library Architecture

The current logical structure of the project is

```
GeometryCore
        ↓
HilbertAxioms
        ↓
GeometryBase
        ↓
Synthetic Geometry
```

where

- `GeometryCore` defines primitive objects,
- `HilbertAxioms` introduces primitive incidence,
- `GeometryBase` defines derived concepts and reusable interfaces,
- higher layers contain synthetic geometry and formal proofs.

---

# Migration

The incidence refactoring required migration of the complete dependency chain.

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

After adapting the interfaces, the complete formal verification of Finlay's proof compiled successfully on the new architecture.

No mathematical arguments required modification.

Only the logical organization of the library changed.

---

# Significance

This is the first architectural refactoring of the project.

Instead of adding new mathematical results, it reduces the logical kernel of the Geometry library while preserving all existing formal developments.

The refactoring demonstrates that the public API can remain stable even when the underlying logical foundations become simpler.

---

# Future Work

The incidence layer establishes the methodology for future development.

The long-term objective is to continue replacing temporary axioms with formally verified Lean theorems derived from increasingly smaller collections of primitive assumptions.

Rather than constructing a new axiomatic geometry from scratch, the project studies the minimal logical dependencies required by classical synthetic proofs and gradually rebuilds the library around those dependencies.
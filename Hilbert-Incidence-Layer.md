# Hilbert Incidence Layer

The Hilbert Incidence Layer provides the logical foundation for incidence geometry within the CGJteam Geometry Library.

Its purpose is to separate primitive geometric objects from derived geometric concepts by introducing a dedicated incidence layer based on Hilbert's incidence axioms.

---

# Design Goals

The incidence layer has three primary objectives.

- Minimize the logical kernel of the geometry library.
- Replace primitive geometric relations with formal definitions whenever possible.
- Preserve backward compatibility of the public geometry API.

The incidence layer is intentionally independent of metric concepts such as congruence, angles or distances.

---

# Geometry Core

The geometry kernel contains only primitive geometric objects.

```lean
structure Geo where
  Point : Type u
  Line  : Type u
```

No geometric relations are built into the core.

---

# Primitive Incidence

Incidence is introduced by the typeclass

```lean
class HilbertIncidence where
  OnLine :
    Geo.Point ->
    Geo.Line ->
    Prop
```

Different geometric models may provide different implementations of this interface.

---

# Derived Collinearity

Collinearity is defined from incidence.

```lean
def PrimCollinear
    [HilbertIncidence Geo]
    (A B C : Geo.Point) : Prop :=
  ∃ l : Geo.Line,
    OnLine A l ∧
    OnLine B l ∧
    OnLine C l
```

The Geometry Library exposes

```lean
Collinear Geo A B C
```

as the public interface.

Internally this is an abbreviation for the incidence-based definition.

---

# Derived Theorems

The following properties are now proved instead of assumed.

- symmetry
- cyclic permutation
- rotation
- existence of a witnessing line

These results follow directly from the existential definition of collinearity.

---

# Current Architecture

The logical architecture is currently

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
- `HilbertAxioms` defines primitive incidence,
- `GeometryBase` introduces reusable geometric concepts,
- higher layers contain synthetic geometry and formal proofs.

---

# Current Status

The incidence layer has been fully integrated into the existing project.

The migration has been completed for

- GeometryCore
- HilbertAxioms
- GeometryBase
- MidsegmentParallel
- FinlayProof

The complete Finlay formalization compiles on top of the new incidence architecture.

---

# Future Development

The Hilbert Incidence Layer is the first step toward a fully layered axiomatic geometry library.

Future work will extend this approach to

- order axioms,
- betweenness,
- congruence,
- parallelism,
- transformations,

while preserving the public API of the Geometry Library.
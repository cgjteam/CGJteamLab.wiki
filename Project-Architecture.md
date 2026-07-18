# Project Architecture

The CGJteam Lab project is organized as a layered Lean 4 library for synthetic Euclidean geometry.

The architecture separates primitive assumptions, geometric definitions, reusable theorems and complete formal proofs.

The objective is to build a reusable mathematical infrastructure rather than a collection of isolated formalizations.

---

## Architecture Overview

The project is organized into four logical layers.

```
Applications
    ↑
Formal Proofs
    ↑
Geometry Theorems
    ↑
Geometric Definitions
    ↑
Primitive Geometry
```

Each layer depends only on the layers below it.

---

## Primitive Geometry

The lowest layer defines the primitive objects and relations.

Typical examples include

- Point
- Collinear
- Parallel
- Congruent
- Between

These concepts form the axiomatic foundation of the library.

---

## Geometric Definitions

More complex geometric objects are defined from primitive relations.

Examples include

- Midpoint
- Median
- Parallelogram

Definitions contain no mathematical proofs.

They simply introduce reusable geometric concepts.

---

## Geometry Theorems

This layer contains reusable mathematical results.

Examples include

- Midsegment Theorem
- Properties of Parallelograms
- Collinearity lemmas
- Congruence lemmas

Theorems are intended to be independent whenever possible so they can be reused in future developments.

---

## Formal Proofs

The highest mathematical layer contains complete formal proofs.

Current examples include

- Ian Finlay's proof of the concurrency of triangle medians.

These proofs are viewed as applications of the lower-level geometry library rather than components of the library itself.

---

## Refactoring Strategy

The architecture is designed for continuous evolution.

Whenever possible,

- axioms are replaced by formal proofs;
- large proofs are decomposed into reusable lemmas;
- compatibility with existing developments is preserved.

This strategy allows the library to grow without breaking previously verified results.

---

## Design Philosophy

The project deliberately separates

- mathematical concepts,
- mathematical theorems,
- complete formal proofs.

This separation improves modularity, encourages reuse, and simplifies future formal developments.

The long-term objective is a geometry library whose mathematical infrastructure can support many independent formal proofs beyond the original Finlay case study.
# Geometry Library

The CGJteam Lab Geometry Library is a Lean 4 library for formal synthetic Euclidean geometry.

Its primary objective is not merely to formalize individual theorems, but to provide a reusable collection of geometric definitions, lemmas and theorems that can serve as infrastructure for larger formal developments.

Unlike many geometry formalizations, the project is developed incrementally. New mathematical results are introduced only when required by concrete formal proofs, and every new component is intended to remain reusable.

---

## Design Principles

The library follows several guiding principles.

- minimal primitive assumptions;
- reusable definitions and lemmas;
- modular organization;
- compatibility during refactoring;
- gradual elimination of axioms.

Whenever possible, axioms are replaced by formally verified theorems without changing the public interface of the library.

---

## Current Structure

The library is organized into independent modules.

### Core Geometry

Contains the primitive geometric objects and relations.

Examples include

- Point
- Collinear
- Parallel
- Congruent
- Between

---

### Derived Definitions

Higher-level geometric concepts built from primitive relations.

Examples include

- IsMidpoint
- IsMedian
- IsParallelogram

---

### Theorem Modules

Mathematical results are grouped into dedicated modules.

Current examples include

- Midsegment Theorem
- Parallelogram properties
- Finlay proof components

Future modules will cover additional topics as the library grows.

---

## Refactoring Strategy

The library is currently evolving from an axiomatic framework toward a fully verified formal development.

The adopted workflow is

1. identify an axiom,
2. develop a formal proof,
3. introduce only the necessary auxiliary lemmas,
4. preserve the existing API,
5. remove the axiom.

This strategy allows the library to remain stable while continuously reducing its axiomatic core.

---

## Current Status

The first axiom has already been successfully eliminated.

Further refactoring will continue using the same methodology.

The long-term objective is a reusable Lean 4 geometry library supported by the smallest possible collection of primitive assumptions.

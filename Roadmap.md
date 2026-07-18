# Roadmap

The CGJteam Lab project is developed incrementally.

Rather than following a fixed schedule, the project progresses through successive stages in the construction of a reusable geometry library.

---

## Stage 1 — Foundations

**Status:** In Progress

Current work focuses on establishing the core infrastructure of the library.

Objectives include

- primitive geometric definitions;
- reusable geometric predicates;
- basic congruence lemmas;
- collinearity infrastructure;
- parallelism infrastructure.

---

## Stage 2 — Removing Temporary Axioms

**Status:** In Progress

Temporary axioms introduced during the early stages of the project are gradually replaced by formally verified theorems.

Each replacement follows the same workflow:

- develop a formal proof;
- introduce only the necessary auxiliary lemmas;
- preserve backward compatibility;
- remove the corresponding axiom;
- verify the complete library.

The elimination of `MidsegmentTheorem` marks the completion of the first successful step of this process.

---

## Stage 3 — Geometry Library

**Status:** Planned

The library will be expanded into a reusable collection of synthetic geometry modules.

Planned topics include

- triangle geometry;
- parallelograms;
- similarity;
- affine constructions;
- incidence geometry.

The objective is to minimize duplication and maximize theorem reuse.

---

## Stage 4 — Formal Proof Collection

**Status:** Planned

The geometry library will serve as the foundation for complete formal proofs.

The first major case study is Ian Finlay's proof of the concurrency of triangle medians.

Future case studies will demonstrate the applicability of the same library to independent geometric results.

---

## Stage 5 — Library Refinement

**Status:** Planned

As the library grows, emphasis will shift toward

- simplification;
- modularity;
- improved naming;
- dependency reduction;
- API stabilization.

The objective is to transform the evolving development into a coherent long-term library.

---

## Long-Term Vision

The long-term objective is a Lean 4 library for synthetic Euclidean geometry built upon a minimal collection of primitive assumptions and an extensive hierarchy of formally verified theorems.

Beyond formal verification, the project aims to document the entire engineering process of constructing such a library, making both the mathematics and the development methodology accessible to future contributors.
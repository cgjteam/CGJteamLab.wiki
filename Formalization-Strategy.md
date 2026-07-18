# Formalization Strategy

The CGJteam Lab project follows an incremental approach to formalizing synthetic Euclidean geometry.

The objective is not to formalize an existing textbook from beginning to end, but to develop a reusable geometry library driven by concrete mathematical problems.

Every new definition, lemma and theorem is introduced because it is required by an actual formal proof.

---

## Guiding Principles

The project is based on several principles.

- formalize only what is needed;
- keep the primitive assumptions as small as possible;
- maximize reusability;
- preserve compatibility during refactoring;
- document every important development step.

---

## Problem-Driven Development

The project begins with a complete mathematical proof rather than with a complete axiom system.

A concrete theorem determines which geometric concepts are required.

Only those concepts are introduced into the library.

This process naturally reveals the true logical dependencies of the proof.

---

## Incremental Library Construction

Library development proceeds in small verified steps.

A typical workflow is

1. identify the next mathematical dependency;
2. introduce the required definition;
3. prove the necessary auxiliary lemmas;
4. establish the target theorem;
5. reuse the theorem in higher-level developments.

Each completed step becomes part of the reusable geometry library.

---

## Eliminating Axioms

Initially, some geometric results may appear as temporary axioms.

These axioms are not regarded as permanent components of the library.

Whenever a formal proof becomes available, the corresponding axiom is removed.

The replacement follows a systematic procedure:

1. develop a formal proof;
2. introduce only the minimal auxiliary lemmas;
3. preserve the existing public API;
4. replace the axiom by the proved theorem;
5. verify the entire project by recompilation.

This methodology allows the axiomatic core of the library to decrease continuously.

---

## Separation of Concerns

The project distinguishes between four different kinds of mathematical objects.

- primitive assumptions;
- geometric definitions;
- reusable theorems;
- complete formal proofs.

Maintaining this separation improves modularity and simplifies future extensions of the library.

---

## Documentation

Every significant stage of the project is documented.

The documentation consists of

- project logs,
- technical notes,
- mathematical discussions,
- architecture descriptions.

This documentation records not only the final results but also the reasoning behind important design decisions.

---

## Long-Term Vision

The long-term objective is a reusable Lean 4 geometry library supported by the smallest possible collection of primitive assumptions.

Rather than formalizing isolated theorems, the project aims to build a coherent mathematical infrastructure capable of supporting many independent developments in synthetic geometry.
# Roadmap

CGJteam Lab is an active research project.

The roadmap is not organized as a fixed sequence of implementation
stages. The project develops through the reconstruction, comparison, and
reduction of concrete formal proof routes.

The first major case study --- Ian Finlay's proof of the concurrency of
triangle medians --- has now been reconstructed through three different
foundations:

-   Hilbert,
-   Tarski,
-   Suppes.

Current work therefore focuses less on obtaining the first complete
proof and more on understanding and reducing the mathematical
infrastructure supporting these formalizations.

------------------------------------------------------------------------

## Current State

Three independent proof routes are available.

``` text
Hilbert  -> Midsegment -> Finlay
Tarski   -> Midsegment -> Finlay
Suppes   -> Midsegment -> Finlay
```

These routes share a high-level mathematical objective but differ
substantially in their foundations.

A small `Common` layer provides only representation-independent
infrastructure.

The project now uses these parallel developments to study:

-   logical dependencies,
-   interface design,
-   axiom reduction,
-   reusable geometric theories,
-   the relation between different axiomatic foundations.

------------------------------------------------------------------------

## Priority 1 --- Tarski Dependency Reduction

The current primary investigation is the reduction of the remaining
assumptions in the Tarski route.

The active `TarskiInterface` is audited against the actual dependency
path of `FinlayProofTarski`.

The workflow is:

1.  remove declarations not used by the active proof or its
    dependencies;
2.  isolate each surviving deferred assumption;
3.  identify its mathematical status;
4.  reconstruct it from the underlying Tarski theory when possible;
5.  distinguish neutral results from genuinely Euclidean dependencies.

Several assumptions have already been eliminated through this process.

The principal remaining problem concerns parallelogram recognition from
two pairs of opposite strict parallels.

This problem is being studied as part of the theory of Euclidean
parallelism rather than as an isolated interface lemma.

------------------------------------------------------------------------

## Priority 2 --- Euclidean Parallelism

The Tarski reduction has exposed a broader mathematical problem:
determining the precise role of the Euclidean parallel postulate in the
parallelogram theory required by Finlay's proof.

The next objectives are:

-   identify the exact parallel principle required by the remaining
    theorem;
-   locate the theorem within the classical theory of Tarski geometry;
-   distinguish neutral parallelism results from Euclidean consequences;
-   reconstruct the required theory in Lean with an explicit logical
    boundary.

The objective is not merely to eliminate a local axiom, but to represent
its correct mathematical provenance.

------------------------------------------------------------------------

## Priority 3 --- Suppes Dependency Reduction

The Suppes route is complete at the level required for the Finlay
reconstruction, but parts of its parallelism and parallelogram interface
remain exposed as theoretical assumptions.

Future work includes reconstruction of results corresponding to the
remaining Suppes affine theory, especially:

-   transitivity properties of `SuppesParallel`,
-   parallelogram recognition,
-   diagonal bisection and related affine consequences.

The existing Suppes development provides a stable high-level proof
against which these reductions can be tested.

------------------------------------------------------------------------

## Priority 4 --- Hilbert Maintenance and Derivation Record

The Hilbert route contains the most extensive derivation record in the
project.

Its immediate role is not large-scale reconstruction but maintenance:

-   keep the Hilbert derivation ledger synchronized with the Lean
    implementation;
-   preserve the neutral/Euclidean distinction;
-   simplify representation-level dependencies when they can be moved
    into `Common`;
-   avoid introducing duplicate geometric infrastructure.

Further Hilbert development should be driven by new proof requirements
rather than by an attempt to formalize the entire Hilbert system in
advance.

------------------------------------------------------------------------

## Priority 5 --- Common Infrastructure Audit

The `Common` layer remains deliberately small.

Future additions must satisfy a strict criterion: they must be
independent of the mathematical foundations of Hilbert, Tarski, and
Suppes.

The audit will continue when similar declarations appear across several
interfaces.

Possible outcomes are:

``` text
same representation property
        -> move to Common

same mathematical statement,
different foundational proof
        -> keep local
```

This distinction is central to maintaining the independence of the three
routes.

------------------------------------------------------------------------

## Priority 6 --- Documentation

The documentation is being reorganized to reflect the current
architecture.

The main tasks are:

-   maintain the project website as the chronological research record;
-   keep `Geometry.md` synchronized with the active library;
-   reorganize the Wiki around the current three-route architecture;
-   distinguish current reference material from historical
    documentation;
-   preserve detailed mathematical notes that remain useful
    independently of the current code structure.

Older documentation is not automatically deleted.

When it records an important stage of the project, it can be retained
explicitly as historical material.

------------------------------------------------------------------------

## Future Proof Case Studies

Finlay's theorem is the first comparative case study.

Additional classical synthetic proofs may be introduced when they
provide a useful test of the existing architecture or require genuinely
new reusable geometry.

New case studies should be selected for their ability to expose
mathematical structure, not simply to increase the number of formalized
theorems.

Possible future developments may investigate:

-   further triangle geometry,
-   affine constructions,
-   additional parallelogram theory,
-   intersections and concurrency,
-   relationships between neutral and Euclidean results.

These topics are research directions rather than fixed commitments.

------------------------------------------------------------------------

## Long-Term Direction

The long-term objective is a collection of reusable Lean theories for
synthetic geometry whose assumptions and dependencies are explicit.

The project does not seek to force Hilbert, Tarski, and Suppes into a
single foundational system.

Instead, it aims to understand how comparable synthetic mathematics
emerges from different foundations and which reusable structures can
legitimately be shared.

The architecture will therefore continue to evolve from formal proof
analysis rather than from a predetermined universal geometry design.

# Tarski Geometry and the Finlay Route

## Purpose

This page describes the current Tarski-based development in CGJteam Lab.

The Tarski route is an independent formalization of synthetic geometry
based on primitive betweenness and segment congruence. It does not
translate its proofs through the Hilbert foundation.

The route is also the current main experiment in dependency reduction:
temporary assumptions are traced through the actual proof of Finlay's
theorem and replaced by derived Tarski results whenever possible.

------------------------------------------------------------------------

## 1. Active Architecture

The current route is

``` text
TarskiCore
    |
    v
TarskiAxioms
    |
    v
TarskiInterface
    |
    v
MidSegmentTarski
    |
    v
FinlayProofTarski
```

`TarskiCore.lean` defines the primitive language inside the independent
Tarski namespace.

The route does not depend on `HilbertCore` or on the Hilbert axiom
classes.

An earlier experimental development translated Tarski data into shared
Hilbert-oriented machinery. That route is historical and is not part of
the current dependency chain.

------------------------------------------------------------------------

## 2. Primitive Language

The Tarski foundation is point-based.

Its central primitive relations are:

``` text
Between
Congruent
```

Higher geometric notions are reconstructed from these relations rather
than introduced as primitive objects.

In particular, the Tarski development defines or derives notions such
as:

``` text
TarskiCollinear
TarskiIsMidpoint
TarskiParallelogram
TarskiParallelStrict
```

This gives the route a substantially different internal structure from
both the Hilbert and Suppes developments.

------------------------------------------------------------------------

## 3. Axiom Hierarchy

The active hierarchy is

``` text
TarskiNeutral
      |
      v
TarskiPlane
      |
      v
TarskiEuclideanPlane
```

`TarskiNeutral` contains the neutral axioms used by the current
development, including the basic congruence, segment-construction,
five-segment, betweenness-identity, and Inner Pasch principles.

`TarskiPlane` adds the two-dimensional assumptions.

`TarskiEuclideanPlane` adds the Euclidean axiom.

Continuity is not currently part of the active hierarchy.

This separation is important because the current reduction work has
exposed questions about which results belong to neutral geometry and
which require a Euclidean parallel principle.

------------------------------------------------------------------------

## 4. TarskiInterface

`TarskiInterface.lean` is the main derived-theory layer.

It reconstructs the geometric language required by the higher-level
proofs from the primitive Tarski relations.

Schematically:

``` text
Between + Congruent
        |
        +--> collinearity
        |
        +--> midpoint
        |
        +--> strict parallelism
        |
        `--> parallelogram structure
```

The interface has been repeatedly audited against the real dependency
path of `FinlayProofTarski`.

The objective is not to accumulate every useful theorem of Tarski
geometry. The active interface is kept close to the mathematics actually
required by the present proof route.

------------------------------------------------------------------------

## 5. Midpoint and Parallelogram Representation

A distinctive feature of the Tarski route is the role of midpoint
structure.

`TarskiIsMidpoint` is expressed through betweenness and congruence.

`TarskiParallelogram` is organized through a common midpoint of the
diagonals.

Schematically:

``` text
there exists M
such that
M is midpoint of AC
and
M is midpoint of BD
        |
        v
TarskiParallelogram A B C D
```

This representation has an important consequence for Finlay's proof.

In a parallel-side representation of a parallelogram, diagonal bisection
is a separate theorem.

In the Tarski representation used here, the common diagonal midpoint is
already part of the parallelogram structure.

------------------------------------------------------------------------

## 6. The Tarski Midsegment Route

`MidSegmentTarski.lean` contains a genuinely Tarski-specific proof of
the Midsegment Theorem.

The proof does not reproduce the Hilbert argument based on SAS and equal
angles, and it does not use the Suppes midpoint algebra.

Its structure is instead based on central symmetry and strict
parallelism.

Schematically:

``` text
midpoints
   |
   v
symmetric point construction
   |
   v
congruence + strict parallelism
   |
   v
parallelogram cases
   |
   v
orientation elimination
   |
   v
opposite-side parallelism
   |
   v
collinearity transfer
   |
   v
Midsegment Theorem
```

This makes the Midsegment theorem a useful example of how the same
classical result acquires a different proof architecture when
reconstructed from a different foundation.

------------------------------------------------------------------------

## 7. Finlay's Proof

`FinlayProofTarski.lean` imports `MidSegmentTarski` directly.

At a high level the route is

``` text
Tarski Midsegment relations
        |
        v
two pairs of strict parallels
        |
        v
TarskiParallelogram
        |
        v
common diagonal midpoint
        |
        v
collinearity with the third median
```

The public proof has been reorganized so that auxiliary construction
details and non-equality facts do not appear as unnecessary hypotheses
in the final theorem.

The high-level Finlay argument is therefore structurally complete.

The remaining work lies below it, in the reduction of the general Tarski
results on which the proof depends.

------------------------------------------------------------------------

## 8. Dependency Reduction

The current Tarski work follows a dependency-driven reduction strategy.

For each surviving deferred assumption:

1.  identify its exact role in the active Finlay dependency graph;
2.  determine the corresponding mathematical theorem;
3.  inspect known Tarski proofs or formalizations when useful;
4.  list the immediate dependencies;
5.  reconstruct only the missing results required locally;
6.  replace the temporary axiom by a theorem;
7.  rebuild the complete development.

External developments such as GeoCoq are used as proof maps rather than
as architectures to be copied.

This approach keeps the local library small while still allowing the
mathematical provenance of a missing result to be reconstructed.

------------------------------------------------------------------------

## 9. Eliminating Deferred Assumptions

The dependency audit has already reduced the amount of temporary
infrastructure in the Tarski route.

Temporary interface layers have been removed, unused declarations have
been eliminated, and deferred midpoint results have been investigated
individually.

A midpoint assumption on the active dependency path was successfully
replaced by a formal derivation from the existing Tarski theory.

This confirms that some of the earlier interface debt represented
missing derived geometry rather than genuinely additional axiomatic
structure.

------------------------------------------------------------------------

## 10. Neutral and Euclidean Geometry

The reduction process has also exposed a more fundamental distinction.

Some remaining results are natural consequences of neutral Tarski
geometry.

Others involve the theory of parallel lines and cannot automatically be
classified as neutral merely because they are familiar Euclidean
theorems.

The current investigation therefore separates:

``` text
neutral Tarski geometry
        |
        v
derived neutral results

and

Euclidean parallel principle
        |
        v
Euclidean parallelism theory
```

The logical boundary between these layers is part of the research
problem.

------------------------------------------------------------------------

## 11. The Remaining Parallelism Problem

The principal remaining issue visible at the Finlay level is the
recognition of a parallelogram from two pairs of opposite strict
parallels.

Schematically:

``` text
AB || CD
BC || AD
        |
        v
TarskiParallelogram A B C D
```

The development currently exposes this through the
`parallelogram_of_two_parallel_pairs` recognition principle.

Unlike the midpoint assumptions already reduced, this result has been
identified as belonging to the broader theory of Euclidean parallelism.

Its reconstruction therefore requires more than local manipulation of
betweenness and congruence.

The current mathematical question is to determine the precise parallel
principle from which the required parallelogram theorem follows.

------------------------------------------------------------------------

## 12. Research Status

The Tarski route has passed through three stages:

``` text
construct the independent Tarski route
        |
        v
complete the high-level Finlay proof
        |
        v
reduce the remaining foundational dependencies
```

The first two stages are complete at the current architectural level.

The active research now concerns the third stage.

The objective is not simply to remove every occurrence of `axiom`, but
to classify each remaining assumption correctly and derive it from the
weakest appropriate Tarski foundation.

------------------------------------------------------------------------

## 13. Relation to the Other Routes

The Tarski route is intentionally independent from Hilbert and Suppes.

The comparison is made at the level of mathematical structure rather
than through a shared primitive geometry.

For the Midsegment Theorem:

``` text
Hilbert:
construction -> SAS -> equal angles -> parallelism

Suppes:
midpoint algebra -> primitive parallelogram -> parallelism

Tarski:
central symmetry -> congruence -> strict parallelism
```

For Finlay's proof, the Tarski definition of parallelogram makes the
common diagonal midpoint especially natural.

This is one of the clearest examples in the project of how a
foundational choice changes the internal organization of a classical
synthetic proof while preserving its high-level mathematical content.

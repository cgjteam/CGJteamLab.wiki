# Suppes Parallelism and Parallelogram Recognition

## Purpose

This page collects the mathematical material that emerged during the
Suppes-oriented reconstruction of Finlay's proof.

The research logs record when and why these results became necessary.
This page instead organizes them by mathematical subject.

The central problem is the relation between two descriptions of affine
geometry:

-   parallelism expressed through the derived relation `SuppesParallel`,
-   parallelograms expressed through `PrimParallelogram`, using midpoint
    structure.

The objective is to expose the reusable theory connecting these
descriptions.

This page describes the current mathematical structure of the Suppes
parallelism development. The chronological route by which these results
were discovered is preserved separately in the research logs.

------------------------------------------------------------------------

## 1. SuppesParallel

`SuppesParallel` is not a primitive relation of the Suppes system.

It is a derived geometric relation built from the midpoint, doubling,
collinearity, triangle, and primitive-parallelogram machinery.

Consequently, familiar properties of parallel segments are not
definitional equalities. They must be established as mathematical
results.

The basic interface includes transformations of the form

``` text
AB || CD  ->  CD || AB
AB || CD  ->  BA || CD
AB || CD  ->  AB || DC
```

together with a transitivity principle.

In the Lean development these operations have been represented by
declarations including:

``` lean
parallel_symm
parallel_reverse_first
parallel_reverse_second
suppes_parallel_transitivity
```

The purpose of this interface is to allow higher-level proofs to reason
with parallelism without repeatedly unfolding the internal Suppes
construction.

------------------------------------------------------------------------

## 2. Reversal of the Second Segment

One important property is

``` text
AB || CD  ->  AB || DC.
```

After unfolding `SuppesParallel`, the essential affine content can be
isolated as a collinearity transformation.

The corresponding lemma is

``` lean
collinear_double_mid_swap
```

with schematic form

``` text
Col C (Dbl A (Mid B D)) D
        |
        v
Col D (Dbl A (Mid B C)) C.
```

The proof uses midpoint identities together with elementary collinearity
properties.

An important intermediate relation has the form

$$
\operatorname{Mid}(X,C)=\operatorname{Mid}(D,Y),
$$

where

$$
X=\operatorname{Dbl}(A,\operatorname{Mid}(B,D)),
$$

and

$$
Y=\operatorname{Dbl}(A,\operatorname{Mid}(B,C)).
$$

The significance of `collinear_double_mid_swap` is architectural as well
as mathematical: it isolates the affine calculation from the
higher-level parallelism theorem.

------------------------------------------------------------------------

## 3. Symmetry and Central Reflection

Another fundamental property is

``` text
AB || CD  ->  CD || AB.
```

The proof reveals a central-reflection mechanism.

Suppose several pairs of points share the same midpoint (M). These pairs
can be interpreted as images under central reflection about (M).

Schematically:

``` text
A <-> X
B <-> D
C <-> Y
```

with common midpoint (M).

The relevant auxiliary result is

``` lean
collinear_central_reflection
```

supported by the more elementary affine principle

``` lean
collinear_doubling_common_center.
```

Its schematic form is

``` text
Col C X D
        |
        v
Col (Dbl X M) (Dbl C M) (Dbl D M).
```

Mathematically, this expresses preservation of collinearity under a
common central reflection.

Once symmetry and reversal of the second segment are available, reversal
of the first segment follows economically:

``` text
AB || CD
   |
   v
CD || AB
   |
   v
CD || BA
   |
   v
BA || CD.
```

Thus the first-segment reversal does not require a duplicate low-level
proof.

------------------------------------------------------------------------

## 4. Transitivity

The parallelism interface also requires a transitivity principle of the
form

``` text
ab || pq
ab || rs
T(p,q,r)
---------
pq || rs.
```

This corresponds to Suppes Theorem 16(iii).

At the stage documented by the Suppes Finlay development, this result
was exposed as an explicit theoretical assumption rather than
reconstructed from lower-level axioms.

This is deliberate.

If the full theorem has not yet been derived, the interface should
expose the missing mathematical principle itself rather than several
technical assumptions produced by unfolding the Lean definition of
`SuppesParallel`.

Thus the dependency boundary is represented as

``` text
Suppes Theorem 16(iii)
        |
        v
suppes_parallel_transitivity.
```

A future reduction should replace this assumption with a formal
derivation while preserving the higher-level interface.

------------------------------------------------------------------------

## 5. PrimParallelogram

The Suppes representation of a parallelogram differs from the usual
parallel-side characterization.

Schematically,

``` text
PrimParallelogram A B C D
```

contains a nondegeneracy condition together with equality of the
diagonal midpoints:

$$
\operatorname{Mid}(A,C)=\operatorname{Mid}(B,D).
$$

The familiar synthetic characterization instead uses

``` text
AB || CD
BC || AD.
```

These are two descriptions of the same affine configuration, but their
equivalence is not definitional in the formal system.

A recognition theorem is therefore required.

------------------------------------------------------------------------

## 6. Parallelogram Recognition

The desired theorem has the schematic form

``` text
AB || CD
BC || AD
-----------
PrimParallelogram A B C D
```

under the nondegeneracy hypotheses required by the Suppes definitions.

The proof uses the constructive structure of the Suppes theory.

Starting from a triangle, a canonical fourth vertex can be constructed
using midpoint and doubling operations. The resulting primitive
parallelogram has associated parallelism properties.

The recognition problem then becomes a uniqueness problem:

> a point satisfying the two required parallel conditions must coincide
> with the canonical fourth vertex.

This is where the structural properties of `SuppesParallel`, especially
symmetry and transitivity, become essential.

In the current library the recognition theorem is developed in
`MidsegmentParallelSuppes.lean`.

Its dependency tree still contains the explicit assumption

``` lean
parallel_vertex_unique
```

which expresses the uniqueness step required to identify the canonical
fourth vertex.

The recognition theorem hides the midpoint-based internal representation
of `PrimParallelogram` from higher-level synthetic proofs.

------------------------------------------------------------------------

## 7. Diagonal Bisection

The next classical parallelogram property required by Finlay is
parallelogram_diagonals_bisect.

In ordinary synthetic language:

> The diagonals of a parallelogram bisect each other.

For the Suppes representation this statement is especially natural
because `PrimParallelogram` is itself organized through equality of
diagonal midpoints.

At the higher-level interface, the useful theorem states that an
appropriate intersection point of the two diagonals is the midpoint of
the corresponding diagonal.

Schematically:

``` text
PrimParallelogram A B C D
        +
P lies on both diagonals
        |
        v
P is the required midpoint.
```

In the active Finlay route this transition is exposed through

``` lean
parallelogram_diagonals_bisect
```

which remains an explicit assumption.

This allows the high-level proof to use the classical geometric
consequence without unfolding the internal definition of the Suppes
parallelogram.

------------------------------------------------------------------------

## 8. The Midsegment Connection

The Suppes Midsegment Theorem provides the parallel relations from which
the auxiliary parallelogram in Finlay's construction is recognized.

The relevant high-level chain is

``` text
midpoint data
        |
        v
MidsegmentTheoremSuppes
        |
        v
parallel relations
        |
        v
parallelogram recognition
        |
        v
PrimParallelogram
        |
        v
parallelogram_diagonals_bisect.
```

This is the principal interface between the Suppes affine machinery and
the classical synthetic narrative of Finlay's proof.

------------------------------------------------------------------------

## 9. Levels of the Current Theory

The declarations encountered in this development have different logical
statuses.

### Derived affine results

These are obtained from the midpoint, doubling, and collinearity
machinery already formalized.

Examples include midpoint identities and results such as

``` lean
collinear_double_mid_swap.
```

### Derived geometric interface results

These package lower-level affine reasoning into familiar geometric
operations.

Examples include

``` lean
parallel_reverse_second
parallel_symm
parallel_reverse_first
```

together with the proved midpoint and primitive-parallelogram machinery
used by the Midsegment Theorem.

### Explicit theoretical assumptions

The active Suppes route is not yet completely reduced to `SuppesAxioms`.

Current explicit assumptions include

``` lean
suppes_parallel_transitivity
collinear_doubling_common_center
parallel_vertex_unique
parallel_extend_midsegment
parallelogram_diagonals_bisect
```

They occur at different levels of the development.

The first two belong to the general affine interface.
`parallel_vertex_unique` lies below parallelogram recognition.
`parallel_extend_midsegment` and `parallelogram_diagonals_bisect` are
used later by the Finlay route.

These assumptions should remain mathematically explicit until formal
derivations are supplied.

The distinction can be summarized as

``` text
Suppes primitive theory
        |
        v
derived affine lemmas
        |
        v
geometric interface theorems
        |
        +---- explicit theoretical assumptions
        |
        v
higher-level synthetic proofs.
```

------------------------------------------------------------------------

## 10. Open Reduction Problems

The main remaining questions are foundational rather than
Finlay-specific.

They include:

1.  Can `collinear_doubling_common_center` be derived directly from the
    current Suppes axioms?
2.  Can `suppes_parallel_transitivity` be formally reconstructed from
    the Suppes theory?
3.  Can `parallel_vertex_unique` be derived and thereby remove the
    remaining assumption below parallelogram recognition?
4.  Can `parallel_extend_midsegment` be reconstructed from the existing
    parallelism theory?
5.  Can `parallelogram_diagonals_bisect` be derived at the appropriate
    level without an additional Finlay-route assumption?
6.  Which of the remaining assumptions represent genuine additional
    structure, and which can be eliminated by further reconstruction of
    the Suppes theory?

These questions determine how far the current Suppes-oriented geometry
can ultimately be reduced to its primitive axiomatic basis.

------------------------------------------------------------------------

## 11. Relation to the Research Logs

The development of this theory is documented chronologically in the
research logs, especially Logs 016-020.

Those logs should be read as records of the investigation.

This page has a different purpose: it collects the resulting
mathematical structure independently of the order in which the
individual lemmas were discovered.

In particular, Log 020 records the stage at which the Suppes-oriented
Finlay route became structurally complete while several general affine
principles still remained explicit assumptions.

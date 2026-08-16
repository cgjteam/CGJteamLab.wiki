# Euclid Book I Reconstruction

## Purpose

The reconstruction of Euclid's Book I is the principal large-corpus
experiment built over the Hilbert route.

Its architecture is:

``` text
HilbertCore
    |
    v
HilbertAxioms
    |
    v
HilbertInterface
    |
    v
HilbertBookZero
    |
    v
Euclid Book I propositions
```

The objective is not merely to obtain a sequence of compiling theorems.

Book I is used to test whether the elementary synthetic results collected
in Book Zero form a practical working language for larger classical
proofs.

------------------------------------------------------------------------

## Book Zero as the Working Layer

Book Zero contains elementary results that are too low-level to be
interesting Book I propositions but too frequently used to reconstruct
inside every proof.

Typical examples include results involving:

-   collinearity transformations,
-   consequences of betweenness,
-   segment comparison,
-   part-whole arguments,
-   rays and same-ray transport,
-   segment construction and layoff,
-   congruence transport,
-   elementary uniqueness principles.

The intended scale is:

``` text
Hilbert axioms
      |
      v
elementary derived theory
      |
      v
Book Zero operation
      |
      v
recognizable synthetic proof step
```

Book I provides the test of whether this scale is useful in practice.

------------------------------------------------------------------------

## Euclid's Proposition Order and the Formal Dependency Order

The Book I files preserve the proposition sequence of the *Elements*.

The Lean dependency graph need not preserve the same order.

A Euclidean proposition may be immediate from a theorem already present
in the Hilbert foundation even when Euclid derives it through several
earlier Book I propositions.

Therefore two structures coexist:

``` text
Euclid's textual dependency chain
```

and

``` text
Hilbert / Book Zero formal dependency chain
```

The difference between them is an explicit object of study.

------------------------------------------------------------------------

## Classical Proof versus Formal Reconstruction

A central lesson of the reconstruction is:

> Formal reconstruction of a Euclidean proposition is not automatically
> formal reconstruction of Euclid's historical proof.

Several patterns occur.

### Classical construction becomes a reusable operation

A multi-stage construction may become a single theorem call such as a
segment layoff or midpoint-existence theorem.

### Superposition becomes congruence theory

A classical superposition argument may become SAS or SSS inside the
Hilbert development.

### A positional proof becomes uniqueness

A case-sensitive classical argument may be replaced by ray, angle, or
segment uniqueness.

### A definition already contains the witness

A formal relation such as strict segment comparison may already contain
the existential data constructed explicitly by Euclid.

These are not treated as defects.

They reveal how the same synthetic theorem is reorganized by a different
foundational language.

------------------------------------------------------------------------

## Representative Early Examples

### Proposition I.1

Euclid uses two circles and takes their intersection as the third vertex
of an equilateral triangle.

The formal proof instead obtains an equidistant point and proves that it
cannot be collinear with the base endpoints.

The noncollinearity argument uses betweenness trichotomy and Book Zero
part-whole results.

This immediately shows why the visible Book I sequence is not the whole
formal dependency structure.

### Proposition I.2

Euclid's segment-transfer construction uses an equilateral triangle,
circle constructions, produced lines, and subtraction of equal
segments.

The formal Book I theorem uses the established layoff operation.

The construction has become a reusable synthetic primitive at the Book
Zero level.

### Proposition I.3

The strict segment-comparison hypothesis already contains the point that
Euclid constructs inside the longer segment.

The formal theorem largely extracts the witness and reorients the
segment congruence.

This is a clear example of mathematical work being moved into the design
of a definition.

### Proposition I.4

Euclid proves SAS by superposition.

The formal theorem is an interface wrapper around the already established
Hilbert SAS result.

### Proposition I.6

Euclid's reductio with an auxiliary construction is replaced by a direct
use of the established ASA theory.

### Propositions I.7 and I.8

The classical arguments depend strongly on positional configurations and
superposition.

The formal reconstruction can instead use congruence and uniqueness
machinery.

These examples established the distinction between theorem
reconstruction and historical-proof reconstruction.

------------------------------------------------------------------------

## Later Structural Evidence

As Book I progresses, the same experiment continues at a larger scale.

Some propositions simply consume existing Book Zero operations.

Others expose missing reusable geometry and cause the lower layer to
grow.

Still others reveal that no new Book Zero result is needed because the
Hilbert foundation already contains a stronger theorem.

This negative result is also important:

> A new Euclidean proposition should not automatically generate a new
> helper theorem.

The correct layer is determined by mathematical reuse, not by the
numbering of the *Elements*.

------------------------------------------------------------------------

## Synthetic Segment Arithmetic

Later Book I propositions show that Book Zero can support substantial
segment arithmetic without introducing numerical lengths.

Operations such as:

-   comparing segments,
-   adding congruent parts,
-   subtracting congruent parts,
-   transporting inequalities,
-   composing strict inequalities,

can be expressed through geometric witnesses, betweenness, and
congruence.

The working language therefore remains synthetic.

The project does not introduce a real-valued length map merely to
simplify these arguments.

------------------------------------------------------------------------

## Continuity and Existence

Several classical constructions visually suppress existence questions.

The formal reconstruction distinguishes them explicitly.

Examples include:

-   circle-circle intersection,
-   line-circle intersection,
-   sufficient extension of a segment,
-   inside/outside conditions for continuity theorems.

Book Zero and the Hilbert interface are used to prepare the geometric
order data needed by these existence principles.

Thus Book I connects elementary synthetic reasoning with the topological
or continuity assumptions required by classical constructions.

------------------------------------------------------------------------

## Diagrams as Proof Analysis

The proposition documentation uses diagrams as analytical objects.

The working rule is:

> A figure should represent a geometrically distinct configuration or
> clarify a logically significant step.

The audit asks:

``` text
Which relations are hypotheses?
Which are derived?
Does the picture represent one case or all cases?
Does it silently assume an intersection?
Does the formal proof actually use this configuration?
```

Repeated construction snapshots are normally removed when they add no
new logical state.

Geometric figures are separated from ASCII dependency diagrams.

------------------------------------------------------------------------

## Lean Code in the Documentation

The complete implementation remains in the repository.

The proposition documents therefore show Lean code selectively.

A code excerpt is included when it exposes:

-   the decisive interface theorem;
-   a useful construction or uniqueness result;
-   a definitional collapse;
-   an important change of proof architecture;
-   formal bookkeeping with genuine geometric significance.

Long theorem bodies are not reproduced merely for completeness.

------------------------------------------------------------------------

## Documentation Structure

A Book I proposition document is intended to answer several separate
questions:

``` text
What is the Euclidean statement?

What is the classical construction or proof?

What does the geometric diagram actually encode?

What theorem does Lean prove?

Which Hilbert / Book Zero results are used?

Where does the formal architecture differ from Euclid's?

What reusable geometry, if any, emerged from the reconstruction?
```

This makes the documentation part of the proof analysis rather than only
a presentation layer.

------------------------------------------------------------------------

## Relation to the Finlay Experiment

Finlay and Book I serve different purposes.

``` text
Finlay:
same theorem over different foundations

Book I:
many theorems over one developed foundation
```

Finlay reveals differences between Hilbert, Tarski, and Suppes.

Book I reveals the scale and structure of the reusable proof language
above Hilbert.

Together they provide two complementary views of the architecture of
synthetic geometry.

------------------------------------------------------------------------

## Current Research Questions

The active Book I development asks:

1.  Which Book Zero results are repeatedly useful?
2.  Which proposition-specific arguments should remain local?
3.  Which results belong lower in `HilbertInterface` rather than in Book
    Zero?
4.  When does the formal proof naturally diverge from Euclid's proof?
5.  Which classical constructions expose continuity or existence
    assumptions?
6.  How much synthetic segment arithmetic can be carried by witnesses,
    betweenness, and congruence without introducing numerical lengths?
7.  What patterns may eventually support higher-level proof automation?

------------------------------------------------------------------------

## Related Documentation

- [[Project Architecture|Project-Architecture]]
- [[Formalization Strategy|Formalization-Strategy]]
- [[Roadmap|Roadmap]]
- [[Hilbert Derivation Ledger|Hilbert-Derivation-Ledger]]
- [Geometry Library Index](https://cgjteam.github.io/Geometry.html)
- [Research Logs](https://cgjteam.github.io/)
- [GitHub Repository](https://github.com/cgjteam/CGJteamLab)

The research logs preserve the chronological development.

This page describes the current architectural role of the Book I
reconstruction.

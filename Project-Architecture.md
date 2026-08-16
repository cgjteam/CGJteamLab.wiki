# Project Architecture

CGJteam Lab is organized as a comparative and proof-driven Lean 4
development of synthetic Euclidean geometry.

The project does not impose a single foundational geometry on the whole
library.  Three independent foundational routes are developed:

-   Hilbert,
-   Tarski,
-   Suppes.

Each begins from its own primitive language and axiomatic structure and
develops the geometric interface required by higher-level synthetic
proofs.

A small `Common` layer contains only infrastructure that is independent
of these geometric foundations.

The Hilbert route now also supports a second experiment: above
`HilbertInterface`, a reconstructed **Book Zero** layer is used to
support a growing reconstruction of Euclid's Book I.

------------------------------------------------------------------------

## Architecture Overview

The current global structure is:

``` text
                           Common
                             |
            +----------------+----------------+
            |                |                |
            v                v                v
         Hilbert           Tarski           Suppes
            |                |                |
            v                v                v
        Interface         Interface         Interface
          /   \              |                |
         /     \             v                v
        v       v         Finlay           Finlay
     Finlay   Book Zero
                |
                v
          Euclid Book I
                |
                v
      proof-language analysis
```

The three foundational routes remain intentionally independent.

The Book Zero / Book I branch is not a fourth foundation.  It is a
higher-level development built over the Hilbert foundation.

------------------------------------------------------------------------

## Common Infrastructure

The `Common` layer contains representation-independent infrastructure
that does not belong specifically to Hilbert, Tarski, or Suppes
geometry.

Current examples include:

-   `UnorderedPair`,
-   `Segment`,
-   `PairRelation`,
-   endpoint reversal for relations on unordered pairs.

The purpose of this layer is not to define a universal geometry
interface.

It contains only structures and representation properties that can
genuinely be shared without importing assumptions from any particular
geometric theory.

------------------------------------------------------------------------

## Hilbert Route

The Hilbert route develops synthetic geometry from a Hilbert-style
axiomatic foundation.

Its foundational architecture is:

``` text
HilbertCore
    |
    v
HilbertAxioms
    |
    v
HilbertInterface
```

Above that interface the route now has two important high-level branches:

``` text
                    HilbertInterface
                     /            \
                    /              \
                   v                v
          MidsegmentParallel    HilbertBookZero
                   |                |
                   v                v
              FinlayProof      Euclid Book I
```

The first branch remains the original Hilbert route to Finlay's theorem.

The second branch tests whether a sufficiently rich intermediate layer
of elementary synthetic results can support a larger corpus of
Euclidean proofs.

The Hilbert development also remains the most detailed derivational
route in the project: many results originally introduced provisionally
have been reconstructed from Hilbert's axioms and recorded in the
Hilbert derivation documentation.

------------------------------------------------------------------------

## Book Zero

`HilbertBookZero.lean` is an intermediate synthetic layer above the
Hilbert foundation.

It is not an additional axiomatic system.

Its purpose is to package recurring elementary arguments involving:

-   collinearity,
-   betweenness,
-   segment congruence,
-   strict segment comparison,
-   rays,
-   segment construction and layoff,
-   elementary uniqueness and transport principles.

The intended architecture is:

``` text
Hilbert axioms
      |
      v
Hilbert interface
      |
      v
Book Zero
      |
      v
ordinary synthetic proof steps
```

Book Zero is therefore evaluated by use, not only by theorem count.

A result belongs naturally to this layer when it lets later proofs
reason with a recognizable synthetic operation instead of repeatedly
descending to low-level incidence, order, or congruence arguments.

------------------------------------------------------------------------

## Euclid Book I Route

The Book I reconstruction is built over the Hilbert and Book Zero
layers.

Its purpose is not simply to accumulate formally verified propositions.

It is used to study:

-   whether Book Zero behaves as a practical working language,
-   which classical constructions collapse to reusable interface
    operations,
-   which propositions require genuinely new intermediate geometry,
-   how formal dependency order differs from Euclid's textual order,
-   where a formal reconstruction uses a proof architecture different
    from Euclid's historical proof.

This gives Book I a different architectural role from Finlay.

``` text
Finlay:
compare foundations

Book I:
test the reusable synthetic language
```

See [[Euclid Book I Reconstruction|Euclid-Book-I-Reconstruction]].

------------------------------------------------------------------------

## Tarski Route

The Tarski route begins from a point-based geometry whose principal
primitive relations are betweenness and segment congruence.

Its architecture is organized schematically as:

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
MidsegmentTarski
    |
    v
FinlayProofTarski
```

Collinearity, midpoint, strict parallelism, and parallelogram structure
are derived from this foundation.

The Tarski development has also been used as a dependency-reduction
experiment.

Surviving assumptions are investigated individually to determine
whether they are consequences of neutral Tarski geometry, derived
results still awaiting reconstruction, or consequences of an explicitly
Euclidean parallelism principle.

------------------------------------------------------------------------

## Suppes Route

The Suppes route follows Patrick Suppes' constructive affine approach.

Its basic language differs substantially from both Hilbert and Tarski.

The central primitive operations are midpoint and doubling, together
with primitive collinearity.

The route develops schematically as:

``` text
SuppesCore
    |
    v
SuppesInterface
    |
    v
MidsegmentTheoremSuppes
    |
    v
MidsegmentParallelSuppes
    |
    v
FinlayProofSuppes
```

Parallelism is reconstructed from midpoint and primitive-parallelogram
theory.

------------------------------------------------------------------------

## Interfaces

Each foundation has its own interface layer.

The purpose of an interface is to expose reusable synthetic geometry
while hiding low-level foundational details.

Similar interface declarations are not automatically moved into
`Common`.

A declaration is shared only when its proof depends solely on a common
representation.

The Hilbert development now shows an additional kind of interface
boundary:

``` text
Hilbert foundation
      |
HilbertInterface
      |
Book Zero
      |
Book I
```

Here the issue is no longer sharing between foundations.  It is finding
the correct granularity of reusable synthetic reasoning above one
foundation.

------------------------------------------------------------------------

## Two Experimental Roles

The project now has two complementary proof-driven experiments.

### Comparative foundation experiment

Finlay's theorem is used to compare:

``` text
Hilbert
Tarski
Suppes
```

The question is:

> How does the same synthetic argument change when reconstructed over
> different foundations?

### Proof-language experiment

Euclid's Book I is used to test the Hilbert / Book Zero stack.

The question is:

> Which intermediate concepts and theorems make a larger corpus of
> classical synthetic geometry reusable and structurally transparent?

These experiments should not be conflated.

The first compares foundations.

The second studies the scale and organization of a derived proof
language.

------------------------------------------------------------------------

## Dependency Reduction

Temporary assumptions may be introduced while a proof route is being
reconstructed.

They are treated as explicit mathematical obligations rather than
permanent library features.

The reduction process is:

1.  identify an assumption on the active proof path;
2.  determine its mathematical meaning;
3.  inspect its actual dependencies;
4.  reconstruct only the required supporting theory;
5.  replace the assumption by a theorem when possible;
6.  rebuild the complete development.

The same dependency discipline is now also applied upward.

When a Book I proposition becomes unexpectedly long, the development
asks whether the proof has exposed a reusable intermediate theorem that
belongs in the Hilbert interface or Book Zero.

------------------------------------------------------------------------

## Current Architectural Principle

The project does not aim to place Hilbert, Tarski, and Suppes under one
common geometric foundation.

The current principle remains:

``` text
share representations when they are genuinely common;
keep geometric foundations independent;
compare them through their derived interfaces and proofs.
```

The Book Zero experiment adds a second principle:

``` text
extract reusable synthetic operations from actual proof use;
test them on a larger proof corpus before treating them as stable API.
```

------------------------------------------------------------------------

## Role of the Research Logs

The architecture described here represents the current organization of
the project.

The research logs record the chronological development of the
formalization, including abandoned approaches, provisional axioms,
dependency investigations, refactorings, and successful reductions.

Recent logs also record the emergence of Book Zero as a working layer,
the distinction between classical proofs and formal reconstructions, and
the use of diagrams as instruments of proof analysis.

Older logs and historical wiki pages may describe architectures that
have since been replaced.

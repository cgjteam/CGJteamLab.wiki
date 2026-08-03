# Project Architecture

CGJteam Lab is organized as a comparative Lean 4 development of
synthetic Euclidean geometry.

The current architecture does not impose a single foundational geometry
on the whole project. Instead, three independent formalization routes
are developed in parallel:

-   Hilbert,
-   Tarski,
-   Suppes.

Each route begins from its own primitive language and axiomatic
structure and develops the geometric interface required by higher-level
synthetic proofs.

A small `Common` layer contains only infrastructure that is independent
of these geometric foundations.

------------------------------------------------------------------------

## Architecture Overview

The project has the following global structure:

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
          |                |                |
          v                v                v
        Proofs            Proofs           Proofs
```

The three routes are intentionally independent.

Their interfaces may expose mathematically analogous concepts such as
midpoint, collinearity, parallelism, or parallelograms, but these
concepts can have different logical origins in each foundation.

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

Its architecture separates:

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
MidsegmentParallel
    |
    v
FinlayProof
```

The route uses points, lines, incidence, order, congruence, and the
Euclidean parallel principle through an explicit hierarchy of Hilbert
classes.

Higher-level synthetic notions are exposed through `HilbertInterface`.

The Hilbert development also serves as the most detailed derivational
route in the project: many results originally introduced provisionally
have been reconstructed from Hilbert's axioms and recorded in the
Hilbert derivation documentation.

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

The current Tarski development is also used as a dependency-reduction
experiment.

The active interface is audited against the real dependency path of
`FinlayProofTarski`. Unused declarations are removed, while surviving
assumptions are investigated individually to determine whether they are:

-   consequences of neutral Tarski geometry,
-   derived results still awaiting formal reconstruction,
-   or consequences of an explicitly Euclidean parallelism principle.

This makes the neutral/Euclidean boundary part of the architectural
analysis rather than hiding it inside a high-level interface.

------------------------------------------------------------------------

## Suppes Route

The Suppes route follows Patrick Suppes' constructive affine approach.

Its basic language differs substantially from both Hilbert and Tarski.

The central primitive operations are:

-   midpoint,
-   doubling,

together with primitive collinearity.

The route develops:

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

Parallelism is not primitive. It is reconstructed from the midpoint and
primitive-parallelogram theory.

This route therefore provides a useful comparison with the
incidence-based Hilbert development and the betweenness/congruence-based
Tarski development.

------------------------------------------------------------------------

## Interfaces

Each foundation has its own interface layer.

The purpose of an interface is to expose reusable synthetic geometry
while hiding low-level foundational details.

Typical interface concepts include:

-   collinearity transformations,
-   midpoint properties,
-   parallelism,
-   parallelograms,
-   median constructions.

Similar interface declarations are not automatically moved into
`Common`.

A declaration is shared only when its proof depends solely on a common
representation.

For example, endpoint reversal of an unordered segment is
representation-level infrastructure and can be shared.

By contrast, permutations of collinearity remain local because their
proofs arise differently in the Hilbert, Tarski, and Suppes foundations.

------------------------------------------------------------------------

## Proof-Driven Development

The architecture is developed from concrete formal proofs rather than
from a predetermined universal geometry API.

The principal case study is Ian Finlay's synthetic proof of the
concurrency of the three medians of a triangle.

Each route asks the same architectural question:

> What mathematical infrastructure is actually required to reconstruct
> this proof from the chosen foundation?

This produces three independent dependency paths leading to comparable
high-level geometry.

The comparison reveals which parts of the synthetic argument are
genuinely foundation-independent and which depend on the internal logic
of a particular axiomatic system.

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

This method has been used extensively in the Hilbert and Tarski routes.

It allows a working high-level proof to remain stable while its
foundational dependencies are progressively clarified.

------------------------------------------------------------------------

## Current Architectural Principle

The project no longer aims to place Hilbert, Tarski, and Suppes under
one common geometric foundation.

The current principle is:

``` text
share representations when they are genuinely common;
keep geometric foundations independent;
compare them through their derived interfaces and proofs.
```

This preserves the mathematical identity of each axiomatic system while
still allowing useful infrastructure to be shared.

------------------------------------------------------------------------

## Role of the Research Logs

The architecture described here represents the current organization of
the project.

The research logs serve a different purpose.

They record the chronological development of the formalization,
including:

-   abandoned approaches,
-   provisional axioms,
-   dependency investigations,
-   refactorings,
-   successful reductions.

Consequently, older logs and historical wiki pages may describe
architectures that have since been replaced.

They remain part of the research record but should not be interpreted as
descriptions of the current library unless explicitly stated.

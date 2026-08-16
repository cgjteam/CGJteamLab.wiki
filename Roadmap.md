# Roadmap

CGJteam Lab is an active research project.

The roadmap is not a fixed implementation schedule.  It records the
current research directions exposed by formal proof reconstruction.

The first major case study, Ian Finlay's proof of the concurrency of the
triangle medians, established three independent foundational routes:

-   Hilbert,
-   Tarski,
-   Suppes.

A second major experiment is now active above the Hilbert route:

``` text
Hilbert foundation
        |
        v
HilbertInterface
        |
        v
Book Zero
        |
        v
Euclid Book I
```

This development tests Book Zero as a working language for a larger
corpus of classical synthetic proofs.

------------------------------------------------------------------------

## Current State

The project now has two complementary research structures.

### Comparative foundations

``` text
Hilbert  -> Midsegment -> Finlay
Tarski   -> Midsegment -> Finlay
Suppes   -> Midsegment -> Finlay
```

This branch studies the effect of foundational language on proof
architecture.

### Book I reconstruction

``` text
Hilbert -> HilbertInterface -> Book Zero -> Euclid Book I
```

This branch studies the emergence of reusable synthetic infrastructure
from a larger proof corpus.

A small `Common` layer remains restricted to representation-independent
infrastructure.

------------------------------------------------------------------------

## Priority 1 --- Continue the Book I Reconstruction

The active Book I development should continue proposition by proposition
without predetermining which results must become new infrastructure.

For each proposition the project should record:

-   the classical Euclidean statement;
-   the historical proof architecture;
-   the actual Lean dependency path;
-   the Book Zero and Hilbert results used;
-   any genuinely new reusable intermediate theorem;
-   any explicit continuity or existence principle exposed by the
    reconstruction.

The important objective is not only completion of the proposition
sequence.

Book I is being used as an empirical test of the working language.

------------------------------------------------------------------------

## Priority 2 --- Evaluate and Refine Book Zero

Book Zero should continue to be refined from actual use.

The project should distinguish:

``` text
frequently reused synthetic operation
        -> candidate stable Book Zero interface

proof-specific helper
        -> keep local

result already available in HilbertInterface
        -> do not duplicate
```

Particular attention should be paid to recurring operations involving:

-   segment order and segment arithmetic,
-   rays and collinearity transport,
-   angle transport,
-   construction and uniqueness,
-   existence and continuity boundaries.

The objective is not to enlarge Book Zero indefinitely.

It is to discover the smallest practical layer that supports ordinary
synthetic proofs at a useful scale.

------------------------------------------------------------------------

## Priority 3 --- Classical Proof versus Formal Reconstruction

The Book I documentation should continue to distinguish two questions:

``` text
Has the Euclidean proposition been reconstructed?

Has Euclid's historical proof been reconstructed?
```

When the formal proof uses a stronger theorem already available in the
Hilbert foundation, that difference should be documented rather than
hidden.

This comparison is now one of the principal research outputs of the
Book I branch.

------------------------------------------------------------------------

## Priority 4 --- Diagram and Documentation Audit

The proposition documentation should maintain the graphical standard
developed during the first audit.

A diagram should have a mathematical role.

The project should continue to check diagrams for:

-   hidden intersection assumptions,
-   unrepresented positional cases,
-   superposition side choices,
-   overloaded congruence markings,
-   repeated snapshots with no distinct logical role.

Lean code excerpts should remain selective and explanatory.

The complete code belongs in the repository.

------------------------------------------------------------------------

## Priority 5 --- Tarski Dependency Reduction

The Tarski route remains an important independent research direction.

The active interface should continue to be audited against the actual
dependency path of `FinlayProofTarski`.

Remaining assumptions should be classified by mathematical status,
especially where the neutral/Euclidean boundary is involved.

The theory of Euclidean parallelism exposed by the parallelogram
recognition problem remains a separate mathematical task.

------------------------------------------------------------------------

## Priority 6 --- Suppes Dependency Reduction

The Suppes route is complete at the high level required for the Finlay
comparison, but parts of its affine interface remain candidates for
further reduction.

Future work includes the status of parallelism, parallelogram
recognition, diagonal bisection, and related affine consequences.

This work should proceed when it contributes new information to the
comparative study rather than merely expanding the library.

------------------------------------------------------------------------

## Priority 7 --- Hilbert Derivation Maintenance

The Hilbert derivation record should remain synchronized with the active
Lean implementation.

In addition, new theorems introduced during Book I should be classified
carefully:

``` text
foundational Hilbert theorem
Hilbert interface theorem
Book Zero operation
Book I wrapper
local proof helper
```

This classification is increasingly important as the Hilbert branch
grows beyond the original Finlay development.

------------------------------------------------------------------------

## Priority 8 --- Common Infrastructure Audit

The `Common` layer remains deliberately small.

Future additions must satisfy a strict criterion: they must be
independent of the mathematical foundations of Hilbert, Tarski, and
Suppes.

The rule remains:

``` text
same representation property
        -> move to Common

same mathematical statement,
different foundational proof
        -> keep local
```

------------------------------------------------------------------------

## Priority 9 --- Documentation Synchronization

Current documentation should remain synchronized across:

-   the project website;
-   `Geometry.md`;
-   the wiki architecture pages;
-   Book I proposition documents;
-   research logs.

The website logs remain chronological.

The wiki should describe the current architecture.

Historical pages should be retained when they document an important
earlier phase, but should be identified clearly as historical.

------------------------------------------------------------------------

## Future Proof Case Studies

Finlay is the principal comparative case study.

Book I is now the principal large-corpus test of the Hilbert / Book Zero
working language.

Additional proof case studies should be introduced only when they expose
new mathematical structure or test a limitation of the existing
interfaces.

Possible later directions include:

-   further triangle geometry,
-   affine constructions,
-   additional parallelism theory,
-   intersections and concurrency,
-   relationships between neutral and Euclidean results.

These remain research directions rather than fixed commitments.

------------------------------------------------------------------------

## Long-Term Direction

The long-term objective is a collection of reusable Lean theories for
synthetic geometry whose assumptions and dependencies are explicit.

The project does not seek to force Hilbert, Tarski, and Suppes into one
foundational system.

It now studies two complementary architectural questions:

``` text
How does a proof depend on its foundation?

How does a reusable proof language emerge above a foundation?
```

The architecture will continue to evolve from formal proof analysis
rather than from a predetermined universal geometry design.

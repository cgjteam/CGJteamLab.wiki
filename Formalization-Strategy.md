# Formalization Strategy

CGJteam Lab develops synthetic Euclidean geometry in Lean 4 through
concrete proof reconstruction.

The project does not begin by designing a complete universal geometry
library.  Mathematical infrastructure is introduced, tested, reduced,
and reorganized while formalizing specific classical proofs.

Formalization is used in two complementary ways:

-   to compare how one proof behaves over different foundations;
-   to discover a reusable intermediate language from a larger corpus of
    classical proofs.

------------------------------------------------------------------------

## Guiding Principles

The current development follows several principles:

-   begin from concrete mathematical proofs;
-   introduce only infrastructure required by an active development;
-   keep distinct axiomatic foundations logically independent;
-   share only genuinely foundation-independent representations;
-   treat temporary axioms as explicit reconstruction obligations;
-   preserve useful high-level interfaces while reducing their
    foundations;
-   distinguish reconstruction of a theorem from reconstruction of its
    historical proof;
-   test intermediate theorem layers by using them in later proofs;
-   use diagrams to audit geometric configurations and hidden
    assumptions;
-   document both successful results and important architectural
    changes.

------------------------------------------------------------------------

## Proof-Driven Development

The first case study was Ian Finlay's synthetic proof of the concurrency
of the three medians of a triangle.

That experiment asked:

> What mathematical infrastructure is actually required to formalize
> this argument?

The answer emerged incrementally through the Hilbert, Tarski, and Suppes
routes.

The current Book I development asks a second question:

> Once a substantial elementary interface exists, does it form a useful
> language for a larger corpus of classical synthetic geometry?

Euclid's propositions therefore serve not only as formalization targets,
but as tests of the scale and reusability of the derived theory.

------------------------------------------------------------------------

## Multiple Foundational Routes

The project studies three independent foundations:

-   Hilbert geometry,
-   Tarski geometry,
-   Suppes' constructive affine geometry.

These routes are not implementations of one common primitive geometry.

Each begins from a different mathematical language and derives its own
synthetic interface.

Finlay's theorem remains the main comparative experiment:

``` text
Hilbert foundation
        |
        v
synthetic interface
        |
        v
Finlay proof

Tarski foundation
        |
        v
synthetic interface
        |
        v
Finlay proof

Suppes foundation
        |
        v
synthetic interface
        |
        v
Finlay proof
```

The comparison reveals which parts of the proof are structurally stable
and which depend on the chosen foundation.

------------------------------------------------------------------------

## Book Zero as a Working Layer

Above the Hilbert route, Book Zero provides a second kind of experiment.

``` text
Hilbert foundation
        |
        v
HilbertInterface
        |
        v
HilbertBookZero
        |
        v
Euclid Book I
```

Book Zero is not evaluated merely as a collection of true elementary
theorems.

Its purpose is operational.

A useful Book Zero result should allow a later proof to express an
ordinary synthetic step directly:

``` text
low-level incidence/order/congruence reasoning
                 |
                 v
        reusable synthetic operation
                 |
                 v
            Book I proof
```

The reconstruction of Book I therefore provides empirical evidence about
which elementary theorems deserve to become stable infrastructure.

------------------------------------------------------------------------

## Theorem Reconstruction and Historical Proof Reconstruction

A central distinction emerged during the Book I development.

The following are different tasks:

``` text
prove the theorem corresponding to Euclid I.n

formalize Euclid's own proof of I.n
```

A proposition may be an immediate consequence of a stronger Hilbert or
Book Zero theorem even when Euclid proves it through a long construction.

For example, a classical construction may become:

-   a layoff theorem,
-   a midpoint-existence theorem,
-   SAS, SSS, or ASA,
-   an angle-construction theorem,
-   a uniqueness result.

The documentation therefore records both architectures when they differ.

This is not treated as a defect in the reconstruction.

The difference itself is evidence about how synthetic geometry is
reorganized by the chosen formal foundation.

------------------------------------------------------------------------

## Incremental Reconstruction

Development proceeds through small verified steps.

A typical reconstruction cycle is:

1.  identify the next dependency on the active proof path;
2.  determine its precise mathematical statement;
3.  check whether it already follows from the local theory;
4.  introduce only the auxiliary results required for its proof;
5.  verify the result in Lean;
6.  rebuild the dependent development;
7.  record the new dependency structure;
8.  decide whether the new result is local or genuinely reusable.

For Book I, step 8 is especially important.

A proposition-specific difficulty may reveal a missing Book Zero
operation.  Conversely, a short wrapper may show that the required
mathematics is already present at a lower layer.

------------------------------------------------------------------------

## Temporary Axioms

During reconstruction, a mathematically expected result may temporarily
be introduced as an axiom.

This is a development device, not a claim that the result belongs to the
primitive foundation.

A temporary axiom marks a boundary between the reconstructed theory and a
missing mathematical result.

Once the high-level proof is stable, the missing result can be
investigated independently.

------------------------------------------------------------------------

## Eliminating Temporary Axioms

A temporary assumption is removed by following its actual dependency
path.

The objective is not simply to reduce the numerical count of `axiom`
declarations.

The more important goal is to determine the logical status of every
surviving assumption and to place it at the correct mathematical layer.

------------------------------------------------------------------------

## Neutral and Euclidean Dependencies

Formalization can expose distinctions that are easily hidden in ordinary
synthetic arguments.

The Tarski development requires careful separation between neutral
geometry and Euclidean parallelism.

The Hilbert / Book I development exposes a related but different issue:
some classical constructions require explicit existence or continuity
principles that are visually suppressed in ordinary diagrams.

Such questions are treated as mathematical dependencies, not as
implementation details.

------------------------------------------------------------------------

## External Formalizations and Literature

Existing formal libraries and mathematical sources are used as guides to
proof structure.

They are not treated as architectures that must be copied.

The useful information is typically:

``` text
target theorem
      |
      v
immediate lemmas
      |
      v
foundational results
```

For the Book I documentation, classical sources and modern study notes
are also used to verify what the historical construction actually does
and which positional or existence assumptions a diagram may hide.

------------------------------------------------------------------------

## Diagrams as Proof Analysis

Diagrams are not treated merely as illustrations.

The working rule is:

> A figure should represent a geometrically distinct configuration or
> clarify a logically significant step.

The graphical audit asks:

-   which relations are hypotheses;
-   which are conclusions;
-   whether the figure represents one positional case or all cases;
-   whether an intersection or extension is being assumed visually;
-   whether the formal Lean proof actually uses the displayed
    configuration.

Repeated snapshots that merely add one construction object are normally
removed.

Geometric TikZ figures and logical dependency diagrams have different
roles and are kept separate.

------------------------------------------------------------------------

## Code Presentation

The repository is the archival source for complete Lean proofs.

Documentation therefore does not reproduce long theorem bodies merely
because they exist.

A code excerpt is included when it explains a mathematical transition:

-   a decisive interface call;
-   a definitional collapse;
-   a uniqueness principle;
-   an important change of proof architecture;
-   nontrivial formal bookkeeping that clarifies the geometry.

This keeps documentation analytical rather than duplicating the source
repository.

------------------------------------------------------------------------

## Interfaces

Each foundational route develops an interface between low-level axioms
and higher-level synthetic reasoning.

The Book Zero experiment adds another interface-design question:

> What should be exposed as a reusable synthetic operation above the
> Hilbert interface?

The answer is not fixed in advance.

It is inferred from repeated use across the Book I corpus.

------------------------------------------------------------------------

## Common Infrastructure

The `Common` layer remains deliberately small.

A component is moved into `Common` only when it does not depend on the
mathematical content of Hilbert, Tarski, or Suppes geometry.

The rule remains:

> Share representation, not geometric assumptions.

------------------------------------------------------------------------

## Refactoring

Refactoring is guided by the active dependency graph.

Code is not preserved merely because it may once have been useful.

The same principle applies to documentation and proof helpers.

If a theorem is repeatedly useful across Book I, it may be promoted to a
stable interface layer.  If it is tied to one proof configuration, it
remains local.

------------------------------------------------------------------------

## Documentation

The project maintains two complementary forms of documentation.

### Current documentation

Architecture and reference pages describe the present state of the
library.

### Research logs

The logs preserve the chronological development of the project.

Historical logs are not rewritten merely because the current
architecture has changed.

The Book I proposition documents form a third, proposition-level record:
they compare classical proof, formal reconstruction, geometric diagram,
and the actual Lean dependency structure.

------------------------------------------------------------------------

## Long-Term Objective

The objective is not a single predetermined minimal axiom system.

The project aims to develop reusable formal theories whose logical
dependencies are explicit and mathematically justified.

The current experiments study both:

``` text
foundation -> derived geometry -> proof
```

and

``` text
derived geometry -> reusable proof language -> larger proof corpus
```

Together these provide a way to study not only whether classical
geometry can be formalized, but how its synthetic reasoning should be
organized in Lean.

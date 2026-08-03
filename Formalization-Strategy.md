# Formalization Strategy

CGJteam Lab develops synthetic Euclidean geometry in Lean 4 through
concrete proof reconstruction.

The project does not begin by designing a complete universal geometry
library. Instead, mathematical infrastructure is introduced, tested,
reduced, and reorganized while formalizing specific classical proofs.

The same proof may be reconstructed from different foundations. This
makes formalization not only a verification task, but also a method for
studying the logical architecture of geometry.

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
-   document both successful results and important architectural
    changes.

------------------------------------------------------------------------

## Proof-Driven Development

A concrete proof determines the initial mathematical requirements.

The first case study is Ian Finlay's synthetic proof of the concurrency
of the three medians of a triangle.

Instead of first constructing a complete theory of Euclidean geometry,
the project asks:

> What is actually required to formalize this argument?

The answer emerges incrementally.

Definitions, constructions, lemmas, and geometric theories are
introduced when they become necessary on the proof path.

This allows the dependency structure of the proof to be discovered
rather than assumed in advance.

------------------------------------------------------------------------

## Multiple Foundational Routes

The project currently studies three independent foundations:

-   Hilbert geometry,
-   Tarski geometry,
-   Suppes' constructive affine geometry.

These routes are not implementations of one common primitive geometry.

Each begins from a different mathematical language and derives its own
synthetic interface.

The same high-level theorem can therefore be used as a comparative
experiment:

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

## Incremental Reconstruction

Development proceeds through small verified steps.

A typical reconstruction cycle is:

1.  identify the next dependency on the active proof path;
2.  determine its precise mathematical statement;
3.  check whether it already follows from the local theory;
4.  introduce only the auxiliary results required for its proof;
5.  verify the result in Lean;
6.  rebuild the dependent development;
7.  record the new dependency structure.

This procedure is used both for constructing new theory and for reducing
temporary assumptions.

------------------------------------------------------------------------

## Temporary Axioms

During reconstruction, a mathematically expected result may temporarily
be introduced as an axiom.

This is a development device, not a claim that the result belongs to the
primitive foundation.

A temporary axiom marks a boundary:

``` text
formalized theory
      |
      v
missing mathematical result
      |
      v
working higher-level proof
```

Once the higher-level proof is stable, the missing result can be
investigated independently.

This prevents a difficult lower-level reconstruction from blocking the
study of the complete synthetic argument.

------------------------------------------------------------------------

## Eliminating Temporary Axioms

A temporary assumption is removed by following its actual dependency
path.

The procedure is:

1.  isolate the assumption used by the active proof;
2.  identify the corresponding mathematical theorem;
3.  inspect known proofs or source literature when necessary;
4.  list the immediate dependencies of the theorem;
5.  compare those dependencies with the local library;
6.  reconstruct only the missing components;
7.  replace the axiom by a proved theorem;
8.  rebuild the complete project.

The objective is not simply to reduce the numerical count of `axiom`
declarations.

The more important goal is to determine the logical status of every
surviving assumption.

------------------------------------------------------------------------

## Neutral and Euclidean Dependencies

Formalization can expose distinctions that are easily hidden in ordinary
synthetic arguments.

In particular, the Tarski development requires careful separation
between:

-   neutral geometry,
-   derived neutral results,
-   Euclidean parallelism principles,
-   consequences of those principles.

A familiar geometric theorem should not be placed in a neutral interface
merely because it is standard in Euclidean geometry.

When the logical status of a result is unclear, the project treats this
as a mathematical question requiring separate investigation.

------------------------------------------------------------------------

## External Formalizations and Literature

Existing formal libraries and mathematical sources are used as guides to
proof structure.

They are not treated as architectures that must be copied.

When a required theorem already exists elsewhere, the useful information
is often its dependency chain:

``` text
target theorem
      |
      v
immediate lemmas
      |
      v
foundational results
```

The local reconstruction then imports the mathematical idea rather than
the surrounding software architecture.

This approach has been particularly useful in the study of Tarski
geometry.

------------------------------------------------------------------------

## Interfaces

Each foundational route develops an interface between low-level axioms
and higher-level synthetic reasoning.

An interface should:

-   expose mathematically meaningful results;
-   hide unnecessary implementation detail;
-   remain small enough for its dependencies to be understood;
-   distinguish proved theorems from deferred assumptions.

Interface similarity does not imply foundational identity.

For example, Hilbert, Tarski, and Suppes may all provide collinearity
permutation lemmas, but the proofs of those lemmas arise from different
sources.

Such results therefore remain local unless their proof is genuinely
representation-independent.

------------------------------------------------------------------------

## Common Infrastructure

The `Common` layer is deliberately small.

A component is moved into `Common` only when it does not depend on the
mathematical content of Hilbert, Tarski, or Suppes geometry.

Examples include unordered-pair representations and endpoint-reversal
properties that follow solely from those representations.

The rule is:

> Share representation, not geometric assumptions.

This prevents superficial similarities between the three routes from
producing artificial dependencies.

------------------------------------------------------------------------

## Refactoring

Refactoring is guided by the active dependency graph.

Code is not preserved merely because it may once have been useful.

When a module has accumulated auxiliary declarations, the project checks
which of them are actually required by current proofs and their real
dependencies.

Unused infrastructure can then be removed while the complete project
build provides a verification test.

This keeps the architecture connected to the mathematics currently
formalized.

------------------------------------------------------------------------

## Documentation

The project maintains two complementary forms of documentation.

### Current documentation

Architecture and reference pages describe the present state of the
library.

They should be updated when the architecture changes.

### Research logs

The logs preserve the chronological development of the project.

They record:

-   proof reconstruction,
-   failed and abandoned approaches,
-   temporary assumptions,
-   dependency investigations,
-   architectural refactorings,
-   successful axiom eliminations.

Historical logs are therefore not rewritten merely because the current
architecture has changed.

They document how that architecture emerged.

------------------------------------------------------------------------

## Long-Term Objective

The objective is not a single predetermined minimal axiom system.

The project aims to develop reusable formal theories whose logical
dependencies are explicit and mathematically justified.

By reconstructing classical proofs across several foundations, CGJteam
Lab studies how synthetic geometric reasoning can be organized into
reusable Lean libraries and how different axiomatic systems support the
same high-level mathematics.

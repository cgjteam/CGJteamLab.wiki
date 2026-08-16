# CGJteamLab Wiki

Welcome to the CGJteamLab wiki.

CGJteamLab is an open research project exploring classical synthetic
Euclidean geometry through formal verification in Lean 4.

The project currently has two complementary experimental structures.

First, it develops three independent foundational routes based on
Hilbert, Tarski, and Suppes.  These routes are compared through common
high-level proof problems such as the Midsegment Theorem and Ian
Finlay's theorem on the concurrency of the medians of a triangle.

Second, above the Hilbert route, the project develops a reconstructed
**Book Zero** layer and uses it as working infrastructure for an active
reconstruction of Euclid's Book I.

Schematically:

``` text
                         Hilbert
                            |
                            v
                    HilbertInterface
                     /            \
                    /              \
             Finlay route        Book Zero
                                     |
                                     v
                              Euclid Book I


Tarski  --------------------------> Finlay route

Suppes  --------------------------> Finlay route
```

This second development is used to study a different question from the
three-foundation comparison:

> Can a reusable formal language for classical synthetic geometry emerge
> from the reconstruction of a larger proof corpus?

The wiki contains current project documentation, mathematical notes,
architectural records, and reference material produced during the
development of the library.

------------------------------------------------------------------------

## Project

-   [[Formalization Strategy|Formalization-Strategy]]
-   [[Project Architecture|Project-Architecture]]
-   [[Roadmap|Roadmap]]
-   [[Euclid Book I Reconstruction|Euclid-Book-I-Reconstruction]]

------------------------------------------------------------------------

## Foundations

### Hilbert

-   [[Hilbert Derivation Ledger|Hilbert-Derivation-Ledger]]
-   [[Hilbert Incidence Layer|Hilbert-Incidence-Layer]]

### Tarski

- [[Tarski Geometry and the Finlay Route|Tarski-Geometry-and-the-Finlay-Route]]

### Suppes

- [[Suppes Constructive Affine Geometry|Suppes-Constructive-Affine-Geometry]]
- [[Suppes Parallelism and Parallelogram Recognition|SuppesParallel-Theory]]

------------------------------------------------------------------------

## Book Zero and Euclid Book I

The Hilbert development now contains a second high-level branch:

``` text
HilbertAxioms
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

Book Zero packages elementary incidence, order, congruence, ray, and
segment reasoning into reusable synthetic operations.

Book I is used as the larger test corpus for this layer.

-   [[Euclid Book I Reconstruction|Euclid-Book-I-Reconstruction]]
-   [Research Logs](https://cgjteam.github.io/)

------------------------------------------------------------------------

## Geometry Library

The current library architecture and mathematical components are
documented on the project website:

-   [Geometry Library Index](https://cgjteam.github.io/Geometry.html)
-   [Research Logs](https://cgjteam.github.io/)
-   [GitHub Repository](https://github.com/cgjteam/CGJteamLab)

------------------------------------------------------------------------

## Historical Documentation

Some wiki pages describe earlier stages of the project architecture and
are retained as development records.

- [[GeometryBase Reference|GeometryBase-Reference]]
- [[Geometry Library|Geometry-library]]
- [[Hilbert Incidence Layer|Hilbert-Incidence-Layer]]
- [[Suppes' Midsegment Theorem and the Alternative Finlay Development|Suppes'-Midsegment-Theorem-and-the-Alternative-Finlay-Development]]

These pages should not be assumed to describe the current library
architecture unless explicitly stated.

------------------------------------------------------------------------

## Documentation Status

The wiki distinguishes:

-   current project architecture,
-   documentation of the three foundational routes,
-   the Book Zero and Euclid Book I reconstruction,
-   mathematical research notes,
-   historical development records.

The research logs remain the chronological record of the formalization
process.

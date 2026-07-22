# Suppes' Midsegment Theorem and the Alternative Finlay Development

## Purpose

The project contains two formal routes to the classical statement that the segment joining two midpoints of a triangle is parallel to the third side.

The original route, implemented in `MidsegmentParallel.lean`, is synthetic: it uses an auxiliary construction, SAS congruence, a parallelogram criterion and transfer of parallelism along a line.

The alternative route, implemented in `MidsegmentParallelSuppes.lean`, begins from Patrick Suppes' quantifier-free axioms for constructive affine geometry. Its point is not to replace the original proof. It makes visible a different logical explanation of the same geometric fact.

## The geometric statement

Let (A,B,C) be the vertices of a triangle. Let

- (M) be the midpoint of (AB), and
- (N) be the midpoint of (AC).

The Midsegment Theorem states that

[
MN parallel BC.
]

In ordinary synthetic geometry this is often proved by angle chasing or by triangle similarity. Suppes instead treats midpoint formation as a primitive construction and obtains parallelism from a parallelogram configuration.

## Suppes' language

Suppes begins with three primitive notions:

- a midpoint operation (a oplus b),
- a doubling operation (a * b),
- a ternary collinearity relation (L(a,b,c)).

The operation (a oplus b) is the constructed midpoint of (a) and (b). The point (a * b) is the reflection of (a) through (b), so that (b) is the midpoint of (a) and (a*b).

A primitive parallelogram is defined by

[
P(a,b,c,d) quadLongleftrightarrowquad
T(a,b,c) ;	ext{and}; aoplus c=boplus d,
]

where (T(a,b,c)) means that the three points are not collinear. Thus the usual picture of a parallelogram is replaced by the equality of the midpoints of its diagonals.

This is the key affine observation: a parallelogram can be recognized without taking either parallelism or congruence as primitive.

## Theorem 11

Suppes' Theorem 11 proves that the midpoint construction inside a triangle forms a primitive parallelogram:

[
T(a,b,c) ;Longrightarrow;
Pigl(a,;aoplus b,;boplus c,;aoplus cigr).
]

The four vertices are the original vertex (a) and the three side midpoints. In a familiar diagram they form the small parallelogram nested inside the triangle.

The algebraic heart of the argument is the midpoint identity

[
aoplus(boplus c)
 = (aoplus b)oplus(aoplus c).
]

It follows from idempotency and the bicommutativity axiom for (oplus). This identity says that the two diagonals of the constructed quadrilateral have the same midpoint.

The geometric part establishes that the three midpoint points are not collinear. In the Lean development, this is obtained by the midpoint lifting axiom: if the three midpoint points were collinear, then the original vertices would be collinear as well.

Finally, the cyclic permutation property of primitive parallelograms places the vertices in the order used in the statement of Theorem 11.

## From parallelograms to parallel segments

Suppes does not make (parallel) primitive. His Definition 3 defines two non-collinear segments as parallel through a primitive parallelogram and a doubling construction. The construction supplies the point needed to complete a local parallelogram.

A useful consequence is Theorem 16(vi): opposite sides of a primitive parallelogram are parallel in Suppes' sense.

For the midsegment statement, apply Theorem 11 to the cyclically ordered triangle ((B,C,A)). This yields the primitive parallelogram

[
Pigl(B,;Boplus C,;Aoplus C,;Aoplus Bigr).
]

One pair of opposite sides is therefore

[
B(Boplus C)
quad	ext{and}quad
(Aoplus C)(Aoplus B).
]

The first segment lies on the line (BC); the second is the same midsegment as ((Aoplus B)(Aoplus C)), with its endpoints reversed. Transferring parallelism along the collinear line (B,C,Boplus C), and then reversing endpoints when necessary, gives

[
(Aoplus B)(Aoplus C) parallel BC.
]

This is precisely the usual Midsegment Theorem.

## The bridge to GeometryBase

The project keeps `GeometryBase.lean` unchanged. Its public language uses `IsMidpoint`, `Collinear` and `Geo.Parallel), whereas Suppes uses operations and a primitive collinearity relation.

The class `SuppesMidsegmentBridge` records the interpretation between these two languages:

1. a `GeometryBase` midpoint agrees with the Suppes midpoint operation;
2. the two collinearity predicates agree;
3. Suppes parallelism is interpreted as `Geo.Parallel`.

There is one additional clause for the degenerate case. Suppes' Definition 3 deliberately excludes collinear parallel segments, while `MidsegmentTheorem` in the existing library is stated without a non-collinearity hypothesis. The bridge therefore states separately how the ambient geometry treats that case.

This is not a hidden proof step. It marks exactly where the two formal languages have different domains of application.

## Use in Finlay's proof

`FinlayProofSuppes.lean` has the same overall structure as the stable `FinlayProof.lean`. The only change is at the two places where the proof needs a midsegment parallelism:

- from the midpoints of (AB) and (AP), it obtains (FGparallel BP);
- from the midpoints of (AC) and (AP), it obtains (EGparallel CP).

The rest of Finlay's argument is unchanged: these parallelisms yield a parallelogram, its diagonals give the required midpoint, and the final collinearity establishes the median.

The result is a controlled comparison of two proofs with the same interface and conclusion but different foundational explanations.

## Files

- `SuppesAxioms.lean`, `SuppesCore.lean`, `SuppesTheorems.lean`: the constructive affine development, now under `Geometry.Suppes`;
- `MidsegmentParallelSuppes.lean`: the Suppes definition of parallelism, the relevant parallelogram consequence, and `MidsegmentTheoremSuppes`;
- `FinlayProofSuppes.lean`: the alternative Finlay proof.

The existing `MidsegmentParallel.lean` and `FinlayProof.lean` remain the reference synthetic development.

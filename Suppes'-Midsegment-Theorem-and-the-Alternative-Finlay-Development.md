# Suppes' Midsegment Theorem and the Alternative Finlay Development

## Purpose

This page explains the mathematical content of the Suppes-based alternative to the existing synthetic proof of the Midsegment Theorem. It is not a second implementation of the same code pattern. The two developments reach the same conclusion by different geometric ideas.

The original development proves the theorem through an auxiliary construction, SAS congruence, a parallelogram criterion, and a transfer of parallelism along a collinear line. The alternative development starts from Patrick Suppes' quantifier-free affine geometry, where midpoint and doubling are primitive operations and parallelism is defined only later.

## The theorem to be explained

Let $A,B,C$ be non-collinear points. Let $M$ be the midpoint of $AB$ and $N$ the midpoint of $AC$. The ordinary Midsegment Theorem is

$$
MN \parallel BC.
$$

The question is why this follows from midpoint algebra alone, without beginning from angles, similarity, or a primitive relation of parallelism.

## Suppes' affine primitives

Suppes uses three primitive notions:

- the midpoint operation $a \oplus b$;
- the doubling operation $a*b$;
- the ternary collinearity relation $L(a,b,c)$.

The point $a \oplus b$ is the constructed midpoint of $a$ and $b$. The point $a*b$ is the reflection of $a$ in $b$, so $b$ is the midpoint of $a$ and $a*b$.

The basic midpoint axioms include idempotency, commutativity, cancellation, and bicommutativity. Bicommutativity is the affine identity

$$
(a \oplus b) \oplus (c \oplus d) = (a \oplus c) \oplus (b \oplus d).
$$

It is the algebraic mechanism that replaces a coordinate calculation with midpoint constructions.

## Primitive parallelograms

Suppes defines a primitive parallelogram by

$$
P(a,b,c,d) \quad\Longleftrightarrow\quad T(a,b,c) \text{ and } a \oplus c = b \oplus d.
$$

Here $T(a,b,c)$ means that $a,b,c$ are not collinear. The defining equality says that the diagonals $ac$ and $bd$ have the same midpoint. Thus the parallelogram is recognized through a midpoint invariant, rather than by assuming that opposite sides are parallel.

## What Theorem 11 proves

For a triangle $T(a,b,c)$, Theorem 11 proves

$$
P\bigl(a, a \oplus b, b \oplus c, a \oplus c\bigr).
$$

In words: one vertex of the triangle and its three side midpoints form a primitive parallelogram.

There are two genuinely different parts of this claim.

### 1. Equality of the diagonal midpoints

The required diagonal equality reduces to

$$
(a \oplus b) \oplus (a \oplus c) = a \oplus (b \oplus c).
$$

To see why, insert the idempotent midpoint $a \oplus a=a$ and apply bicommutativity. This is the exact algebraic content of the familiar affine fact that the midpoint of the segment joining two midpoints is also the midpoint obtained by first taking the midpoint of the remaining side.

### 2. Non-collinearity

A primitive parallelogram also requires a triangle condition. The midpoint lifting axiom says that collinearity of the three constructed midpoint points would lift to collinearity of $a,b,c$. Therefore the original triangle hypothesis rules out the degenerate configuration.

Finally, the cyclic permutation theorem for primitive parallelograms puts the constructed vertices in the order used by Theorem 11.

## From Theorem 11 to the line of midpoints

Suppes defines parallel segments only after primitive parallelograms have been introduced. Definition 3 uses a local parallelogram and the doubling operation. Theorem 16(vi) then states, in particular, that opposite sides of a primitive parallelogram are parallel in this derived sense.

Apply Theorem 11 not to $(A,B,C)$, but to the cyclically reordered triangle $(B,C,A)$. It gives

$$
P\bigl(B, B \oplus C, A \oplus C, A \oplus B\bigr).
$$

The opposite sides include $B(B \oplus C)$ and $(A \oplus C)(A \oplus B)$. The first lies on the line $BC$. The second is the line of midpoints, with its endpoints reversed. Consequently, after transferring parallelism along the collinear points $B,C,B\oplus C$ and reversing endpoints, we obtain

$$
(A \oplus B)(A \oplus C) \parallel BC.
$$

This is the usual Midsegment Theorem. The important point is that the conclusion is not an extra axiom: it emerges from midpoint algebra, non-collinearity, and the parallelogram definition.

## The interface with GeometryBase

The existing library uses the public notions IsMidpoint, Collinear, and Geo.Parallel. Suppes' theory instead uses operations and its own collinearity predicate. The class SuppesMidsegmentBridge makes the translation explicit:

1. a GeometryBase midpoint is identified with the value of the Suppes midpoint operation;
2. the two collinearity relations are identified;
3. derived Suppes parallelism is interpreted as Geo.Parallel.

One clause deals separately with degenerate configurations. Suppes' Definition 3 excludes collinear parallel segments, while the existing Midsegment Theorem is stated without a non-collinearity hypothesis. This is a real difference in the domains of the two formalisms, so the bridge records it openly rather than concealing it inside an automated conversion.

## Role in Finlay's proof

The alternative file FinlayProofSuppes has the same architecture as the stable FinlayProof. It changes only the two uses of the Midsegment Theorem:

- the midpoints of $AB$ and $AP$ yield $FG \parallel BP$;
- the midpoints of $AC$ and $AP$ yield $EG \parallel CP$.

The rest is unchanged. The two parallel relations produce a parallelogram, the diagonals of that parallelogram provide the required midpoint, and collinearity then shows that the relevant line is a median.

Thus the project now has two comparable explanations of the same Finlay argument: a synthetic construction route and a constructive affine route through Suppes' midpoint geometry.

## Reference

Patrick Suppes, Quantifier-Free Axioms for Constructive Affine Plane Geometry, Synthese 125 (2000), 263-281.

The relevant results are Theorem 11 (the midpoint parallelogram), Definition 3 (parallel segments), and Theorem 16(vi) (parallel opposite sides of a primitive parallelogram).
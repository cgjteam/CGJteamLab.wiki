---
layout: default
---

# Suppes Constructive Affine Geometry
# Part I - The Midsegment Theorem

**CGJteam Lab**

---

# 1. Introduction

## 1.1 Motivation

Patrick Suppes' paper *Quantifier-Free Axioms for Constructive Affine Plane Geometry*
proposes an unusual foundation for affine geometry.

Instead of introducing lines, parallelism or incidence as primitive concepts,
the entire theory is developed from only two constructive operations together
with a primitive collinearity relation.

The primitive operations are

- midpoint,
- doubling,

and the primitive relation is

- collinearity.

Every geometric construction appearing later in the paper is expressed only
through these three primitive notions. This makes the theory completely
constructive and avoids the use of existential axioms for geometric
constructions. :contentReference[oaicite:0]{index=0}

---

## 1.2 Objective of this document

The purpose of this document is not to reproduce Suppes' paper.

Instead, its goal is to provide a detailed mathematical commentary together
with the corresponding Lean formalization developed in the CGJteam Lab
project.

Throughout the document we pursue three complementary objectives.

First, every theorem is reconstructed from the original paper.

Second, every algebraic manipulation involving the midpoint operation is
expanded into complete calculations. In the original article many of these
calculations are omitted or summarized in a single sentence because of space
limitations.

Third, every mathematical object introduced by Suppes is related to its Lean
counterpart, making the formal development easier to understand.

---

## 1.3 Scope

This first part is devoted entirely to the classical Midsegment Theorem,
which appears as Theorem 11 in Suppes' paper.

Although the theorem itself is classical, the proof is fundamentally
different from the traditional Euclidean argument.

No notion of parallel line is used during the construction.

Instead, the proof proceeds through

- midpoint identities,
- primitive parallelograms,
- permutation properties of parallelograms.

Only at the end does the familiar geometric interpretation emerge.

This midpoint-oriented viewpoint is characteristic of Suppes' constructive
approach and serves as the foundation for the remaining developments of the
paper.

---

## 1.4 Structure of the document

The exposition follows the mathematical organization of Suppes' theory.

We begin with the primitive operations and axioms.

Next we develop the algebra of midpoint identities.

Primitive parallelograms are then introduced and studied.

Finally we reconstruct the complete proof of the Midsegment Theorem together
with its Lean formalization.

Unlike the original article, every intermediate calculation is presented in
full detail.

---

# 2. Primitive Operations

## 2.1 Constructive Philosophy

The defining feature of Suppes' approach is that geometric constructions
replace existential axioms.

Rather than asserting that certain points exist, the theory provides explicit
operations that construct them.

Every point appearing in a proof is therefore obtained by a finite sequence
of applications of primitive operations.

This viewpoint follows the classical constructive tradition of Greek
geometry while remaining entirely within first-order equational reasoning. :contentReference[oaicite:0]{index=0}

---

## 2.2 The Midpoint Operation

The first primitive operation is the midpoint operation

```
a ⊕ b.
```

Geometrically, the point

```
a ⊕ b
```

is intended to represent the midpoint of the segment joining the points
`a` and `b`.

Unlike classical geometry, no existence theorem is required.

The midpoint is introduced directly as a primitive binary operation.

This operation satisfies four fundamental axioms.

### (B1) Idempotency

```
a ⊕ a = a
```

The midpoint of a degenerate segment is the endpoint itself.

---

### (B2) Commutativity

```
a ⊕ b = b ⊕ a
```

Changing the order of the endpoints does not change the midpoint.

---

### (B3) Bicommutativity

```
(a ⊕ b) ⊕ (c ⊕ d)
=
(a ⊕ c) ⊕ (b ⊕ d)
```

This is the characteristic algebraic identity of midpoint geometry.

Unlike ordinary commutativity or associativity, bicommutativity relates the
midpoints of four different points.

Many of the subsequent calculations in the theory consist of repeated
applications of this identity.

---

### (B4) Cancellation

```
a ⊕ b = a ⊕ c
    ⇒
b = c
```

The midpoint operation is cancellative in its second argument.

This property plays a central role in uniqueness arguments throughout the
paper.

---

## 2.3 The Doubling Operation

The second primitive operation is

```
a * b.
```

Geometrically,

```
a * b
```

is obtained by extending the segment from `a` through `b` by the same
distance.

Equivalently,

```
b
```

is the midpoint of the segment joining

```
a
```

and

```
a * b.
```

Unlike the midpoint operation, doubling is not commutative.

Suppes therefore introduces separate cancellation axioms.

### (D1) Antisymmetry

```
a * b = b * a
    ⇒
a = b
```

---

### (D2) Left Cancellation

```
a * b = a * c
    ⇒
b = c
```

---

### (D3) Right Cancellation

```
a * b = c * b
    ⇒
a = c
```

---

## 2.4 Reduction

The midpoint and doubling operations are connected by the reduction axiom

```
a ⊕ (a * b) = b.
```

This identity expresses that doubling is the inverse construction of taking
a midpoint.

It is one of the most frequently used identities in the entire theory,
appearing already in the proof of Theorem 4 and repeatedly in later
constructions. :contentReference[oaicite:1]{index=1}

---

## 2.5 Primitive Collinearity

The only primitive relation is

```
L(a,b,c).
```

It states that the three points are collinear.

No primitive notion of line is introduced.

Instead, lines appear only implicitly through collections of collinear
points.

This is consistent with Suppes' general philosophy of minimizing the number
of primitive geometric concepts. :contentReference[oaicite:2]{index=2}

---

## 2.6 Lean Correspondence

The Lean implementation follows the notation of the paper closely.

| Suppes | Lean |
|--------|------|
| `a ⊕ b` | `Mid a b` |
| `a * b` | `Dbl a b` |
| `L(a,b,c)` | `Col a b c` |

The mathematical notation used throughout this document therefore translates
almost directly into the corresponding Lean definitions.

---

# 3. Midpoint Algebra

## 3.1 More Than a Geometric Construction

At first sight the midpoint operation appears to be merely a geometric
construction.

Suppes' theory reveals a much deeper structure.

The operation

```
a ⊕ b
```

behaves like an algebraic operator satisfying a remarkably rich collection
of identities.

Many geometric theorems appearing later in the paper are in fact
consequences of purely algebraic manipulations involving midpoint
expressions.

The geometry emerges only after these identities have been interpreted
geometrically.

---

## 3.2 The Fundamental Identity

The first nontrivial result of the theory is Theorem 2.

### Theorem 2 (Self-distributivity)

```
(a ⊕ b) ⊕ c
=
(a ⊕ c) ⊕ (b ⊕ c)
```

Suppes derives this identity from only two axioms:

- idempotency,
- bicommutativity. :contentReference[oaicite:0]{index=0}

Although the proof occupies only a single line in the paper, this identity
becomes one of the principal tools used throughout the remainder of the
development.

---

## 3.3 Detailed Derivation

Starting from

```
(a ⊕ b) ⊕ c
```

we first apply idempotency,

```
c = c ⊕ c.
```

Therefore

```
(a ⊕ b) ⊕ c

=
(a ⊕ b) ⊕ (c ⊕ c).
```

Applying bicommutativity,

```
(a ⊕ b) ⊕ (c ⊕ c)

=
(a ⊕ c) ⊕ (b ⊕ c).
```

This is exactly the desired identity.

The proof uses only two axioms:

- (B1),
- (B3).

No geometric argument is involved.

---

## 3.4 Why This Identity Matters

At first glance the theorem appears rather technical.

Its importance becomes clear in later sections.

Whenever midpoint expressions become nested,

```
(a ⊕ b) ⊕ (c ⊕ d)
```

or

```
(a ⊕ b) ⊕ c,
```

Theorem 2 allows them to be rewritten into a canonical form.

Nearly every substantial calculation in the proof of the Midsegment
Theorem depends on repeated applications of this identity.

---

## 3.5 First Example

Consider the expression

```
(a ⊕ b) ⊕ (a ⊕ c).
```

Applying bicommutativity gives

```
(a ⊕ a) ⊕ (b ⊕ c).
```

Using idempotency,

```
a ⊕ a = a,
```

we obtain

```
a ⊕ (b ⊕ c).
```

This calculation will later appear naturally in the proof of the
Midsegment Theorem.

For this reason we shall repeatedly use the shorthand

```
(a ⊕ b) ⊕ (a ⊕ c)

=
a ⊕ (b ⊕ c).
```

although every occurrence can always be expanded into applications of
(B3) followed by (B1).

---

## 3.6 Lean Formalization

The theorem is formalized in Lean as

```lean
midpoint_left_distrib
```

Its proof mirrors Suppes' original argument almost exactly.

The Lean implementation makes explicit the two algebraic rewrites that are
performed implicitly in the paper.

Consequently, every later midpoint calculation can invoke this theorem as a
single rewriting step rather than repeatedly unfolding axioms (B1) and
(B3).

---

# 4. Primitive Parallelograms

## 4.1 A Different View of Parallelism

In classical affine geometry the notion of parallelism is primitive.

Parallelograms are then defined as quadrilaterals having two pairs of
parallel opposite sides.

Suppes reverses this order completely.

Parallelism is not assumed.

Instead, primitive parallelograms are introduced first, and the notion of
parallel segments is defined only much later in terms of these primitive
objects. :contentReference[oaicite:0]{index=0}

This reversal is one of the most distinctive features of the constructive
development.

---

## 4.2 Triangles

Before defining primitive parallelograms, Suppes introduces the notion of a
triangle.

Rather than defining a triangle positively, he simply declares it to be the
negation of collinearity.

### Definition 1

```
T(a,b,c)
```

holds if and only if

```
¬L(a,b,c).
```

Thus a triangle is nothing more than a triple of non-collinear points. :contentReference[oaicite:1]{index=1}

---

## 4.3 Primitive Parallelograms

The central definition of the affine theory is the following.

### Definition 2

```
P(a,b,c,d)

iff

T(a,b,c)

and

a ⊕ c = b ⊕ d.
```

The second condition states that the two diagonals have the same midpoint.

This familiar property of Euclidean parallelograms now becomes the defining
property of the object itself. :contentReference[oaicite:2]{index=2}

---

## 4.4 Geometric Interpretation

Suppes' definition replaces an incidence property by an algebraic identity.

Instead of asking whether opposite sides are parallel, we ask whether the
midpoints of the two diagonals coincide.

```
a ----- b
 \     /
  \   /
   \ /
   / \
  /   \
 /     \
d ----- c
```

The equality

```
a ⊕ c = b ⊕ d
```

states that both diagonals share the same midpoint.

The additional triangle condition prevents degenerate configurations.

---

## 4.5 Why the Triangle Condition is Necessary

Without the requirement

```
T(a,b,c),
```

the midpoint identity alone would admit degenerate configurations.

For example, if

```
a = b = c = d,
```

then

```
a ⊕ c = b ⊕ d
```

holds trivially.

Such configurations clearly should not be regarded as parallelograms.

The non-collinearity hypothesis excludes these pathological cases and
ensures that primitive parallelograms behave as genuine affine
quadrilaterals. :contentReference[oaicite:3]{index=3}

---

## 4.6 Lean Definition

The corresponding Lean definition is

```lean
def PrimParallelogram
    (A B C D : Point) : Prop :=
  PrimTriangle A B C ∧
  Mid A C = Mid B D
```

where

```lean
def PrimTriangle
```

is defined as the negation of collinearity.

The Lean formalization therefore reproduces Suppes' definition without any
additional assumptions.

---

## 4.7 Consequences

Several important facts follow immediately from this definition.

The midpoint identity

```
a ⊕ c = b ⊕ d
```

is symmetric.

Consequently, many permutation properties of primitive parallelograms are
already suggested by the algebra of the midpoint operation.

The remaining work consists in proving that the associated triangle
condition is preserved under these permutations.

This becomes the content of Theorems 5 through 10 and forms the algebraic
foundation of the Midsegment Theorem.

---

# 5. Elementary Theory of Primitive Parallelograms

The definition of a primitive parallelogram is remarkably compact.

Nevertheless, a substantial amount of geometric structure can already be
derived from it.

Theorems 5 through 10 establish the elementary theory of primitive
parallelograms. Although each theorem appears modest when viewed
individually, together they provide the algebraic infrastructure required
for the proof of the Midsegment Theorem.

---

## 5.1 Theorem 5

The first result excludes one particular degenerate arrangement.

### Theorem 5

If

```
P(a,b,c,d),
```

then

```
¬P(a,c,b,d).
```

The proof is purely algebraic.

Assuming both midpoint identities,

```
a ⊕ b = c ⊕ d
```

and

```
a ⊕ c = b ⊕ d,
```

bicommutativity immediately gives

```
(a ⊕ b) ⊕ (c ⊕ d)

=

(a ⊕ c) ⊕ (b ⊕ d).
```

Since each side now contains two identical midpoint expressions,
idempotency reduces the equality to

```
a ⊕ b

=

a ⊕ c.
```

Cancellation therefore yields

```
b = c,
```

contradicting the triangle condition. :contentReference[oaicite:0]{index=0}

---

## 5.2 Theorem 6

The next theorem establishes uniqueness.

### Theorem 6

If

```
P(a,b,c,d)

and

P(a,b,c,d'),
```

then

```
d = d'.
```

The proof consists of a single application of the cancellation axiom.

Indeed,

```
a ⊕ c = b ⊕ d

=

b ⊕ d',
```

and therefore

```
d = d'.
```

This result shows that three vertices determine the fourth vertex uniquely. :contentReference[oaicite:1]{index=1}

---

## 5.3 Theorem 7

Having proved uniqueness, Suppes immediately constructs the missing
vertex.

### Theorem 7

If

```
T(a,b,c),
```

then

```
P(c,a,b,a*(b⊕c)).
```

This theorem is the constructive counterpart of the classical statement
that a parallelogram can be completed from three vertices.

Instead of asserting existence, the fourth vertex is produced explicitly by
the doubling operation.

The proof combines only

- commutativity of the midpoint operation,
- the reduction axiom.

No appeal is made to coordinates or parallel lines. :contentReference[oaicite:2]{index=2}

---

## 5.4 Summary

The first three parallelogram theorems establish three fundamental facts.

| Theorem | Purpose |
|---------|---------|
| 5 | eliminates a degenerate permutation |
| 6 | uniqueness of the fourth vertex |
| 7 | explicit construction of the fourth vertex |

Together they show that primitive parallelograms behave exactly as one
expects from their classical geometric counterparts, despite being defined
solely through midpoint identities.

---

# 6. The Midpoint Triangle Construction

The previous section established the elementary properties of primitive
parallelograms.

The next theorem introduces an entirely different idea.

Instead of constructing a new parallelogram, Suppes constructs a new
triangle from the midpoints of an existing one.

This theorem becomes one of the key ingredients in all subsequent
arguments.

---

## 6.1 Statement

### Theorem 8

If

```
T(a,b,c),
```

then

```
T(a,(a⊕b),(a⊕c)).
```

In other words, replacing two vertices of a triangle by the corresponding
midpoints preserves non-collinearity. :contentReference[oaicite:0]{index=0}

---

## 6.2 Why the theorem is important

At first glance this result appears technical.

Its real role is much deeper.

The midpoint identity

```
a ⊕ c = b ⊕ d
```

alone does not guarantee that four points form a primitive
parallelogram.

The definition also requires

```
T(a,b,c).
```

Whenever the vertices of a primitive parallelogram are permuted,
Suppes must prove once again that the corresponding triple of vertices
remains non-collinear.

Theorem 8 is precisely the tool that makes these later arguments
possible.

---

## 6.3 Structure of the proof

The proof proceeds by contradiction.

Assume

```
L(a,(a⊕b),(a⊕c)).
```

The midpoint linearity axiom immediately gives

```
L(a,b,(a⊕b))
```

and

```
L(a,c,(a⊕c)).
```

Using the elementary properties of collinearity established in
Theorem 1, these three collinearities are combined to obtain

```
L(a,b,c),
```

contradicting the hypothesis

```
T(a,b,c).
```

Thus the midpoint construction preserves triangularity. :contentReference[oaicite:1]{index=1}

---

## 6.4 The geometric meaning

This theorem has a natural geometric interpretation.

Suppose we begin with an arbitrary triangle.

Taking the midpoint of one side obviously produces another point on
that side.

Taking the midpoint of a second adjacent side produces another point on
the second side.

Theorem 8 asserts that these two midpoint constructions never collapse
the triangle into a line.

The resulting three points always determine another triangle.

This elementary observation later prevents several degenerate
configurations in the theory of primitive parallelograms.

---

## 6.5 Lean formalization

In the Lean library this theorem appears as

```lean
midpoint_triangle
```

The formal proof follows the same contradiction argument as Suppes.

The proof depends only on

- midpoint linearity,
- elementary properties of collinearity,
- the midpoint fixed-point theorem.

No properties of parallelograms are used.

---

## 6.6 Looking ahead

Although Theorem 8 mentions only triangles and midpoints, its influence
extends much further.

The theorem is used repeatedly in the proof of Theorem 9 to eliminate
degenerate permutations of primitive parallelograms.

Consequently, it becomes an indispensable ingredient in the proof of the
Midsegment Theorem developed in the next chapters.

---

# 7. Permutation Theory of Primitive Parallelograms

The definition of a primitive parallelogram is asymmetric.

Indeed,

```
P(a,b,c,d)
```

is defined using the ordered triple

```
(a,b,c)
```

together with the midpoint identity

```
a ⊕ c = b ⊕ d.
```

At first sight there is no reason to expect that exchanging the vertices
should again produce a primitive parallelogram.

The purpose of the next two theorems is precisely to establish this
invariance.

They show that primitive parallelograms possess the same symmetry that
ordinary Euclidean parallelograms enjoy.

---

## 7.1 The role of permutations

Suppose that

```
P(a,b,c,d)
```

has already been established.

During later proofs one frequently encounters the same four points in a
different order,

```
P(b,c,d,a),
```

or

```
P(c,d,a,b),
```

or

```
P(d,a,b,c).
```

If each new ordering had to be proved from first principles, every later
argument would become unnecessarily complicated.

Instead, Suppes proves once and for all that these cyclic permutations
preserve the parallelogram structure.

---

## 7.2 Theorem 9

Theorem 9 establishes the first nontrivial permutation.

### Theorem 9

If

```
P(a,b,c,d),
```

then

```
P(b,c,d,a).
```

The midpoint equality follows almost immediately.

Indeed,

```
a ⊕ c = b ⊕ d
```

is symmetric, so it may simply be rewritten as

```
b ⊕ d = c ⊕ a.
```

The real difficulty lies elsewhere.

One must prove that

```
T(b,c,d)
```

holds.

This occupies most of the proof.

The argument combines

- Theorem 7,
- Theorem 8,
- Theorem 6,

together with several applications of midpoint identities.

Thus Theorem 9 is primarily a theorem about preserving
non-collinearity rather than about midpoint algebra. :contentReference[oaicite:0]{index=0}

---

## 7.3 Why the proof is surprisingly long

The midpoint equation is preserved almost automatically.

The obstacle is always the triangle condition.

Every permutation changes the triple appearing in the definition

```
P(x,y,z,w).
```

Consequently, each new ordering requires an independent proof that the
new first three vertices are still non-collinear.

This explains why the proof is considerably longer than the definition
itself might suggest.

---

## 7.4 Lean reconstruction

In the Lean formalization the midpoint part of the proof occupies only a
few rewriting steps.

The majority of the formal proof is devoted to reconstructing the
triangle argument that Suppes compresses into a few lines.

This illustrates a recurring phenomenon in formal verification.

The algebraic equalities are usually straightforward.

The incidence arguments require substantially more work because every
implicit inference must be made explicit.

---

## 7.5 Consequences

Once Theorem 9 has been established, primitive parallelograms acquire a
cyclic symmetry.

The vertices may now be rotated without changing the geometric object.

This symmetry becomes an essential ingredient of the proof of the
Midsegment Theorem.

Without it, the final construction cannot be completed.



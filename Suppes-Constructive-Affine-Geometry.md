---
layout: default
---

# Suppes Constructive Affine Geometry

# Part I - The Midsegment Theorem

**CGJteam Lab**

> **Document status.** This page is a mathematical commentary on Suppes'
> constructive affine geometry and its Lean reconstruction. It is not a
> reference description of the current project architecture. For the
> current library structure, see the project architecture and Geometry
> Library documentation.

------------------------------------------------------------------------

# 1. Introduction

## 1.1 Motivation

Patrick Suppes' paper *Quantifier-Free Axioms for Constructive Affine
Plane Geometry* proposes an unusual foundation for affine geometry.

Instead of introducing lines, parallelism or incidence as primitive
concepts, the entire theory is developed from only two constructive
operations together with a primitive collinearity relation.

The primitive operations are

-   midpoint,
-   doubling,

and the primitive relation is

-   collinearity.

Every geometric construction appearing later in the paper is expressed
only through these three primitive notions. This makes the theory
completely constructive and avoids the use of existential axioms for
geometric constructions.

------------------------------------------------------------------------

## 1.2 Objective of this document

The purpose of this document is not to reproduce Suppes' paper.

Instead, its goal is to provide a detailed mathematical commentary
together with the corresponding Lean formalization developed in the
CGJteam Lab project.

Throughout the document we pursue three complementary objectives.

First, every theorem is reconstructed from the original paper.

Second, every algebraic manipulation involving the midpoint operation is
expanded into complete calculations. In the original article many of
these calculations are omitted or summarized in a single sentence
because of space limitations.

Third, every mathematical object introduced by Suppes is related to its
Lean counterpart, making the formal development easier to understand.

------------------------------------------------------------------------

## 1.3 Scope

This first part is devoted entirely to the classical Midsegment Theorem,
which appears as Theorem 11 in Suppes' paper.

Although the theorem itself is classical, the proof is fundamentally
different from the traditional Euclidean argument.

No notion of parallel line is used during the construction.

Instead, the proof proceeds through

-   midpoint identities,
-   primitive parallelograms,
-   permutation properties of parallelograms.

Only at the end does the familiar geometric interpretation emerge.

This midpoint-oriented viewpoint is characteristic of Suppes'
constructive approach and serves as the foundation for the remaining
developments of the paper.

------------------------------------------------------------------------

## 1.4 Structure of the document

The exposition follows the mathematical organization of Suppes' theory.

We begin with the primitive operations and axioms.

Next we develop the algebra of midpoint identities.

Primitive parallelograms are then introduced and studied.

Finally we reconstruct the complete proof of the Midsegment Theorem
together with its Lean formalization.

Unlike the original article, every intermediate calculation is presented
in full detail.

------------------------------------------------------------------------

# 2. Primitive Operations

## 2.1 Constructive Philosophy

The defining feature of Suppes' approach is that geometric constructions
replace existential axioms.

Rather than asserting that certain points exist, the theory provides
explicit operations that construct them.

Every point appearing in a proof is therefore obtained by a finite
sequence of applications of primitive operations.

This viewpoint follows the classical constructive tradition of Greek
geometry while remaining entirely within first-order equational
reasoning.

------------------------------------------------------------------------

## 2.2 The Midpoint Operation

The first primitive operation is the midpoint operation

    a ⊕ b.

Geometrically, the point

    a ⊕ b

is intended to represent the midpoint of the segment joining the points
`a` and `b`.

Unlike classical geometry, no existence theorem is required.

The midpoint is introduced directly as a primitive binary operation.

This operation satisfies four fundamental axioms.

### (B1) Idempotency

    a ⊕ a = a

The midpoint of a degenerate segment is the endpoint itself.

------------------------------------------------------------------------

### (B2) Commutativity

    a ⊕ b = b ⊕ a

Changing the order of the endpoints does not change the midpoint.

------------------------------------------------------------------------

### (B3) Bicommutativity

    (a ⊕ b) ⊕ (c ⊕ d)
    =
    (a ⊕ c) ⊕ (b ⊕ d)

This is the characteristic algebraic identity of midpoint geometry.

Unlike ordinary commutativity or associativity, bicommutativity relates
the midpoints of four different points.

Many of the subsequent calculations in the theory consist of repeated
applications of this identity.

------------------------------------------------------------------------

### (B4) Cancellation

    a ⊕ b = a ⊕ c
        ⇒
    b = c

The midpoint operation is cancellative in its second argument.

This property plays a central role in uniqueness arguments throughout
the paper.

------------------------------------------------------------------------

## 2.3 The Doubling Operation

The second primitive operation is

    a * b.

Geometrically,

    a * b

is obtained by extending the segment from `a` through `b` by the same
distance.

Equivalently,

    b

is the midpoint of the segment joining

    a

and

    a * b.

Unlike the midpoint operation, doubling is not commutative.

Suppes therefore introduces separate cancellation axioms.

### (D1) Antisymmetry

    a * b = b * a
        ⇒
    a = b

------------------------------------------------------------------------

### (D2) Left Cancellation

    a * b = a * c
        ⇒
    b = c

------------------------------------------------------------------------

### (D3) Right Cancellation

    a * b = c * b
        ⇒
    a = c

------------------------------------------------------------------------

## 2.4 Reduction

The midpoint and doubling operations are connected by the reduction
axiom

    a ⊕ (a * b) = b.

This identity expresses that doubling is the inverse construction of
taking a midpoint.

It is one of the most frequently used identities in the entire theory,
appearing already in the proof of Theorem 4 and repeatedly in later
constructions.

------------------------------------------------------------------------

## 2.5 Primitive Collinearity

The only primitive relation is

    L(a,b,c).

It states that the three points are collinear.

No primitive notion of line is introduced.

Instead, lines appear only implicitly through collections of collinear
points.

This is consistent with Suppes' general philosophy of minimizing the
number of primitive geometric concepts.

------------------------------------------------------------------------

## 2.6 Lean Correspondence

The Lean implementation follows the notation of the paper closely.

  Suppes       Lean
  ------------ -------------
  `a ⊕ b`      `Mid a b`
  `a * b`      `Dbl a b`
  `L(a,b,c)`   `Col a b c`

The mathematical notation used throughout this document therefore
translates almost directly into the corresponding Lean definitions.

------------------------------------------------------------------------

# 3. Midpoint Algebra

## 3.1 More Than a Geometric Construction

At first sight the midpoint operation appears to be merely a geometric
construction.

Suppes' theory reveals a much deeper structure.

The operation

    a ⊕ b

behaves like an algebraic operator satisfying a remarkably rich
collection of identities.

Many geometric theorems appearing later in the paper are in fact
consequences of purely algebraic manipulations involving midpoint
expressions.

The geometry emerges only after these identities have been interpreted
geometrically.

------------------------------------------------------------------------

## 3.2 The Fundamental Identity

The first nontrivial result of the theory is Theorem 2.

### Theorem 2 (Self-distributivity)

    (a ⊕ b) ⊕ c
    =
    (a ⊕ c) ⊕ (b ⊕ c)

Suppes derives this identity from only two axioms:

-   idempotency,
-   bicommutativity.

Although the proof occupies only a single line in the paper, this
identity becomes one of the principal tools used throughout the
remainder of the development.

------------------------------------------------------------------------

## 3.3 Detailed Derivation

Starting from

    (a ⊕ b) ⊕ c

we first apply idempotency,

    c = c ⊕ c.

Therefore

    (a ⊕ b) ⊕ c

    =
    (a ⊕ b) ⊕ (c ⊕ c).

Applying bicommutativity,

    (a ⊕ b) ⊕ (c ⊕ c)

    =
    (a ⊕ c) ⊕ (b ⊕ c).

This is exactly the desired identity.

The proof uses only two axioms:

-   (B1),
-   (B3).

No geometric argument is involved.

------------------------------------------------------------------------

## 3.4 Why This Identity Matters

At first glance the theorem appears rather technical.

Its importance becomes clear in later sections.

Whenever midpoint expressions become nested,

    (a ⊕ b) ⊕ (c ⊕ d)

or

    (a ⊕ b) ⊕ c,

Theorem 2 allows them to be rewritten into a canonical form.

Nearly every substantial calculation in the proof of the Midsegment
Theorem depends on repeated applications of this identity.

------------------------------------------------------------------------

## 3.5 First Example

Consider the expression

    (a ⊕ b) ⊕ (a ⊕ c).

Applying bicommutativity gives

    (a ⊕ a) ⊕ (b ⊕ c).

Using idempotency,

    a ⊕ a = a,

we obtain

    a ⊕ (b ⊕ c).

This calculation will later appear naturally in the proof of the
Midsegment Theorem.

For this reason we shall repeatedly use the shorthand

    (a ⊕ b) ⊕ (a ⊕ c)

    =
    a ⊕ (b ⊕ c).

although every occurrence can always be expanded into applications of
(B3) followed by (B1).

------------------------------------------------------------------------

## 3.6 Lean Formalization

The theorem is formalized in Lean as

``` lean
midpoint_left_distrib
```

Its proof mirrors Suppes' original argument almost exactly.

The Lean implementation makes explicit the two algebraic rewrites that
are performed implicitly in the paper.

Consequently, every later midpoint calculation can invoke this theorem
as a single rewriting step rather than repeatedly unfolding axioms (B1)
and (B3).

------------------------------------------------------------------------

# 4. Primitive Parallelograms

## 4.1 A Different View of Parallelism

In classical affine geometry the notion of parallelism is primitive.

Parallelograms are then defined as quadrilaterals having two pairs of
parallel opposite sides.

Suppes reverses this order completely.

Parallelism is not assumed.

Instead, primitive parallelograms are introduced first, and the notion
of parallel segments is defined only much later in terms of these
primitive objects.

This reversal is one of the most distinctive features of the
constructive development.

------------------------------------------------------------------------

## 4.2 Triangles

Before defining primitive parallelograms, Suppes introduces the notion
of a triangle.

Rather than defining a triangle positively, he simply declares it to be
the negation of collinearity.

### Definition 1

    T(a,b,c)

holds if and only if

    ¬L(a,b,c).

Thus a triangle is nothing more than a triple of non-collinear points.

------------------------------------------------------------------------

## 4.3 Primitive Parallelograms

The central definition of the affine theory is the following.

### Definition 2

    P(a,b,c,d)

    iff

    T(a,b,c)

    and

    a ⊕ c = b ⊕ d.

The second condition states that the two diagonals have the same
midpoint.

This familiar property of Euclidean parallelograms now becomes the
defining property of the object itself.

------------------------------------------------------------------------

## 4.4 Geometric Interpretation

Suppes' definition replaces an incidence property by an algebraic
identity.

Instead of asking whether opposite sides are parallel, we ask whether
the midpoints of the two diagonals coincide.

    a ----- b
     \     /
      \   /
       \ /
       / \
      /   \
     /     \
    d ----- c

The equality

    a ⊕ c = b ⊕ d

states that both diagonals share the same midpoint.

The additional triangle condition prevents degenerate configurations.

------------------------------------------------------------------------

## 4.5 Why the Triangle Condition is Necessary

Without the requirement

    T(a,b,c),

the midpoint identity alone would admit degenerate configurations.

For example, if

    a = b = c = d,

then

    a ⊕ c = b ⊕ d

holds trivially.

Such configurations clearly should not be regarded as parallelograms.

The non-collinearity hypothesis excludes these pathological cases and
ensures that primitive parallelograms behave as genuine affine
quadrilaterals.

------------------------------------------------------------------------

## 4.6 Lean Definition

The corresponding Lean definition is

``` lean
def PrimParallelogram
    (A B C D : Point) : Prop :=
  PrimTriangle A B C ∧
  Mid A C = Mid B D
```

where

``` lean
def PrimTriangle
```

is defined as the negation of collinearity.

The Lean formalization therefore reproduces Suppes' definition without
any additional assumptions.

------------------------------------------------------------------------

## 4.7 Consequences

Several important facts follow immediately from this definition.

The midpoint identity

    a ⊕ c = b ⊕ d

is symmetric.

Consequently, many permutation properties of primitive parallelograms
are already suggested by the algebra of the midpoint operation.

The remaining work consists in proving that the associated triangle
condition is preserved under these permutations.

This becomes the content of Theorems 5 through 10 and forms the
algebraic foundation of the Midsegment Theorem.

------------------------------------------------------------------------

# 5. Elementary Theory of Primitive Parallelograms

The definition of a primitive parallelogram is remarkably compact.

Nevertheless, a substantial amount of geometric structure can already be
derived from it.

Theorems 5 through 10 establish the elementary theory of primitive
parallelograms. Although each theorem appears modest when viewed
individually, together they provide the algebraic infrastructure
required for the proof of the Midsegment Theorem.

------------------------------------------------------------------------

## 5.1 Theorem 5

The first result excludes one particular degenerate arrangement.

### Theorem 5

If

    P(a,b,c,d),

then

    ¬P(a,c,b,d).

The proof is purely algebraic.

Assuming both midpoint identities,

    a ⊕ b = c ⊕ d

and

    a ⊕ c = b ⊕ d,

bicommutativity immediately gives

    (a ⊕ b) ⊕ (c ⊕ d)

    =

    (a ⊕ c) ⊕ (b ⊕ d).

Since each side now contains two identical midpoint expressions,
idempotency reduces the equality to

    a ⊕ b

    =

    a ⊕ c.

Cancellation therefore yields

    b = c,

contradicting the triangle condition.

------------------------------------------------------------------------

## 5.2 Theorem 6

The next theorem establishes uniqueness.

### Theorem 6

If

    P(a,b,c,d)

    and

    P(a,b,c,d'),

then

    d = d'.

The proof consists of a single application of the cancellation axiom.

Indeed,

    a ⊕ c = b ⊕ d

    =

    b ⊕ d',

and therefore

    d = d'.

This result shows that three vertices determine the fourth vertex
uniquely.

------------------------------------------------------------------------

## 5.3 Theorem 7

Having proved uniqueness, Suppes immediately constructs the missing
vertex.

### Theorem 7

If

    T(a,b,c),

then

    P(c,a,b,a*(b⊕c)).

This theorem is the constructive counterpart of the classical statement
that a parallelogram can be completed from three vertices.

Instead of asserting existence, the fourth vertex is produced explicitly
by the doubling operation.

The proof combines only

-   commutativity of the midpoint operation,
-   the reduction axiom.

No appeal is made to coordinates or parallel lines.

------------------------------------------------------------------------

## 5.4 Summary

The first three parallelogram theorems establish three fundamental
facts.

  Theorem   Purpose
  --------- --------------------------------------------
  5         eliminates a degenerate permutation
  6         uniqueness of the fourth vertex
  7         explicit construction of the fourth vertex

Together they show that primitive parallelograms behave exactly as one
expects from their classical geometric counterparts, despite being
defined solely through midpoint identities.

------------------------------------------------------------------------

# 6. The Midpoint Triangle Construction

The previous section established the elementary properties of primitive
parallelograms.

The next theorem introduces an entirely different idea.

Instead of constructing a new parallelogram, Suppes constructs a new
triangle from the midpoints of an existing one.

This theorem becomes one of the key ingredients in all subsequent
arguments.

------------------------------------------------------------------------

## 6.1 Statement

### Theorem 8

If

    T(a,b,c),

then

    T(a,(a⊕b),(a⊕c)).

In other words, replacing two vertices of a triangle by the
corresponding midpoints preserves non-collinearity.

------------------------------------------------------------------------

## 6.2 Why the theorem is important

At first glance this result appears technical.

Its real role is much deeper.

The midpoint identity

    a ⊕ c = b ⊕ d

alone does not guarantee that four points form a primitive
parallelogram.

The definition also requires

    T(a,b,c).

Whenever the vertices of a primitive parallelogram are permuted, Suppes
must prove once again that the corresponding triple of vertices remains
non-collinear.

Theorem 8 is precisely the tool that makes these later arguments
possible.

------------------------------------------------------------------------

## 6.3 Structure of the proof

The proof proceeds by contradiction.

Assume

    L(a,(a⊕b),(a⊕c)).

The midpoint linearity axiom immediately gives

    L(a,b,(a⊕b))

and

    L(a,c,(a⊕c)).

Using the elementary properties of collinearity established in Theorem
1, these three collinearities are combined to obtain

    L(a,b,c),

contradicting the hypothesis

    T(a,b,c).

Thus the midpoint construction preserves triangularity.

------------------------------------------------------------------------

## 6.4 The geometric meaning

This theorem has a natural geometric interpretation.

Suppose we begin with an arbitrary triangle.

Taking the midpoint of one side obviously produces another point on that
side.

Taking the midpoint of a second adjacent side produces another point on
the second side.

Theorem 8 asserts that these two midpoint constructions never collapse
the triangle into a line.

The resulting three points always determine another triangle.

This elementary observation later prevents several degenerate
configurations in the theory of primitive parallelograms.

------------------------------------------------------------------------

## 6.5 Lean formalization

In the Lean library this theorem appears as

``` lean
midpoint_triangle
```

The formal proof follows the same contradiction argument as Suppes.

The proof depends only on

-   midpoint linearity,
-   elementary properties of collinearity,
-   the midpoint fixed-point theorem.

No properties of parallelograms are used.

------------------------------------------------------------------------

## 6.6 Looking ahead

Although Theorem 8 mentions only triangles and midpoints, its influence
extends much further.

The theorem is used repeatedly in the proof of Theorem 9 to eliminate
degenerate permutations of primitive parallelograms.

Consequently, it becomes an indispensable ingredient in the proof of the
Midsegment Theorem developed in the next chapters.

------------------------------------------------------------------------

# 7. Permutation Theory of Primitive Parallelograms

The definition of a primitive parallelogram is asymmetric.

Indeed,

    P(a,b,c,d)

is defined using the ordered triple

    (a,b,c)

together with the midpoint identity

    a ⊕ c = b ⊕ d.

At first sight there is no reason to expect that exchanging the vertices
should again produce a primitive parallelogram.

The purpose of the next two theorems is precisely to establish this
invariance.

They show that primitive parallelograms possess the same symmetry that
ordinary Euclidean parallelograms enjoy.

------------------------------------------------------------------------

## 7.1 The role of permutations

Suppose that

    P(a,b,c,d)

has already been established.

During later proofs one frequently encounters the same four points in a
different order,

    P(b,c,d,a),

or

    P(c,d,a,b),

or

    P(d,a,b,c).

If each new ordering had to be proved from first principles, every later
argument would become unnecessarily complicated.

Instead, Suppes proves once and for all that these cyclic permutations
preserve the parallelogram structure.

------------------------------------------------------------------------

## 7.2 Theorem 9

Theorem 9 establishes the first nontrivial permutation.

### Theorem 9

If

    P(a,b,c,d),

then

    P(b,c,d,a).

The midpoint equality follows almost immediately.

Indeed,

    a ⊕ c = b ⊕ d

is symmetric, so it may simply be rewritten as

    b ⊕ d = c ⊕ a.

The real difficulty lies elsewhere.

One must prove that

    T(b,c,d)

holds.

This occupies most of the proof.

The argument combines

-   Theorem 7,
-   Theorem 8,
-   Theorem 6,

together with several applications of midpoint identities.

Thus Theorem 9 is primarily a theorem about preserving non-collinearity
rather than about midpoint algebra.

------------------------------------------------------------------------

## 7.3 Why the proof is surprisingly long

The midpoint equation is preserved almost automatically.

The obstacle is always the triangle condition.

Every permutation changes the triple appearing in the definition

    P(x,y,z,w).

Consequently, each new ordering requires an independent proof that the
new first three vertices are still non-collinear.

This explains why the proof is considerably longer than the definition
itself might suggest.

------------------------------------------------------------------------

## 7.4 Lean reconstruction

In the Lean formalization the midpoint part of the proof occupies only a
few rewriting steps.

The majority of the formal proof is devoted to reconstructing the
triangle argument that Suppes compresses into a few lines.

This illustrates a recurring phenomenon in formal verification.

The algebraic equalities are usually straightforward.

The incidence arguments require substantially more work because every
implicit inference must be made explicit.

------------------------------------------------------------------------

## 7.5 Consequences

Once Theorem 9 has been established, primitive parallelograms acquire a
cyclic symmetry.

The vertices may now be rotated without changing the geometric object.

This symmetry becomes an essential ingredient of the proof of the
Midsegment Theorem.

Without it, the final construction cannot be completed.

------------------------------------------------------------------------

# 8. The Midsegment Theorem

The previous chapters developed all of the algebraic machinery required
for the principal geometric result of this part of the theory.

The Midsegment Theorem is the first theorem in which midpoint
identities, primitive parallelograms and permutation properties are
brought together into a single construction.

Although the theorem is classical, Suppes' proof is entirely different
from the traditional Euclidean argument.

No notion of angle, distance or parallel line is assumed.

Everything is derived from midpoint algebra.

------------------------------------------------------------------------

## 8.1 Statement

### Theorem 11 (Midsegment Theorem)

Let

    T(a,b,c)

and define

    d = a ⊕ b,

    e = a ⊕ c.

Then

    P(d,b,c,e).

Equivalently,

the segment joining the midpoints of two sides of a triangle forms a
primitive parallelogram together with the third side.

------------------------------------------------------------------------

## 8.2 What must be proved

By definition,

    P(d,b,c,e)

means proving two independent statements.

First,

    T(d,b,c),

that is,

the three points are not collinear.

Second,

    d ⊕ c = b ⊕ e.

The second condition is purely algebraic.

The first is geometric.

The proof naturally splits into these two parts.

------------------------------------------------------------------------

## 8.3 The midpoint calculation

The midpoint identity is surprisingly short.

Starting from the left-hand side,

    d ⊕ c

we substitute

    d = a ⊕ b.

Hence

    (a ⊕ b) ⊕ c.

Applying Theorem 2,

    (a ⊕ c) ⊕ (b ⊕ c).

Since

    e = a ⊕ c,

this becomes

    e ⊕ (b ⊕ c).

Using commutativity,

    (b ⊕ c) ⊕ e.

Applying Theorem 2 once more,

    b ⊕ (c ⊕ e).

Finally,

    e = a ⊕ c,

gives

    b ⊕ ((a ⊕ c) ⊕ c).

Applying Theorem 2,

    b ⊕ ((a ⊕ c) ⊕ (c ⊕ c)).

Using idempotency,

    b ⊕ ((a ⊕ c) ⊕ c).

A final application of Theorem 2 reduces the expression to

    b ⊕ e.

Thus

    d ⊕ c = b ⊕ e.

The entire midpoint computation depends only on midpoint algebra.

No geometric reasoning has yet appeared.

------------------------------------------------------------------------

## 8.4 The geometric difficulty

The real challenge is to establish

    T(d,b,c).

Unlike the midpoint identity, this statement cannot be obtained by
algebraic rewriting.

Instead, Suppes transforms an already known primitive parallelogram by a
sequence of cyclic permutations.

Each permutation preserves the midpoint identity automatically.

The essential work is to prove that the associated triangle condition is
preserved.

This is precisely why Theorems 7, 8 and 9 were developed beforehand.

------------------------------------------------------------------------

## 8.5 Structure of the proof

The proof can be viewed as consisting of four stages.

1.  Construct an auxiliary primitive parallelogram.

2.  Apply cyclic permutation to reposition the vertices.

3.  Obtain the required non-collinearity.

4.  Verify the midpoint identity.

Only after all four stages have been completed does the desired
primitive parallelogram emerge.

------------------------------------------------------------------------

## 8.6 Mathematical significance

The Midsegment Theorem marks the transition from local midpoint
calculations to global affine geometry.

From this point onward, primitive parallelograms become the principal
tool for expressing parallelism.

Classical affine geometry begins to emerge from purely constructive
operations.

The theorem therefore serves as the bridge between midpoint algebra and
the geometric theory developed in the remainder of Suppes' paper.

------------------------------------------------------------------------

# 9. Reconstructing the Proof of the Midsegment Theorem

The proof of Theorem 11 occupies only a small part of Suppes' paper.

As in many places throughout the article, several intermediate algebraic
transformations are omitted and a number of geometric arguments are only
briefly indicated.

The purpose of this chapter is to reconstruct the proof in complete
detail.

Rather than following the compressed presentation of the original paper,
we shall isolate every logical step and explain how it contributes to
the final construction.

At the same time, each stage will be compared with its corresponding
Lean formalization.

------------------------------------------------------------------------

## 9.1 The Overall Strategy

Suppose

    T(a,b,c).

Define

    d = a ⊕ b,

    e = a ⊕ c.

Our objective is to prove

    P(d,b,c,e).

The proof naturally divides into two completely independent tasks.

The first is algebraic.

We must establish

    d ⊕ c = b ⊕ e.

The second is geometric.

We must prove

    T(d,b,c).

These two parts use almost disjoint mathematical tools.

The midpoint equation depends only on midpoint algebra.

The triangle condition depends on the theory of primitive parallelograms
developed in the previous chapters.

------------------------------------------------------------------------

## 9.2 Separating Algebra from Geometry

One of the most striking features of Suppes' proof is the complete
separation of algebraic and geometric reasoning.

The midpoint calculation never uses collinearity.

Likewise, the argument establishing non-collinearity never manipulates
nested midpoint expressions.

The proof therefore consists of two independent threads that meet only
in the final application of the definition of a primitive parallelogram.

This separation becomes even more evident in the Lean formalization,
where the two parts are implemented by different lemmas.

------------------------------------------------------------------------

## 9.3 The Algebraic Thread

The algebraic part begins with

    d ⊕ c.

After substituting

    d = a ⊕ b,

the expression is simplified exclusively by repeated applications of

-   bicommutativity,

-   idempotency,

-   Theorem 2.

No other geometric information is required.

The endpoint of this calculation is

    d ⊕ c = b ⊕ e.

This identity is entirely independent of the triangle hypothesis.

Indeed, it remains true for arbitrary points.

------------------------------------------------------------------------

## 9.4 The Geometric Thread

The second part is substantially more subtle.

The equality

    d ⊕ c = b ⊕ e

does not imply

    P(d,b,c,e),

because the definition also requires

    T(d,b,c).

This condition is established indirectly.

Instead of proving non-collinearity from scratch, Suppes constructs an
auxiliary primitive parallelogram whose existence is already guaranteed
by Theorem 7.

The remaining task consists of transporting the triangle condition
through a sequence of admissible permutations.

Theorem 9 is the essential tool that makes this possible.

------------------------------------------------------------------------

## 9.5 Where Theorem 9 Enters

The role of Theorem 9 is often overlooked because its statement appears
simple.

Its true significance is methodological.

The theorem allows an already established primitive parallelogram to be
viewed from a different orientation.

Without this result, every new ordering of the four vertices would
require a completely new proof.

Instead, the cyclic permutation theorem transports both

-   the midpoint identity,

-   the triangle condition,

simultaneously.

This dramatically simplifies the proof of the Midsegment Theorem.

------------------------------------------------------------------------

## 9.6 A Proof by Reuse

An important characteristic of Suppes' proof is that almost nothing is
proved twice.

Each theorem developed earlier is reused precisely where it is needed.

The construction therefore has a cumulative character.

Every previous result becomes part of the machinery required for the
final argument.

From this perspective, the Midsegment Theorem is less a single theorem
than the culmination of the entire preceding development.

------------------------------------------------------------------------

## 9.7 Lean Perspective

The Lean formalization makes this architecture completely explicit.

The proof does not consist of one long derivation.

Instead, it is assembled from previously verified lemmas.

Conceptually, the structure is

    midpoint algebra
            │
            ▼
     midpoint equation

    primitive parallelograms
            │
            ▼
    triangle condition

            │
            ▼
    PrimParallelogram

This decomposition closely mirrors the mathematical organization of the
paper while making every dependency explicit.

------------------------------------------------------------------------

# 10. Algebraic Derivation of the Midpoint Identity

In the previous chapter we separated the proof of the Midsegment Theorem
into an algebraic and a geometric component.

We now examine the algebraic part in complete detail.

Our objective is to prove

    d ⊕ c = b ⊕ e,

where

    d = a ⊕ b,

    e = a ⊕ c.

Unlike the presentation in Suppes' paper, every algebraic transformation
will be justified explicitly.

------------------------------------------------------------------------

## 10.1 Initial substitution

Starting from

    d ⊕ c,

we substitute the definition of `d`.

    d ⊕ c

    =
    (a ⊕ b) ⊕ c.

At this point no geometric assumptions have been used.

------------------------------------------------------------------------

## 10.2 Applying Theorem 2

Theorem 2 states

    (x ⊕ y) ⊕ z

    =

    (x ⊕ z) ⊕ (y ⊕ z).

Applying it with

    x=a,

    y=b,

    z=c,

gives

    (a ⊕ c)

    ⊕

    (b ⊕ c).

Since

    e=a⊕c,

we obtain

    e

    ⊕

    (b⊕c).

------------------------------------------------------------------------

## 10.3 Rearranging the midpoint

Using commutativity,

    (b⊕c)

    ⊕

    e.

Applying Theorem 2 once again,

    b

    ⊕

    (c⊕e).

The expression has now been reduced to a midpoint nested only in the
second argument.

------------------------------------------------------------------------

## 10.4 Expanding the definition of e

Substituting

    e=a⊕c

yields

    b

    ⊕

    (c⊕(a⊕c)).

Using commutativity,

    b

    ⊕

    ((a⊕c)⊕c).

------------------------------------------------------------------------

## 10.5 Eliminating the repeated midpoint

Applying Theorem 2,

    (a⊕c)⊕c

    =

    (a⊕c)

    ⊕

    (c⊕c).

Idempotency gives

    c⊕c=c,

hence

    (a⊕c)⊕c

    =

    (a⊕c)⊕c,

which is already in canonical form.

The repeated occurrence of `c` has therefore disappeared.

------------------------------------------------------------------------

## 10.6 Final simplification

The remaining midpoint expression is now rewritten once more by Theorem
2.

After substituting

    e=a⊕c,

the result is

    b⊕e.

Consequently,

    d⊕c=b⊕e.

This completes the algebraic part of the proof.

------------------------------------------------------------------------

## 10.7 Dependencies

No geometric property has been used.

The proof depends exclusively on

-   (B1) Idempotency,

-   (B2) Commutativity,

-   (B3) Bicommutativity,

-   Theorem 2.

In particular,

-   no collinearity axiom,

-   no triangle hypothesis,

-   no parallelogram theorem,

appears anywhere in the derivation.

This observation is important.

The midpoint identity is a theorem of the midpoint algebra itself, not
of affine geometry.

------------------------------------------------------------------------

## 10.8 Lean Correspondence

The corresponding Lean proof is almost entirely a sequence of rewriting
steps.

Conceptually, it has the following form.

``` lean
rw [d]
rw [midpoint_left_distrib]
rw [e]
rw [Mid.comm]
rw [midpoint_left_distrib]
...
```

Although the formal proof contains more individual rewrites than the
paper, its mathematical content is identical.

The advantage of the Lean version is that every transformation is
recorded explicitly, leaving no implicit algebraic step.

------------------------------------------------------------------------

# 11. Dependency Analysis

One of the principal benefits of formal verification is that it makes
the logical dependencies between theorems completely explicit.

When reading Suppes' paper sequentially, it is natural to assume that
every theorem depends on most of the preceding material.

The Lean formalization reveals a much more economical structure.

Several theorems are independent, while others form essential
bottlenecks through which all later arguments must pass.

The Midsegment Theorem is an excellent illustration of this phenomenon.

------------------------------------------------------------------------

## 11.1 The Dependency Graph

The overall dependency structure reconstructed during the Lean
formalization is summarized below.

``` text
          B1      B2      B3      B4
           │       │       │       │
           └───────┴───────┘
                   │
                   ▼
         Theorem 2 (Midpoint Algebra)
                   │
          ┌────────┴────────┐
          ▼                 ▼
     Theorem 5         Midpoint Identity
          │
          ▼
     Theorem 6
          │
     ┌────┴────┐
     ▼         ▼
Theorem 7  Theorem 8
     └────┬────┘
          ▼
     Theorem 9
          │
          ▼
     Theorem 11
```

Although simplified, this diagram reflects the essential logical
organization of the proof.

------------------------------------------------------------------------

## 11.2 Two Independent Branches

Perhaps the most surprising observation is that the proof separates into
two almost independent branches.

The first branch is purely algebraic.

It begins with the midpoint axioms and culminates in the identity

    d ⊕ c = b ⊕ e.

No incidence properties appear in this branch.

The second branch is geometric.

Its objective is to establish the triangle condition required in the
definition of a primitive parallelogram.

These two branches meet only in the final application of the definition

    P(d,b,c,e).

This decomposition is largely hidden in the original article but becomes
completely transparent in the formal proof.

------------------------------------------------------------------------

## 11.3 The Central Role of Theorem 9

Among all intermediate results, Theorem 9 occupies a distinguished
position.

Without it, the midpoint identity alone is insufficient to conclude that
the required four points form a primitive parallelogram.

Theorem 9 transports the triangle condition through cyclic permutations
of the vertices.

In this sense it acts as the bridge between midpoint algebra and affine
geometry.

Its importance is therefore much greater than its concise statement
might suggest.

------------------------------------------------------------------------

## 11.4 Formal Verification as Structural Analysis

The purpose of the Lean formalization was not merely to verify the
correctness of Suppes' proofs.

Equally important was the reconstruction of their logical architecture.

Formal verification forces every implicit dependency to become explicit.

As a consequence, the resulting dependency graph provides a mathematical
description of the theory that is difficult to extract from the paper
alone.

This should not be interpreted as a correction of Suppes' presentation.

The original article was intentionally concise.

The dependency graph is simply another perspective on the same
mathematics, made possible by formal verification.

------------------------------------------------------------------------

## 11.5 Lessons Learned

The reconstruction of the Midsegment Theorem suggests several general
observations.

-   Midpoint algebra forms an autonomous subsystem of the theory.

-   Primitive parallelograms provide the bridge between algebra and
    affine geometry.

-   The preservation of non-collinearity is the principal geometric
    difficulty.

-   Cyclic permutation is the key mechanism allowing geometric
    information to be reused.

-   Formal verification exposes the architecture of the proof more
    clearly than a traditional linear exposition.

These observations will guide the remaining parts of this commentary,
where additional constructions from Suppes' paper are analysed in the
same manner.

------------------------------------------------------------------------

# 12. Correspondence Between Mathematics and Lean

The formalization of Suppes' constructive geometry was not intended
merely as a machine verification of existing proofs.

An equally important objective was to establish a transparent
correspondence between the mathematical development and the structure of
the Lean library.

This chapter summarizes that correspondence.

------------------------------------------------------------------------

## 12.1 Primitive Objects

The primitive notions introduced by Suppes correspond directly to the
following Lean declarations.

  Mathematical concept   Lean object
  ---------------------- -------------
  Point                  `Point`
  Midpoint               `Mid`
  Doubling               `Dbl`
  Collinearity           `Col`

The notation differs only syntactically.

Every theorem can therefore be translated almost mechanically from the
paper into Lean.

------------------------------------------------------------------------

## 12.2 Derived Definitions

The first layer of definitions introduces the basic geometric objects.

  Mathematics               Lean
  ------------------------- ---------------------
  Triangle                  `PrimTriangle`
  Primitive Parallelogram   `PrimParallelogram`

Both definitions are faithful translations of Suppes' originals.

No additional hypotheses were introduced during the formalization.

------------------------------------------------------------------------

## 12.3 Fundamental Lemmas

Several intermediate results appear as named lemmas in the Lean library.

  Suppes                 Lean
  ---------------------- -----------------------------
  Theorem 2              `midpoint_left_distrib`
  Theorem 8              `midpoint_triangle`
  Midpoint Fixed Point   `midpoint_fixed`
  Doubling Reduction     `doubling_reduction`
  Theorem 5              `parallelogram_not_crossed`

The purpose of these lemmas is to isolate the recurring algebraic and
geometric arguments used throughout the development.

------------------------------------------------------------------------

## 12.4 Auxiliary Results

Not every theorem appearing in the formalization corresponds to a
theorem stated explicitly in the paper.

Several auxiliary lemmas were introduced solely to simplify the
structure of the Lean proofs.

For example,

``` lean
MidpointParallelogram
```

captures an intermediate geometric construction used during the proof of
the Midsegment Theorem.

Mathematically, this result is contained implicitly in Suppes' argument,
but naming it explicitly improves the modularity of the formalization.

------------------------------------------------------------------------

## 12.5 Temporary Axioms

During the development of the library one temporary axiom was
introduced.

``` lean
parallelogram_rotate3
```

This statement represents one of the permutation properties established
by Suppes.

Its temporary use allowed the proof of the Midsegment Theorem to be
completed before the full permutation theory had been formalized.

Subsequently, the axiom was replaced by a formal proof, leaving the
proof of the Midsegment Theorem unchanged.

This illustrates an important aspect of interactive theorem proving.

Large developments may proceed incrementally while preserving previously
verified results.

------------------------------------------------------------------------

## 12.6 Mathematical Stability

One of the principal advantages of the modular approach adopted in the
Lean library is stability.

Theorems proved at a higher level depend only on the public interface of
earlier results.

Consequently, internal refactorings rarely require modifications to
later proofs.

During the development of the library, several lower-level proofs were
rewritten and simplified.

Because the interfaces remained unchanged, the proof of the Midsegment
Theorem required little or no modification.

This separation between implementation and interface is as valuable in
formal mathematics as it is in software engineering.

------------------------------------------------------------------------

## 12.7 Reading the Library

The Lean development may therefore be read on three different levels.

1.  **Foundational layer**

    Primitive operations and axioms.

2.  **Algebraic layer**

    Midpoint identities and their consequences.

3.  **Geometric layer**

    Primitive parallelograms, permutation theorems and the Midsegment
    Theorem.

This organization closely follows the logical dependencies reconstructed
during the formalization rather than the chronological order in which
the code was written.

------------------------------------------------------------------------

## 12.8 Outlook

The reconstruction presented in this document concerns only the first
part of Suppes' constructive affine geometry.

The same methodology can be applied to the remaining sections of the
paper.

In particular, future work will investigate

-   the constructive definition of parallelism,

-   affine transformations,

-   incidence properties,

-   and the possibility of reducing additional parts of the theory to
    the midpoint algebra developed here.

The experience gained during the formalization of the Midsegment Theorem
suggests that many seemingly geometric arguments conceal a surprisingly
small algebraic core.

Making this structure explicit is one of the principal contributions of
the Lean development.

------------------------------------------------------------------------

# 13. Methodological Observations

The reconstruction of Suppes' proof provides an opportunity to examine
not only the mathematical content of the theory but also the methodology
behind its development.

Although the article occupies only a few pages, its organization reveals
a carefully designed constructive strategy.

Many features of this strategy become visible only during formal
verification.

------------------------------------------------------------------------

## 13.1 Construction Instead of Existence

One of the most distinctive characteristics of Suppes' approach is the
systematic replacement of existential assertions by explicit
constructions.

In classical affine geometry one typically proves statements of the form

> there exists a point satisfying a given property.

Suppes replaces such arguments by primitive operations.

Instead of proving existence, one simply computes the desired point.

For example,

    d = a ⊕ b

is not the conclusion of an existence theorem.

It is a direct construction.

Likewise,

    a * b

is introduced as a primitive operation rather than as a point obtained
from an existential axiom.

The resulting theory is computational from its very beginning.

------------------------------------------------------------------------

## 13.2 Algebra Before Geometry

A second remarkable feature is the order in which concepts are
introduced.

Traditional presentations begin with geometric notions such as

-   lines,

-   parallelism,

-   incidence,

and only later derive algebraic properties.

Suppes reverses this development.

The midpoint operation is introduced first.

Only after a sufficiently rich algebra has been established do geometric
objects begin to appear.

Consequently, geometry is not the starting point of the theory but
rather its interpretation.

------------------------------------------------------------------------

## 13.3 Local Proofs

Another striking aspect is the locality of the arguments.

Most proofs depend on only a very small number of previous results.

For example, the derivation of Theorem 2 requires only two midpoint
axioms.

Similarly, several later midpoint identities depend exclusively on
Theorem 2 together with commutativity.

This economy of assumptions contributes significantly to the modular
structure of the theory.

------------------------------------------------------------------------

## 13.4 Explicit Reuse

Suppes rarely proves a property twice.

Instead, each theorem is designed to become a reusable component.

This becomes especially apparent in the proof of the Midsegment Theorem.

The proof does not introduce new techniques.

Rather, it combines previously established results in a carefully chosen
order.

From the perspective of formal verification, this design is particularly
well suited to modular proof development.

------------------------------------------------------------------------

## 13.5 Hidden Structure

The original paper is intentionally concise.

Intermediate calculations are omitted.

Several logical dependencies are left implicit.

This style is entirely appropriate for a journal article.

Nevertheless, it means that the architectural organization of the theory
is not immediately visible to the reader.

The Lean reconstruction exposes this hidden structure.

Every dependency must be made explicit.

Every omitted calculation must be reconstructed.

As a result, the proof architecture emerges much more clearly than in
the original presentation.

------------------------------------------------------------------------

## 13.6 Comparison with Formal Verification

The objectives of a mathematical article and a formal proof assistant
are different.

A mathematical paper aims to communicate ideas economically.

A formal proof aims to eliminate every ambiguity.

Neither style is superior.

Rather, the two complement one another.

The article explains why the proof works.

The formalization explains exactly how it works.

Taken together, they provide a considerably deeper understanding than
either could offer in isolation.

------------------------------------------------------------------------

## 13.7 Lessons for Library Design

The experience gained during the reconstruction suggests several
principles that are valuable beyond the present formalization.

-   Keep primitive notions to a minimum.

-   Separate algebraic reasoning from geometric reasoning.

-   Isolate reusable lemmas.

-   Preserve stable theorem interfaces during refactoring.

-   Prefer small, composable proofs over monolithic developments.

These principles are not specific to Suppes' geometry.

They apply broadly to the design of formal mathematical libraries.

------------------------------------------------------------------------

## 13.8 Concluding Remarks

The reconstruction presented in this document confirms that Suppes'
constructive affine geometry possesses an exceptionally regular logical
structure.

Its economy of primitive notions, modular organization and reliance on
explicit constructions make it particularly well suited for formal
verification.

The Lean development did not alter the mathematics.

Its contribution lies in revealing the structure that is already present
in the original theory.

------------------------------------------------------------------------

# Appendix A. Midpoint Algebra Handbook

## A.1 Purpose

The original paper develops the midpoint calculus in a remarkably
concise style.

Many identities that become routine later in the paper are proved only
once or are used implicitly without further explanation.

During the Lean formalization it became clear that these identities form
a small but coherent algebraic system.

The purpose of this appendix is to collect them in one place.

This appendix is intended as a reference rather than a sequential
development.

------------------------------------------------------------------------

## A.2 Basic Identities

The primitive midpoint operation satisfies the following identities.

### M1. Idempotency

    a ⊕ a = a

Reference:

Axiom (B1).

------------------------------------------------------------------------

### M2. Commutativity

    a ⊕ b = b ⊕ a

Reference:

Axiom (B2).

------------------------------------------------------------------------

### M3. Bicommutativity

    (a⊕b)⊕(c⊕d)

    =

    (a⊕c)⊕(b⊕d)

Reference:

Axiom (B3).

This identity is the fundamental rewriting rule of the entire midpoint
calculus.

------------------------------------------------------------------------

### M4. Cancellation

    a⊕b=a⊕c

    ⇒

    b=c

Reference:

Axiom (B4).

------------------------------------------------------------------------

## A.3 Derived Identities

The following identities are not axioms.

They are proved from the basic midpoint axioms.

------------------------------------------------------------------------

### M5. Left Distribution

    (a⊕b)⊕c

    =

    (a⊕c)⊕(b⊕c)

Reference:

Theorem 2.

Dependencies:

-   M1
-   M3

------------------------------------------------------------------------

### M6. Right Distribution

Using commutativity,

    c⊕(a⊕b)

    =

    (c⊕a)⊕(c⊕b)

Dependencies:

-   M2
-   M5

------------------------------------------------------------------------

### M7. Common Endpoint Identity

    (a⊕b)⊕(a⊕c)

    =

    a⊕(b⊕c)

Proof.

Starting with

    (a⊕b)⊕(a⊕c),

apply bicommutativity.

    (a⊕a)⊕(b⊕c).

Apply idempotency.

    a⊕(b⊕c).

Dependencies:

-   M1
-   M3

------------------------------------------------------------------------

### M8. Symmetric Common Endpoint Identity

By commutativity,

    (a⊕c)⊕(a⊕b)

    =

    a⊕(b⊕c).

Dependencies:

-   M2
-   M7

------------------------------------------------------------------------

## A.4 Frequently Used Rewrite Patterns

The following rewrite rules occur repeatedly in the Lean proofs.

Pattern 1.

    (a⊕b)⊕a

    ↓

    a⊕(a⊕b)

Pattern 2.

    (a⊕b)⊕(a⊕c)

    ↓

    a⊕(b⊕c)

Pattern 3.

    (a⊕b)⊕(c⊕b)

    ↓

    (a⊕c)⊕b

Pattern 4.

    (a⊕b)⊕(b⊕c)

    ↓

    b⊕(a⊕c)

These patterns account for the majority of midpoint manipulations in the
formal development.

------------------------------------------------------------------------

## A.5 Canonical Normal Forms

Repeated application of M3 gradually removes repeated occurrences of the
same endpoint.

For example,

    (a⊕b)⊕(a⊕c)

    ↓

    a⊕(b⊕c)

reduces the number of nested midpoint expressions.

Similarly,

    (a⊕b)⊕(b⊕c)

    ↓

    b⊕(a⊕c).

The Lean proofs repeatedly transform midpoint expressions into these
canonical forms before applying further lemmas.

------------------------------------------------------------------------

## A.6 Practical Use

Whenever a midpoint calculation appears later in this document, it
should be read as a sequence of applications of identities M1--M8.

Consequently, long algebraic derivations may be abbreviated simply by
citing the corresponding midpoint identities.

This notation considerably shortens the presentation while preserving
full mathematical rigor.

------------------------------------------------------------------------

# Appendix B. Proof Dependency Catalogue

## B.1 Purpose

One of the principal objectives of the Lean formalization was to expose
the logical structure of Suppes' constructive geometry.

The original paper presents the theorems in a natural mathematical
order.

A formal development, however, requires every dependency to be stated
explicitly.

This appendix summarizes those dependencies.

Rather than describing proofs, it records the minimal collection of
earlier results required for each theorem.

------------------------------------------------------------------------

# B.2 Midpoint Algebra

## M1. Idempotency

    a ⊕ a = a

Status

Primitive axiom.

------------------------------------------------------------------------

## M2. Commutativity

    a ⊕ b = b ⊕ a

Status

Primitive axiom.

------------------------------------------------------------------------

## M3. Bicommutativity

    (a⊕b)⊕(c⊕d)
    =
    (a⊕c)⊕(b⊕d)

Status

Primitive axiom.

------------------------------------------------------------------------

## M4. Cancellation

    a⊕b=a⊕c
    ⇒
    b=c

Status

Primitive axiom.

------------------------------------------------------------------------

## M5. Left Distribution

Dependencies

-   M1
-   M3

Lean

``` lean
midpoint_left_distrib
```

------------------------------------------------------------------------

## M6. Midpoint Triangle

Dependencies

-   midpoint linearity
-   collinear transitivity
-   M5

Lean

``` lean
midpoint_triangle
```

------------------------------------------------------------------------

# B.3 Primitive Parallelograms

## P1. Primitive Parallelogram

Definition

    PrimTriangle A B C

    ∧

    Mid A C = Mid B D

Lean

``` lean
PrimParallelogram
```

------------------------------------------------------------------------

## P2. Non-crossing

Dependencies

-   M3
-   M4

Lean

``` lean
parallelogram_not_crossed
```

------------------------------------------------------------------------

## P3. Uniqueness

Dependencies

-   M4

------------------------------------------------------------------------

## P4. Construction

Dependencies

-   Reduction
-   Midpoint commutativity

------------------------------------------------------------------------

## P5. Cyclic Rotation

Dependencies

-   P2
-   P3
-   P4
-   midpoint_triangle

Temporary Lean name

``` lean
parallelogram_rotate3
```

Final version

The temporary axiom is replaced by a theorem without modifying the proof
of the Midsegment Theorem.

------------------------------------------------------------------------

# B.4 Midsegment Theorem

Dependencies

              M5
               │
               ▼
     midpoint identity

               +

              P5
               │
               ▼
    triangle condition

               │
               ▼
     Midsegment Theorem

------------------------------------------------------------------------

# B.5 Lean Files

The formalization is organized into several source files.

  File                        Purpose
  --------------------------- -------------------------------------
  `GeometryBase.lean`         Primitive operations and axioms
  `SuppesGeometry.lean`       Midpoint and doubling theory
  `MidsegmentParallel.lean`   Primitive parallelograms
  `FinlayProof.lean`          Midsegment theorem and applications

This organization follows the dependency structure rather than the
chronological order in which the files were created.

------------------------------------------------------------------------

# B.6 Refactoring History

During the development of the library several important refactorings
were performed.

### Phase 1

Direct formalization of the original paper.

------------------------------------------------------------------------

### Phase 2

Extraction of reusable midpoint lemmas.

------------------------------------------------------------------------

### Phase 3

Introduction of named primitive parallelogram lemmas.

------------------------------------------------------------------------

### Phase 4

Replacement of duplicated proofs by common interfaces.

------------------------------------------------------------------------

### Phase 5

Replacement of temporary permutation axioms by formal proofs.

Throughout these refactorings the external theorem statements remained
unchanged.

Consequently, higher-level developments required little or no
modification.

------------------------------------------------------------------------

# B.7 Design Principles

The resulting library follows several general principles.

-   Every theorem should have a single mathematical purpose.

-   Every frequently used calculation should become a named lemma.

-   Intermediate constructions should receive explicit names.

-   Dependencies should point only downward.

-   Cyclic imports should never occur.

These principles proved essential in maintaining a stable and extensible
formal development.

------------------------------------------------------------------------

# B.8 Summary

The dependency catalogue is not intended to replace the mathematical
presentation.

Its purpose is to complement it.

The mathematical chapters explain *why* the theory works.

The dependency catalogue explains *how* the theory is organized.

Together they provide a complete picture of the constructive development
of Suppes' affine geometry.

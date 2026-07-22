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

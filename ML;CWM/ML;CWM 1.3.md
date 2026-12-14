---
aliases:
  - Functors
---

### Problem 1

Show how each of the following constructions can be regarded as a functor: The field of quotients of an integral domain; the Lie algebra of a Lie group.

##### Solution

Beyond my reach right now.

---

### Problem 2

Show that functors $1 \to C, 2 \to C,$ and $3 \to C$ correspond respectively to objects, arrows, and composable pairs of arrows in $C$.

##### Solution

1. For any functor $1\to C$, there is a unique object $c\in C$ which the functor maps to, and corresponding to every object $c\in C$, there is a functor $1\to C$ which maps the object to $c$.
2. Let $a$ be the non-identity arrow in $2$. Then for any functor $2\to C$ there is a unique map $f\in \mathrm{Mor}(C)$ such that $a\mapsto f$. And for any map $f\in \mathrm{Mor}(C)$, there is a unique functor $2\to C$ such that $a\mapsto f$ and the objects map to the domain and codomain of $f$ respectively.
3. Let $a,b,ba$ be the maps in $3$. Then for any functor $3\to C$, there are $f,g\in \mathrm{Mor}(C)$ such that $a\mapsto f$ and $b\mapsto g$. Then by functoriality $ba\mapsto gf$. Therefore this functor gives us a unique composable pair $\left< b,a \right>$ in $C$. Take any composable $x \overset{ f }{ \to }y \overset{ g }{ \to }z$. Then define the functor $3 \to C$ by $\mathrm{dom}_{3}(a)\mapsto x$, $\mathrm{dom}_{3}(b)=\mathrm{cod}_{3}(a)\mapsto y$, and $\mathrm{cod}_{3}(b)\mapsto z$, such that $a\mapsto f$, $b\mapsto g$ and $ba\mapsto gf$.

These three correspondences show that functors $1\to C$, $2\to C$, and $3\to C$ correspond to objects, arrows, and composable pairs of $C$.

---

### Problem 3

Interpret “functor” in the following special types of categories: (a) A functor between two preorders is a function $T$ which is monotonic (i.e., $p \leq p'$ implies $Tp \leq Tp'$). (b) A functor between two groups (one-object categories) is a morphism of groups. (c) If $G$ is a group, a functor $G \to \text{Set}$ is a permutation representation of $G$, while $G \to \text{Matr}_K$ is a matrix representation of $G$.

##### Solution

1. Since in a preorder, a unique morphism $p\to p'$ exists if and only if $p\leq p'$, we see that preserving morphisms and composition is the same as being an increasing function.
2. Since there is only one object, we see that functoriality in the arrow mapping is the exact condition of being a homomorphism.
3. If the image object is $n\in \mathbb{N}$ then the arrow mapping is a homomorphism $G\to \mathrm{GL}_{n}(K)$.

---

### Problem 4

Prove that there is no functor $\text{Grp} \to \text{Ab}$ sending each group $G$ to its center (consider $S_2 \to S_3 \to S_2$, the symmetric groups).

##### Solution



---

### Problem 5

Find two different functors $T : \text{Grp} \to \text{Grp}$ with object function $T(G) = G$ the identity for every group $G$.

##### Solution

> "*This is an "evil" question, which deserves an evil answer.*"
> 			— [Reid Barton](https://mathoverflow.net/a/4278/584288)


1. Identity morphism $\mathrm{id}_{\mathrm{Grp}}$.
2. Pick a group $G_{0}$ and a non-trivial automorphism $\varphi$. Define the functor by $T(G)=G$ for all $G\in \mathrm{Grp}$ and for all $f:G\to H$, $$  Tf := \begin{cases}
\varphi \circ f & \text{if } H=G_{0} \\
f\circ \varphi ^{-1} & \text{if }G=G_{0} \\
\varphi \circ f\circ \varphi ^{-1} & \text{if }G=H=G_{0} \\
f & \text{otherwise}
\end{cases}  $$

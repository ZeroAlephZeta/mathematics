---
aliases:
  - Chapter 8
  - Artin Rings
---
### Problem 1

Let $\mathfrak{q}_1 \cap \cdots \cap \mathfrak{q}_n = 0$ be a minimal primary decomposition of the zero ideal in a Noetherian ring, and let $\mathfrak{q}_i$ be $\mathfrak{p}_i$-primary. Let $\mathfrak{p}_i^{(r)}$ be the $r$th symbolic power of $\mathfrak{p}_i$ (Chapter 4, Exercise 13). Show that for each $i = 1, \dots, n$ there exists an integer $r_i$ such that $\mathfrak{p}_i^{(r_i)} \subseteq \mathfrak{q}_i$.

Suppose $\mathfrak{q}_i$ is an isolated primary component. Then $A_{\mathfrak{p}_i}$ is an Artin local ring, hence if $\mathfrak{m}_i$ is its maximal ideal we have $\mathfrak{m}_i^r = 0$ for all sufficiently large $r$, hence $\mathfrak{q}_i = \mathfrak{p}_i^{(r)}$ for all large $r$.

If $\mathfrak{q}_i$ is an embedded primary component, then $A_{\mathfrak{p}_i}$ is not Artinian, hence the powers $\mathfrak{m}_i^r$ are all distinct, and so the $\mathfrak{p}_i^{(r)}$ are all distinct. Hence in the given primary decomposition we can replace $\mathfrak{q}_i$ by any of the infinite set of $\mathfrak{p}_i$-primary ideals $\mathfrak{p}_i^{(r)}$ where $r \ge r_i$, and so there are infinitely many minimal primary decompositions of $0$ which differ only in the $\mathfrak{p}_i$-component.

##### Solution


---

### Problem 2

Let $A$ be a Noetherian ring. Prove that the following are equivalent:

i) $A$ is Artinian;

ii) $\operatorname{Spec}(A)$ is discrete and finite;

iii) $\operatorname{Spec}(A)$ is discrete.

##### Solution


---

### Problem 3

Let $k$ be a field and $A$ a finitely generated $k$-algebra. Prove that the following are equivalent:

i) $A$ is Artinian;

ii) $A$ is a finite $k$-algebra.

\[To prove that i) $\Rightarrow$ ii), use (8.7) to reduce to the case where $A$ is an Artin local ring. By the Nullstellensatz, the residue field of $A$ is a finite extension of $k$. Now use the fact that $A$ is of finite length as an $A$-module. To prove ii) $\Rightarrow$ i), observe that the ideals of $A$ are $k$-vector subspaces and therefore satisfy d.c.c.\]

##### Solution


---

### Problem 4

Let $f: A \to B$ be a ring homomorphism of finite type. Consider the following statements:

i) $f$ is finite;

ii) the fibres of $f^*$ are discrete subspaces of $\operatorname{Spec}(B)$;

iii) for each prime ideal $\mathfrak{p}$ of $A$, the ring $B \otimes_A k(\mathfrak{p})$ is a finite $k(\mathfrak{p})$-algebra ($k(\mathfrak{p})$ is the residue field of $A_{\mathfrak{p}}$);

iv) the fibres of $f^*$ are finite.

Prove that i) $\Rightarrow$ ii) $\Leftrightarrow$ iii) $\Rightarrow$ iv). \[Use Exercises 2 and 3.\]

If $f$ is integral and the fibres of $f^*$ are finite, is $f$ necessarily finite?

##### Solution


---

### Problem 5

In Chapter 5, Exercise 16, show that $X$ is a finite covering of $L$ (i.e., the number of points of $X$ lying over a given point of $L$ is finite and bounded).

##### Solution


---

### Problem 6

Let $A$ be a Noetherian ring and $\mathfrak{q}$ a $\mathfrak{p}$-primary ideal in $A$. Consider chains of primary ideals from $\mathfrak{q}$ to $\mathfrak{p}$. Show that all such chains are of finite bounded length, and that all maximal chains have the same length.

##### Solution


---
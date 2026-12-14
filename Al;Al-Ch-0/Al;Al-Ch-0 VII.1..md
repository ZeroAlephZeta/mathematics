---
aliases:
  - Section 1
---
### Problem 1

Prove that if $k\subseteq K$ is a field extension, then $char\ k = char\ K$. Prove that the category $\mathbf{Fld}$ has no initial object.

##### Solution

---

### Problem 2

Define carefully the category $\mathbf{Fld}_{k}$ of extensions of $k$.

##### Solution

---

### Problem 3

Let $k\subseteq F$ be a field extension, and let $\alpha\in F$. Prove that the field $k(\alpha)$ consists of all the elements of $F$ which may be written as a rational function in $\alpha$, with coefficients in $k$. Why does this not give (in general) an onto homomorphism $k(t)\rightarrow k(\alpha)$?

##### Solution

---

### Problem 4

Let $k\subseteq k(\alpha)$ be a simple extension, with $\alpha$ transcendental over $k$. Let $E$ be a subfield of $k(\alpha)$ properly containing $k$. Prove that $k(\alpha)$ is a finite extension of $E$.

##### Solution

---

### Problem 5

(Cf. Example 1.4.)
• Prove that there is exactly one subfield of $\mathbb{R}$ isomorphic to $\mathbb{Q}[t]/(t^{2}-2)$.
• Prove that there are exactly three subfields of $\mathbb{C}$ isomorphic to $\mathbb{Q}[t]/(t^{3}-2)$.
From a 'topological' point of view, one of these copies of $\mathbb{Q}[t]/(t^{3}-2)$ looks very different from the other two: it is not dense in $\mathbb{C}$, but the others are.

##### Solution

---

### Problem 6

Let $k\subseteq F$ be a field extension, and let $f(x)\in k[x]$ be a polynomial. Prove that $Aut_{k}(F)$ acts on the set of roots of $f(x)$. Provide examples showing that this action need not be transitive or faithful.

##### Solution

---

### Problem 7

Let $k\subseteq F$ be a field extension, and let $\alpha\in F$ be algebraic over $k$.
• Suppose $p(x)\in k[x]$ is an irreducible monic polynomial such that $p(\alpha)=0$; prove that $p(x)$ is the minimal polynomial of $\alpha$ over $k$, in the sense of Proposition 1.3.
• Let $f(x)\in k[x]$. Prove that $f(\alpha)=0$ if and only if $p(x)|f(x)$.
• Show that the minimal polynomial of $\alpha$ is the minimal polynomial of a certain $k$-linear transformation of $F$, in the sense of Definition VI.6.12.

##### Solution

---

### Problem 8

Let $f(x)\in k[x]$ be a polynomial over a field $k$ of degree $d$, and let $\alpha_{1},...,\alpha_{d}$ be the roots of $f(x)$. For a subset $I\subseteq\{1,...,d\}$, denote by $\alpha_{I}$ the sum $\sum_{i\in I}\alpha_{i}.$ Assume that $\alpha_{I}\in k$ only for $I=\emptyset$ and $I=\{1,...,d\}$. Prove that $f(x)$ is irreducible over $k$.

##### Solution

---

### Problem 9

Let $k$ be a finite field. Prove that the order $|k|$ is a power of a prime integer.

##### Solution

---

### Problem 10

Let $k$ be a field. Prove that the ring of square $n\times n$ matrices $\mathcal{M}_{n}(k)$ contains an isomorphic copy of every extension of $k$ of degree $\le n$. (Hint: If $k\subseteq F$ is an extension of degree $n$ and $\alpha\in F$, then 'multiplication by $\alpha$' is a $k$-linear transformation of $F$.)

##### Solution

---

### Problem 11

Let $k\subseteq F$ be a finite field extension, and let $p(x)$ be the characteristic polynomial of the $k$-linear transformation of $F$ given by multiplication by $\alpha$. Prove that $p(\alpha)=0$.
Use it to find a polynomial satisfied by $\sqrt{2}+\sqrt{3}$ over $\mathbb{Q}$, and compare this method with the one used in Example 1.19.

##### Solution

---

### Problem 12

Let $k\subseteq F$ be a finite field extension, and let $\alpha\in F.$ The norm of $\alpha,$ $N_{k\subseteq F}(\alpha)$, is the determinant of the linear transformation of $F$ given by multiplication by $\alpha$.
Prove that the norm is multiplicative: for $\alpha,\beta\in F$
$$N_{k\subseteq F}(\alpha\beta)=N_{k\subseteq F}(\alpha)N_{k\subseteq F}(\beta).$$
Compute the norm of a complex number viewed as an element of the extension $\mathbb{R}\subseteq\mathbb{C}$. Do the same for elements of an extension $\mathbb{Q}(\sqrt{d})$ of $\mathbb{Q}$, where $d$ is an integer that is not a square, and compare the result with Exercise III.4.10.

##### Solution

---

### Problem 13

Define the trace $tr_{k\subseteq F}(\alpha)$ of an element $\alpha$ of a finite extension $F$ of a field $k$ by following the lead of Exercise 1.12. Prove that the trace is additive:
$$tr_{k\subseteq F}(\alpha+\beta)=tr_{k\subseteq F}(\alpha)+tr_{k\subseteq F}(\beta)$$
for $\alpha,\beta\in F$. Compute the trace of an element of an extension $\mathbb{Q}\subseteq\mathbb{Q}(\sqrt{d})$, for $d$ an integer that is not a square.

##### Solution

---

### Problem 14

Let $k\subseteq k(\alpha)$ be a simple algebraic extension, and let $x^{d}+a_{d-1}x^{d-1}+\cdot\cdot\cdot+a_{0}$ be the minimal polynomial of $\alpha$ over $k$. Prove that
$$tr_{k\subseteq k(\alpha)}(\alpha)=-a_{d-1} \text{ and } N_{k\subseteq k(\alpha)}(\alpha)=(-1)^{d}a_{0}.$$
(Cf. Exercises 1.12 and 1.13.)

##### Solution

---

### Problem 15

Let $k\subseteq F$ be a finite extension, and let $\alpha\in F.$ Assume $[F:k(\alpha)]=r$. Prove that
$$tr_{k\subseteq F}(\alpha)=r\ tr_{k\subseteq k(\alpha)}(\alpha) \text{ and } N_{k\subseteq F}(\alpha)=N_{k\subseteq k(\alpha)}(\alpha)^{r}.$$
(Cf. Exercises 1.12 and 1.13.) (Hint: If $f_{1},...,f_{r}$ is a basis of $F$ over $k(\alpha)$ and $\alpha$ has degree $d$ over $k$, then $(f_{i}\alpha^{j})_{i=1,\cdot\cdot\cdot,r, j=0,\cdot\cdot\cdot, d-1}$ is a basis of $F$ over $k$. The matrix corresponding to multiplication by $\alpha$ with respect to this basis consists of $r$ identical square blocks.)

##### Solution

---

### Problem 16

Let $k\subseteq L\subseteq F$ be fields, and let $\alpha\in F$. If $k\subseteq k(\alpha)$ is a finite extension, then $L\subseteq L(\alpha)$ is finite and $[L(\alpha):L]\le[k(\alpha):k]$.

##### Solution

---

### Problem 17

Let $k\subseteq F=k(\alpha_{1},...,\alpha_{n})$ be a finitely generated extension. Prove that the evaluation map
$$k[t_{1},...,t_{n}]\rightarrow F, t_{i}\mapsto\alpha_{i}$$
is an epimorphism of rings (although it need not be onto).

##### Solution

---

### Problem 18

Let $R$ be a ring sandwiched between a field $k$ and an algebraic extension $F$ of $k$. Prove that $R$ is a field.
Is it necessary to assume that the extension is algebraic?

##### Solution

---

### Problem 19

Let $k\subseteq F$ be a field extension of degree $p$, a prime integer. Prove that there are no subrings of $F$ properly containing $k$ and properly contained in $F$.

##### Solution

---

### Problem 20

Let $p$ be a prime integer, and let $\alpha=\sqrt[p]{2}\in\mathbb{R}.$ Let $g(x)\in\mathbb{Q}[x]$ be any nonconstant polynomial of degree $<p$. Prove that $\alpha$ may be expressed as a polynomial in $g(\alpha)$ with rational coefficients.
Prove that an analogous statement for $\sqrt[4]{2}$ is false.

##### Solution

---

### Problem 21

Let $k\subseteq F$ be a field extension, and let $E$ be the intermediate field consisting of the elements of $F$ which are algebraic over $k$. For $\alpha\in F$ prove that $\alpha$ is algebraic over $E$ if and only if $\alpha\in E.$ Deduce that $\overline{\mathbb{Q}}$ is algebraically closed.

##### Solution

---

### Problem 22

Let $k\subseteq F$ be a field extension, and let $\alpha\in F$, $\beta\in F$ be algebraic, of degree $d$, $e$, resp. Assume $d, e$ are relatively prime, and let $p(x)$ be the minimal polynomial of $\beta$ over $k$. Prove $p(x)$ is irreducible over $k(\alpha)$.

##### Solution

---

### Problem 23

Express $\sqrt{2}$ explicitly as a polynomial function in $\sqrt{2}+\sqrt{3}$ with rational coefficients.

##### Solution

---

### Problem 24

Generalize the situation examined in Example 1.19: let $k$ be a field of characteristic $\ne 2$, and let $a,b\in k$ be elements that are not squares in $k$; prove that $k(\sqrt{a},\sqrt{b})=k(\sqrt{a}+\sqrt{b})$.
Prove that $k(\sqrt{a},\sqrt{b})$ has degree 2, resp., 4, over $k$ according to whether $ab$ is, resp., is not, a square in $k$.

##### Solution

---

### Problem 25

Let $\xi:=\sqrt{2+\sqrt{2}}.$
• Find the minimal polynomial of $\xi$ over $\mathbb{Q}$, and show that $\mathbb{Q}(\xi)$ has degree 4 over $\mathbb{Q}$.
• Prove that $\sqrt{2-\sqrt{2}}$ is another root of the minimal polynomial of $\xi$.
• Prove that $\sqrt{2-\sqrt{2}}\in\mathbb{Q}(\xi)$. (Hint: $(a+b)(a-b)=a^{2}-b^{2}.)$
• By Proposition 1.5, sending $\xi$ to $\sqrt{2-\sqrt{2}}$ defines an automorphism of $\mathbb{Q}(\xi)$ over $\mathbb{Q}$. Find the matrix of this automorphism w.r.t. the basis $1, \xi, \xi^{2}, \xi^{3}$.
• Prove that $Aut_{\mathbb{Q}}(\mathbb{Q}(\xi))$ is cyclic of order 4.

##### Solution

---

### Problem 26

Let $k\subseteq F$ be a field extension, let I be an indexing set, and let $\{\alpha_{i}\}_{i\in I}$ be a choice of elements of $F$. This choice determines a homomorphism $\varphi$ of $k$-algebras from the polynomial ring $k[I]$ on the set $I$ to $F$ (the polynomial ring is a free commutative $k$-algebra; cf. Proposition III.6.4). We say that $\{\alpha_{i}\}_{i\in I}$ is algebraically independent over $k$ if $\varphi$ is injective. For example, distinct elements $\alpha_{1},...,\alpha_{n}$ of $F$ are algebraically independent over $k$ if there is no nonzero polynomial $f(x_{1},...,x_{n})\in k[x_{1},...,x_{n}]$ such that $f(\alpha_{1},...,\alpha_{n})=0$.
Prove that $\alpha_{1},...,\alpha_{n}$ are algebraically independent if and only if the assignment $t_{1}\mapsto\alpha_{1},...,t_{n}\mapsto\alpha_{n}$ defines a homomorphism of $k$-algebras (and hence an isomorphism) from the field of rational functions $k(t_{1},...,t_{n})$ to $k(\alpha_{1},...,\alpha_{n}).$

##### Solution

---

### Problem 27

With notation and terminology as in Exercise 1.26, the indexed set $\{\alpha_{i}\}_{i\in I}$ is a transcendence basis for $F$ over $k$ if it is a maximal algebraically independent set in $F$.
• Prove that $\{\alpha_{i}\}_{i\in I}$ is a transcendence basis for $F$ over $k$ if and only if it is algebraically independent and $F$ is algebraic over $k(\{\alpha_{i}\}_{i\in I})$.
• Prove that transcendence bases exist. (Zorn)
• Prove that any two transcendence bases for $F$ over $k$ have the same cardinality. (Mimic the proof of Proposition VI.1.9. Don't feel too bad if you prefer to deal only with the case of finite transcendence bases.)
The cardinality of a transcendence basis is called the transcendence degree of $F$ over $k$, denoted $tr.deg_{k\subseteq F}$.

##### Solution

---

### Problem 28

Let $k\subseteq E\subseteq F$ be field extensions. Prove that $tr.deg_{k\subseteq F}$ is finite if and only if both $tr.deg_{k\subseteq E}$ and $tr.deg_{E\subseteq F}$ (see Exercise 1.27) are finite and in this case
$$tr.deg_{k\subseteq F}=tr.deg_{k\subseteq E}+tr.deg_{E\subseteq F}$$

##### Solution

---

### Problem 29

An extension $k\subseteq F$ is purely transcendental if it admits a transcendence basis $\{\alpha_{i}\}_{i\in I}$ (see Exercise 1.27) such that $F=k(\{\alpha_{i}\}_{i\in I})$.
Prove that any field extension $k\subseteq F$ may be decomposed as a purely transcendental extension followed by an algebraic extension. (Not all field extensions may be decomposed as an algebraic extension followed by a purely transcendental extension.)

##### Solution

---

### Problem 30

Let $k\subseteq k(\alpha)$ be a simple extension, with $\alpha$ transcendental over $k$. Let $E$ be a subfield of $k(\alpha)$ properly containing $k$. Prove that $tr.deg_{k\subseteq E}=1$.
Lüroth's theorem asserts that in this situation $k\subseteq E$ is itself a simple transcendental extension of $k$; that is, it is purely transcendental (Exercise 1.29).

##### Solution

---
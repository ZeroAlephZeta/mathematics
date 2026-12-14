---
aliases:
  - Section 4
---
### Problem 1

Verify that the module $\Lambda_{R}^{l}(M)$ constructed in §4.2 does satisfy the universal property for alternating multilinear maps. Construct a module $\mathbb{S}_{R}^{l}(M)$ satisfying the universal property for symmetric multilinear maps.

##### Solution

---

### Problem 2

Define the action of $\mathbb{T}_{R}^{l}, \mathbb{S}_{R}^{l}, \Lambda_{R}^{l}$ on $R$-linear maps, making covariant functors out of these notions.

##### Solution

---

### Problem 3

Let $I$ be the ideal $(x, y)$ in $k[x,y]$; so every element of $I$ may be written (of course, not uniquely) in the form $fx+gy$ for some polynomials $f, g\in k[x,y].$ Define a function $\varphi:I\times I\rightarrow k$ by prescribing
$$\varphi(f_{1}x+g_{1}y,f_{2}x+g_{2}y):=f_{1}(0,0)g_{2}(0,0)-f_{2}(0,0)g_{1}(0,0).$$
• Prove that $\varphi$ is well-defined.
• Prove that $\varphi$ is $k[x,y]$-bilinear and alternating.
• Prove that $I\wedge_{k[x,y]}I\ne 0.$
Note that $I$ has rank 1 as a $k[x,y]$-module; if it were free, its wedge with itself would have to vanish.

##### Solution

---

### Problem 4

Let $F_{1}$ and $F_{2}$ be free $R$-modules of finite rank.
• Construct a 'meaningful' isomorphism $det(F_{1})\otimes det(F_{2})\cong det(F_{1}\oplus F_{2})$.
• More generally, prove that
$$\Lambda_{R}^{r}(F_{1}\oplus F_{2})\cong\bigoplus_{i+j=r}(\Lambda_{R}^{i}F_{1})\otimes_{R}(\Lambda_{R}^{j}F_{2}).$$

##### Solution

---

### Problem 5

Verify that the multilinear map $\varphi_{I}$ defined in the proof of Lemma 4.3 is alternating.

##### Solution

---

### Problem 6

Let $V$ be a vector space, and let $v_{1},...,v_{l}\in V$. Prove that $v_{1},...,v_{l}$ are linearly independent if and only if $v_{1}\wedge\cdot\cdot\cdot\wedge v_{l}\ne 0.$

##### Solution

---

### Problem 7

Let $V$ be a $k$-vector space, and let $\{v_{1},...,v_{l}\}, \{w_{1},...,w_{l}\}$ be two sets of linearly independent vectors in $V$. Prove that $\{v_{1},...,v_{l}\}, \{w_{1},...,w_{l}\}$ span the same subspace of $V$ if and only if $v_{1}\wedge\cdot\cdot\cdot\wedge v_{l}$ and $w_{1}\wedge...\wedge w_{l}$ are nonzero multiples of each other in $\Lambda_{k}^{l}V$. Deduce that there is an injective function from the Grassmannian of $l$-dimensional subspaces of $V$ to the projective space $\mathbb{P}(\Lambda_{k}^{l}V)$: the Grassmannian is identified with the set of 'pure wedges' in the projectivization of the exterior power $\Lambda_{k}^{l}V$. This is called the Plücker embedding of the Grassmannian.

##### Solution

---

### Problem 8

The Plücker embedding described in Exercise 4.7 realizes the Grassmannian $Gr_{k}(2,4)$ of 2-dimensional subspaces of $k^{4}$ as a subset of the projectivization of $\Lambda_{k}^{2}k^{4}\cong k^{6}$. Choose projective coordinates $(x_{12}:x_{13}:x_{14}:x_{23}:x_{24}:x_{34})$ in $\mathbb{P}(\Lambda_{k}^{2}k^{4})$, listed according to the corresponding minors, as in Example 4.5. Prove that $Gr_{k}(2,4)$ is the locus of zeros
$$\mathcal{V}(x_{12}x_{34}-x_{13}x_{24}+x_{14}x_{23})$$
(notation as in Exercise VII.2.21). Prove that $Gr_{k}(2,4)$ may be covered with six copies of $\mathbb{A}_{k}^{4}$.

##### Solution

---

### Problem 9

Assume 2 is a unit in $R$, and let $F$ be a free $R$-module of finite rank.
• Define a function $\lambda:\Lambda_{R}^{2}(F)\rightarrow\mathbb{T}_{R}^{2}(F)$ on a basis $e_{i}\wedge e_{j}, i < j$, by setting $\lambda(e_{i}\wedge e_{j})=\frac{1}{2}(e_{i}\otimes e_{j}-e_{j}\otimes e_{i})$ and extending by linearity. Prove that $\lambda$ is an injective homomorphism of $R$-modules and $\lambda(f_{1}\wedge f_{2})=\frac{1}{2}(f_{1}\otimes f_{2}-f_{2}\otimes f_{1})$ for all $f_{1}, f_{2} \in F.$
• Define a function $\sigma:\mathbb{S}_{R}^{2}(F)\rightarrow\mathbb{T}_{R}^{2}(F)$ on a basis $e_{i}\otimes e_{j}, i \le j$, by setting $\sigma(e_{i}\otimes e_{j})=\frac{1}{2}(e_{i}\otimes e_{j}+e_{j}\otimes e_{i})$ and extending by linearity. Prove that $\sigma$ is an injective homomorphism of $R$-modules and $\sigma(f_{1}\otimes f_{2})=\frac{1}{2}(f_{1}\otimes f_{2}+f_{2}\otimes f_{1})$ for all $f_{1}, f_{2} \in F.$
• Prove that $\lambda$ identifies $\Lambda_{R}^{2}(F)$ with the kernel of the map $\mathbb{T}_{R}^{2}(F)\rightarrow\mathbb{S}_{R}^{2}(F)$ and $\sigma$ identifies $\mathbb{S}_{R}^{2}(F)$ with the kernel of the map $\mathbb{T}_{R}^{2}(F)\rightarrow\Lambda_{R}^{2}(F)$.
In particular, there is a 'meaningful' isomorphism $F\otimes_{R}F\cong\Lambda_{R}^{2}(F)\oplus\mathbb{S}_{R}^{2}(F).$

##### Solution

---

### Problem 10

Prove the equivalence $(ii) \iff (iii)$ in Lemma 4.9.

##### Solution

---

### Problem 11

Let $I\subseteq k[x_{0},...,x_{n}]$ be a homogeneous ideal. Prove that the condition '$F(c_{0},...,c_{n})=0$ for all $F\in I$' for a point $(c_{0}:...:c_{n})\in\mathbb{P}_{k}^{n}$ is well-defined: it does not depend on the representative $(c_{0},...,c_{n})$ chosen for the point $(c_{0}:...:c_{n}).$ Thus, every homogeneous ideal $I\subseteq k[x_{0},...,x_{n}]$ determines a 'projective algebraic set'
$$\mathcal{V}(I):=\{(c_{0}:...:c_{n})\in\mathbb{P}_{K}^{n}|(\forall F\in I), F(c_{0},...,c_{n})=0\}$$
Note that $\mathcal{V}((x_{0},...,x_{n}))=\emptyset$. The ideal $(x_{0},...,x_{n})=\bigoplus_{i>0}k[x_{0},...,x_{n}]_{i}$ is called the irrelevant ideal.

##### Solution

---

### Problem 12

Prove the 'weak homogeneous Nullstellensatz': if $k$ is algebraically closed and $I\subseteq k[x_{0},...,x_{n}]$ is an ideal, then $\mathcal{V}(I)=\emptyset$ if and only if $\sqrt{I}$ is either $k[x_{0},...,x_{n}]$ or the irrelevant ideal $(x_{0},...,x_{n})$.

##### Solution

---

### Problem 13

Let $k$ be a field of characteristic zero. A differential operator in one variable, with polynomial coefficients, is a linear combination
$$a_{0}(x)+a_{1}(x)\partial_{x}+\cdot\cdot\cdot+a_{r}(x)\partial_{x}^{r}$$
where $a_{i}(x)\in k[x]$. Here $x$ acts on a polynomial $f(x)\in k[x]$ by multiplication by $x$, while $\partial_{x}$ acts by taking a formal derivative. With the evident operations, differential operators form a ring, called the (first) Weyl algebra. Note that the Weyl algebra is noncommutative: for example, $(\partial_{x}x-x\partial_{x})f(x)=f(x)$, or put otherwise
$$\partial_{x}x-x\partial_{x}=1$$
in the Weyl algebra. Prove that the Weyl algebra is isomorphic to the quotient $\mathbb{T}_{k}^{*}(\langle x,y\rangle)/(yx-xy-1)$.

##### Solution

---

### Problem 14

Let $F$ be a free $R$-module of rank $r$. Prove that $\mathbb{S}_{R}^{l}(F)$ is free, and compute its rank.

##### Solution

---

### Problem 15

Let $F_{1}, F_{2}$ be free $R$-modules of finite rank. Prove that $\mathbb{S}_{R}^{*}(F_{1}\oplus F_{2})\cong \mathbb{S}_{R}^{*}(F_{1})\otimes_{R}\mathbb{S}_{R}^{*}(F_{2})$.

##### Solution

---

### Problem 16

Verify the skew commutativity of the exterior algebra, stated in Remark 4.11.

##### Solution

---

### Problem 17

Let $V$ be a $k$-vector space of dimension $r$. Prove that, as a vector space, the exterior algebra $\Lambda_{k}^{*}(V)$ has dimension $2^{r}$.

##### Solution

---

### Problem 18

Prove that the Rees algebra $Rees_{R}(I)$ of an ideal $I$ is Noetherian if $R$ is Noetherian.

##### Solution

---

### Problem 19

Let $R$ be a Noetherian ring, $I$ an ideal of $R$, and consider the Rees algebra $Rees_{R}(I)=\bigoplus_{l\ge 0}I^{l}$.
• For $l\ge 0$ let $J_{l}\subseteq I^{l}$ be ideals of $R$, and view $J:=\bigoplus_{l\ge 0}J_{l}$ as a sub-$R$-module of $Rees_{R}(I)$. Prove that $J$ is an ideal of $Rees_{R}(I)$ if and only if $I^{n}J_{l}\subseteq J_{l+n}$ for all $l, n\ge 0$.
• Assume $J:=\bigoplus_{l\ge 0}J_{l}$ is an ideal of $Rees_{R}(I)$. Prove that $J$ admits a finite set of homogeneous generators.
• Choose a finite set of homogeneous generators for $J$, and let $s$ be the largest degree of an element in this set. Prove that $J_{s+1}\subseteq I^{s+1}J_{0}+I^{s}J_{1}+\cdot\cdot\cdot+IJ_{s}$ (as ideals of $R$).
• Prove that $J_{s+l}=I^{l}J_{s}$ for all $l\ge 0$.
This is a particular case of the 'Artin-Rees' lemma.

##### Solution

---

### Problem 20

Let $R$ be a Noetherian ring, and let $I$ be an ideal of $R$. Prove that $I\cdot\bigcap_{n\ge 0}I^{n}=\bigcap_{n\ge 0}I^{n}.$

##### Solution

---

### Problem 21

Let $k$ be a field, and consider the ideal $I=(x, y)$ in the ring $R=k[x,y]$. Prove that the Rees algebra $\bigoplus_{j\ge 0}I^{j}$ is isomorphic to the quotient of a polynomial ring $k[x,y,s,t]$ by the ideal $(tx-sy)$. Deduce that, in this case, the Rees algebra of $I$ is isomorphic to the symmetric algebra $\mathbb{S}_{k[x,y]}^{*}(I)$.

##### Solution

---

### Problem 22

Let $\underline{a}$ denote a list $a_{1},...,a_{n}$ of elements of $R$, and let $F\cong R^{n}$. Rename $\Lambda_{R}^{r}(F)$ by $K_{r}(\underline{a})$. Define $R$-module homomorphisms $d_{r}:K_{r}(\underline{a})\rightarrow K_{r-1}(\underline{a})$ on bases by setting
$$d_{r}(e_{i_{1}}\wedge\cdot\cdot\cdot\wedge e_{i_{r}})=\sum_{j=1}^{r}(-1)^{j-1}a_{i_{j}}e_{i_{1}}\wedge\cdot\cdot\cdot\wedge \widehat{e_{i_{j}}} \wedge\cdot\cdot\cdot\wedge e_{i_{r}}.$$
where the hat denotes that the hatted element is omitted.
• Prove that $d_{r-1}\circ d_{r}=0$.
Thus, a collection $a_{1},...,a_{n}$ of elements of $R$ determines a complex of $R$-modules
$$0\longrightarrow K_{n}(\underline{a})\longrightarrow\cdot\cdot\cdot\longrightarrow K_{1}(\underline{a})\longrightarrow K_{0}(\underline{a})=R\longrightarrow R/I\longrightarrow 0$$
where $I=(a_{1},...,a_{n})$. This is called the Koszul complex of $\underline{a}$.
• Check that the complexes constructed in Exercises VI.4.13 and VI.4.14 are Koszul complexes.

##### Solution

---
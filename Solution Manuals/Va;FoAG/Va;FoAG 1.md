---
aliases:
  - Chapter 1
  - Just enough category theory to be dangerous
---
## Section 1.1. Categories and functors

### Exercise 1.1.A

A category in which each morphism is an isomorphism is called a groupoid. (This notion is not important in what we will discuss. The point of this exercise is to give you some practice with categories, by relating them to an object you know well.)
1. A perverse definition of a group is: a groupoid with one object. Make sense of this. (Similarly, in case you care, a perverse definition of a monoid is: a category with one object.)
2. Describe a groupoid that is not a group.

##### Solution

1. For each group $G$, let $\ast$ be a dummy object and consider the category $BG$ with $\mathrm{Obj}(BG)=\left\{ \ast \right\}$ and $\mathrm{Mor}(BG)=G$, and composition is just the group operation.
2. The fundamental groupoid of a nondegenerate (i.e. with at least two points) space. Also, any equivalence relation on a set forms a groupoid, and it is a group only in trivial cases.

---

### Exercise 1.1.B

If $A$ is an object in a category $\mathscr{C}$, show that the invertible elements of $\mathrm{Mor}(A,A)$ form a group (called the *automorphism group* of $A$, denoted by $\mathrm{Aut}(A)$). What are the automorphism groups of the objects in Examples 1.1.2 (Sets) and 1.1.3 (Vector spaces over $k$)? Show that two isomorphic objects have isomorphic automorphism groups.

##### Solution

For a set $X$, $\mathrm{Aut}_{\mathsf{Set}} (X)$ is the set of bijections $X\to X$, also known as the *symmetries* of $X$, denoted $\mathrm{Sym}(X)$. For a vector space $V$ over $k$, $\mathrm{Aut}_{\mathsf{Vec}_{k}} (V)$ is the group of invertible linear maps $V\to V$, denoted $\mathrm{GL}(V)$. If $V$ is (finite) $n$-dimensional then this is also the same as $\mathrm{GL}_{n}(k)$, the group of $n\times n$ invertible matrices over $k$.

Let $\mathscr{C}$ be a category with isomorphic objects $A$ and $B$, and isomorphisms $\varphi$ and $\psi$ between them. Then we have an isomorphism $\phi:\mathrm{Aut}_{\mathscr{C}} (A)\to \mathrm{Aut}_{\mathscr{C}} (B)$ given by $\phi=\varphi_{*}\psi^{*}$, i.e. $\sigma \mapsto\varphi \circ\sigma \circ\psi$.

---

### Exercise 1.1.C

Let $(\cdot)^{\lor \lor} : \mathrm{fdVec}_k \to \mathrm{fdVec}_k$ be the double dual functor from the category of finite-dimensional vector spaces over kto itself. Show that $(\cdot)^{\lor \lor}$ is naturally isomorphic to the identity functor on $\mathrm{fdVec}_k$. (Without the finite-dimensionality hypothesis, we only get a natural transformation of functors from $\mathrm{id}$ to $(\cdot)^{\lor \lor}$.)

##### Solution

To show a natural isomorphism $\Phi: \mathrm{id}_{\mathrm{Vec}_{k}}\to(-)^{\lor \lor}$, we first find isomorphisms $$  \mathrm{ev}: V\to V^{\lor \lor}\quad \text{by}\quad v\mapsto (\mathrm{ev}_{v}: \phi \mapsto \phi(v) ),  $$
for each $V$ in $\mathrm{Vec}_{k}$. These are obviously linear. They are injective because for all $v\ne 0$ there is $\phi_{v}\in V^{\lor}$ such that $\phi_{v}(v)\ne 0$, so $v\in \mathrm{ker}(\mathrm{ev})$ implies $v=0$. They are surjective because ...
Now we show that this is indeed natural. Consider any $T:V\to W$. We have $\mathrm{ev}\circ T:V\to W^{\lor \lor}$ given by $\mathrm{ev}_{Tv}(\phi)=\phi(Tv)$ for all $\phi\in W^{\lor}$. Also $T^{\lor \lor}\circ\mathrm{ev}:V\to W^{\lor \lor}$ is given by $$  T^{\lor \lor}(\mathrm{ev}_{v}) (\phi) = \mathrm{ev}_{v}(T^{\lor}(\phi) ) = \mathrm{ev}_{v}(\phi \circ T) = \phi(Tv) ,  $$
for all $\phi\in W^{\lor}$. Therefore $T^{\lor \lor}\circ\mathrm{ev}=\mathrm{ev}\circ T$, and the evaluation map is natural, hence a natural isomorphism since each of its components are isomorphisms.

---

### Exercise 1.1.D

Show that $\mathscr{V}\to \mathrm{fdVec}_{k}$ gives an equivalence of categories, by describing an “inverse” functor.

*Let $\mathscr{V}$ be the category whose objects are the $k$-vector spaces $k^n$ for each $n\geq 0$ (there is one vector space for each $n$), and whose morphisms are linear transformations. The objects of $\mathscr{V}$ can be thought of as vector spaces with bases, and the morphisms as matrices.*

##### Solution

Have already done this in [[ML;CWM 1.4#Problem 6|Mac Lane]].

---

## Section 1.2. Universal properties determine an object up to unique isomorphism

### Exercise 1.2.A

Show that any two initial objects are uniquely isomorphic. Show that any two final objects are uniquely isomorphic.

##### Solution

Consider two initial objects in a category, $A$ and $B$. Then there are unique maps $a:A\to A$, $b: B\to B$, $c: A\to B$, $d: B\to A$. Since identities have to exist, and by the uniqueness of these maps we see that $$  dc=a=\mathrm{id}_{A}\quad \text{and}\quad cd=b=\mathrm{id}_{B}.  $$
Also, by the uniqueness of these maps, $A$ and $B$ are isomorphic by unique isomorphisms.

---

### Exercise 1.2.B

What are the initial and final objects in $\mathrm{Sets}$, $\mathrm{Rings}$, and $\mathrm{Top}$ (if they exist)? How about in the two examples of §1.1.9 (posets — subsets and topologies)?

##### Solution

| category       | *Sets*    | *Rings*                                                                       | *Top*                      | subsets   | topology             |
| -------------- | --------- | ----------------------------------------------------------------------------- | -------------------------- | --------- | -------------------- |
| initial object | empty set | $\mathbb{Z}$ if homomorphisms<br>are taken unital,<br>the zero ring otherwise | empty space                | empty set | empty set            |
| final object   | singleton | zero ring                                                                     | point space<br>(singleton) | the set   | the (underlying) set |

---

### Exercise 1.2.C

Show that $A\to S^{-1}A$ is injective if and only if $S$ contains no zerodivisors.

##### Solution

($\quad\Longrightarrow\quad$) If $a\in S$ is a zerodivisor with $b\in A$ such that $ab=0$. Then notice that $\frac{b}{1}= \frac{0}{a}=\frac{0}{1}$. Then $b$ and $0$ have the same image in $S^{-1}A$.

($\quad\Longleftarrow\quad$) If $\frac{a}{1}=\frac{b}{1}$ for $a\ne b$, then we see that $$  \frac{a-b}{1}= \frac{a}{1}-\frac{b}{1} = \frac{0}{1},  $$
so there is $s\in S$ such that $s(a-b)=0$, i.e. $S$ has a zerodivisor.

---

### Exercise 1.2.D

Verify that $A\to S^{-1}A$ satisfies the following universal property: $S^{-1}A$ is initial among $A$-algebras $B$ where every element of $S$ is sent to an invertible element in $B$.

##### Solution

 Consider $\varphi: A\to B$. If $\varphi(s)$ is invertible for all $s\in S$, then we can get a map corresponding map $\tilde{\varphi}: S^{-1}A\to B$ given by $\tilde{\varphi}\left( \frac{a}{s} \right)\coloneqq\varphi(a)\varphi(s)^{-1}$. This is well-defined because if $\frac{a_{1}}{s_{1}}=\frac{a_{2}}{s_{2}}$ then there is $s\in S$ such that $s(a_{1}s_{2}-a_{2}s_{1})=0$, so $$  \begin{flalign} &  &  \varphi(s(a_{1}s_{2}-a_{2}s_{1})  ) & =\varphi(s) [\varphi(a_{1}) \varphi(s_{2}) -\varphi(a_{2}) \varphi(s_{1}) ] =0 &  \\
  & \implies  & \varphi(a_{1}) \varphi(s_{2})  & = \varphi(a_{2}) \varphi(s_{1}) & [\text{Since }\varphi(s) \text{ is invertible}]   \\
  & \implies  & \varphi(a_{1}) \varphi(s_{1}) ^{-1} & =\varphi(a_{2}) \varphi(s_{2}) ^{-1}. \end{flalign}    $$
  Then clearly $$  \tilde{\varphi}(a) =\tilde{\varphi}\left( \frac{a}{1} \right) =\varphi(a) \varphi(1) ^{-1}=\varphi(a) ,\quad \forall a\in A.  $$
 If there is another $\psi: S^{-1}A\to B$ such that $\psi|_{A}=\varphi$ then we see that $\psi(x)=\tilde{\varphi}(x)=\varphi(x)$ for all $x\in A$, and therefore $$\varphi(a)=\psi(a)=\psi\left( \frac{a}{s}s \right)=\psi\left( \frac{a}{s} \right)\psi(s)=\psi\left( \frac{a}{s} \right)\varphi(s),$$
 so $\psi\left( \frac{a}{s} \right)=\varphi(a)\varphi(s)^{-1}=\tilde{\varphi}\left( \frac{a}{s} \right)$ for all $\frac{a}{s}\in S^{-1}A$. So this map $\tilde{\varphi}$ is unique.

----

### Exercise 1.2.E

Show that $\phi:M\to S^{-1}M$ exists, by constructing something satisfying the universal property.

##### Solution

Define $S^{-1}M$ to be the set of "fractions" $\frac{m}{s}$ with appropriate conditions. Define the action of $S^{-1}A$ by $\frac{a}{s_{1}}\cdot \frac{m}{s_{2}}\coloneqq \frac{am}{s_{1}s_{2}}$. This gives us both an $S^{-1}A$-module and $A$-module $S^{-1}M$. Define $\phi:M\to S^{-1}M$ by $\phi(m)=\frac{m}{1}$.

Suppose we have a module $N$ with the action $A\to \mathrm{End}_{\mathsf{Ab}} (N)$ restricting to $S\to \mathrm{Aut}_{\mathsf{Ab}} (N)$, and let an $A$-linear $\alpha: M\to N$ be given. Define $\tilde{\alpha}: S^{-1}M\to N$ by $$  \tilde{\alpha}\left( \frac{m}{s} \right) \coloneqq  s ^{-1}\alpha(m),\quad \forall m\in M,s\in S.   $$
This is also well-defined because if $\frac{m_{1}}{s_{1}}=\frac{m_{2}}{s_{2}}$, there is $s\in S$ such that $s(s_{2}m_{1}-s_{1}m_{2})=0$. Therefore $$  \begin{align} &  &  \alpha(s(s_{2}m_{1}-s_{1}m_{2}) )  & =s(s_{2}\alpha(m_{1}) -s_{1}\alpha(m_{2}) )= 0 &  \\
 & \implies  & s_{2}\alpha(m_{1})  & = s_{1}\alpha(m_{2})  & [\text{Since }s\text{ is invertible in }N] \\
 & \implies  & s_{1}^{-1}\alpha(m_{1})  & =s_{2}^{-1}\alpha(m_{2}) .  \end{align}   $$
Also, clearly by definition, $\alpha=\tilde{\alpha}\circ\phi$.
If there is another map $\beta: S^{-1}M\to N$ such that $\alpha=\beta \circ\varphi$ then $\beta(m)=\alpha(m)$ for all $m\in M$, so for all $\frac{m}{s}\in M$, we see that $$  \begin{align}  &  & \alpha(m)  & =\beta(m) =\beta\left( s \frac{m}{s} \right) = s\beta\left( \frac{m}{s} \right) &  \\
 & \implies  & \beta\left( \frac{m}{s} \right)  & = s ^{-1}\alpha(m) =\tilde{\alpha}\left( \frac{m}{s} \right) . \end{align}   $$
 Therefore $\beta=\tilde{\alpha}$ and this map is unique.

---

### Exercise 1.2.F

1. Show that localization commutes with finite products, or equivalently, with finite direct sums. In other words, if $M_1, \dots, M_n$ are $A$-modules, describe an isomorphism (of $A$-modules, and of $S^{-1}A$-modules) $$  S^{-1}(M_{1}\times \dots \times M_{n}) \to(S^{-1}M_{1}) \times \dots \times (S^{-1}M_{n}) .  $$
2. Show that localization commutes with arbitrary direct sums.
3. Show that “localization does not necessarily commute with infinite products”: the obvious map $S^{-1}\prod_{i}M_{i}\to \prod_{i}S^{-1}M_{i}$ induced by the universal property of localization is not always an isomorphism. (Hint: $(1,1/2,1/3,1/4,...) \in \mathbb{Q}\times \mathbb{Q}\times \cdots$.)

##### Solution

1. We directly show that localisation commutes with all direct sums.
2. Given a family $\left\{ M_{\alpha} \mid\alpha\in \Lambda \right\}$, define $$f: S^{-1}\bigoplus M_{\alpha}\to \bigoplus S^{-1}M_{\alpha} \quad\text{and}\quad g:\bigoplus S^{-1}M_{\alpha}\to S^{-1}\bigoplus M_{\alpha}$$
   as follows. For $m\in \bigoplus M_{\alpha}$ of finite support and $s \in S$, define $f(m /s)$ to be the map $\alpha \mapsto m_{\alpha}/s$. This has finite support. Moreover, given $m /s\in \bigoplus S^{-1}M_{\alpha}$ where $m:\Lambda\to \bigcup M_{\alpha}$ has finite support $X$, given by the map $\alpha \mapsto m_{\alpha} /s_{\alpha}$, define $t\coloneqq \prod_{\alpha\in X}s_{\alpha}$. This is a finite product, and and define $t_{\alpha}\coloneqq ts_{\alpha}^{-1}$ for all $\alpha\in X$ and $t_{\alpha}=1$ otherwise. Then define $m'_{\alpha}\coloneqq t_{\alpha}m_{\alpha}$ for all $\alpha\in\Lambda$. Then define $g(m /s)\coloneqq m' /t$, i.e. $(\alpha \mapsto m'_{\alpha}) /t\in S^{-1}\bigoplus M_{\alpha}$. This map $g$ is the equivalent of "factoring out the denominator" from $m /s\in \bigoplus S^{-1}M_{\alpha}$. Both $f$ and $g$ are, quite trivially, $A$-linear maps. Moreover, they are inverses of each other by construction.
3. The same $g$ does not work for an infinite product because the support $X$ is not necessarily finite and the denominator cannot be factored out completely. In particular, letting $A=\mathbb{Z}$, $\Lambda=\mathbb{N}$, $M_{\alpha}=\mathbb{Z}$, and $S=\mathbb{N}$, we see that there is no $z\in \prod M_{\alpha}=\mathbb{Z}^{\mathbb{N}}$ and $n\in S$ such that $z /n=\left( 1, \frac{1}{2}, \frac{1}{3},\cdots \right)$, because there is always a denominator $n+1$ present in this infinite tuple.

---

### Exercise 1.2.G

Show that $$  \frac{\mathbb{Z}}{10\mathbb{Z}}\otimes _{\mathbb{Z}} \frac{\mathbb{Z}}{12\mathbb{Z}}\cong \frac{\mathbb{Z}}{2\mathbb{Z}}.  $$

##### Solution

Since $$  12([1] _{10}\otimes [1] _{12}) = [1] _{10}\otimes [12] _{12} = [1] _{10}\otimes [0]_{12} = 0 = [0] _{10}\otimes [1] _{12}= [10] _{10}\otimes [1] _{12} = 10([1] _{10}\otimes [1] _{12}) ,   $$
we see that $2([1]\otimes[1])=0$. Moreover, $[1]\otimes[1]\ne 0$. Therefore we have a surjection $\mathbb{Z}\twoheadrightarrow \frac{\mathbb{Z}}{(10)}\otimes \frac{\mathbb{Z}}{(12)}$ given by $n\mapsto n([1]_{10}\otimes[1]_{12})$. This is $\mathbb{Z}$-linear, and is surjective since for $[a]\in \mathbb{Z} /(10)$ and $[b]\in \mathbb{Z} /(12)$, we have $ab\mapsto ab([1]\otimes[1])=[a]\otimes[b]$. The kernel contains $2$ but not $1$, and therefore the kernel is $2\mathbb{Z}$, concluding the proof.

---

### Exercise 1.2.H

Show that $(-)\otimes_{A}N$ gives a covariant functor $\mathrm{Mod}_{A}\to \mathrm{Mod}_{A}$. Show that $(-)\otimes_{A}N$ is right exact, i.e. if $$  M'\to M\to M''\to 0  $$
is an exact sequence of $A$-modules, then $$  M'\otimes _{A}N\to M\otimes _{A}N\to M''\otimes _{A}N\to 0  $$
is also exact.

##### Solution



---

### Exercise 1.2.I

Show that $(T,t: M\times N\to T)$ is unique up to unique isomorphism.

*We can take this as the definition of the tensor product as follows. It is an $A$-module $T$ along with an $A$-bilinear map $t: M\times N \to T$, such that given any $A$-bilinear map $t': M\times N\to T'$, there is a unique $A$-linear map $f: T \to T'$such that $t' = f\circ t$.*

##### Solution

Consider a category $B_{A}(M,N)$ whose objects are pairs $(X,x)$ of an $A$-module $X$ and a bilinear $x: M\times N\to X$, and where the morphisms $f:(X,x)\to(Y,y)$ are $A$-linear maps $f: X\to Y$ such that $y=f\circ x$. This is indeed a category (a comma category, in fact) and the tensor product $(T,t)$ has been defined as the initial object in this category. Therefore it is unique upto unique isomorphism.

---

### Exercise 1.2.J

Show that the construction of §1.2.5 satisfies the universal property of tensor product.

##### Solution

---

### Exercise 1.2.K

1. If $M$ is an $A$-module and $A\to B$ is a morphism of rings, give $B\otimes_{A}M$ the structure of a $B$-module (this is part of the exercise). Show that this describes a functor $\mathrm{Mod}_A \to \mathrm{Mod}_B$.
2. (**tensor product of rings**) If further $A\to C$ is another morphism of rings, show that $B\otimes_{A}C$ has a natural structure of a ring.

##### Solution

1. The ring morphism $A\to B$ turns $B$ into an $A$-algebra, hence an $A$-module. So for any $A$-module $M$, we have the $A$-module $B\otimes_{A}M$. This is of course an Abelian group. The action of $B$ can be defined by $$  b\cdot \sum a_{ij} b_{i}\otimes m_{j}\coloneqq \sum a_{ij}(bb_{i})\otimes m_{j}.   $$
   This trivially satisfies the criteria of a ring action since tensors are bilinear and $A$ has a ring action on $B\otimes_{A}M$. This is the object mapping of a functor $\mathrm{Mod}_{A}\to \mathrm{Mod}_{B}$, where for each $f: M\to N$ in $\mathrm{Mod}_{A}$ we define the corresponding $\tilde{f}: B\otimes M\to B\otimes N$ by $$  \tilde{f}\left[ \sum a_{ij} b_{i}\otimes m_{j} \right] \coloneqq \sum a_{ij} b_{i}\otimes f(m_{j}) .   $$
   This is $B$-linear and the mapping is functorial by the bilinearity of tensors.
2. The multiplication $(b_{1}\otimes c_{1})(b_{2}\otimes c_{2})=b_{1}b_{2}\otimes c_{1}c_{2}$ turns $B\otimes_{A}C$ into an associative, commutative, unital $A$-algebra.

---

### Exercise 1.2.L

If $S$ is a multiplicative subset of $A$ and $M$ is an $A$-module, describe a natural isomorphism $S^{-1}A\otimes_{A}M\stackrel{\sim}{\longrightarrow} S^{-1}M$ (as $S^{-1}A$-modules and as $A$-modules).

##### Solution

We describe the two mutually inverse mappings. $$  \sum a_{ij} \frac{r_{i}}{s_{i}}\otimes m_{j}\mapsto \frac{\sum a_{ij}r_{i}s'_{i}m_{j}}{\prod s_{i} }\quad \text{and}\quad \frac{m}{s}\mapsto \frac{1}{s}\otimes m.  $$
Here $a_{ij}$ are coefficients of finite support and $s_{i}\in S$ also have finite support (all but finitely many are $1$), and $s_{k}'\coloneqq s_{k}^{-1}\prod s_{i}$. These mappings are mutual inverses, as under the composition we see that $$  \begin{gather}  \frac{m}{s} \mapsto \frac{1}{s}\otimes m \mapsto \frac{m}{s}\\ \sum a_{ij} \frac{r_{i}}{s_{i}}\otimes m_{j}\mapsto \frac{\sum a_{ij}r_{i}s'_{i}m_{j}}{\prod s_{i}}\mapsto \frac{1}{\prod s_{i}}\otimes \sum a_{ij}r_i s'_{i}m_{j} =\sum a_{ij}r_{i}s'_{i} \frac{1}{\prod s_{i}}\otimes m_{j} = \sum a_{ij} \frac{r_{i}}{s_{i}}\otimes m_{j}.  \end{gather}  $$
These mappings are also $A$-linear, and $S^{-1}A$-linear.

---


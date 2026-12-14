---
aliases:
  - Monics, epis, and zeros
---
### Problem 1

Find a category with an arrow which is both epi and monic, but not invertible (e.g., dense subset of a topological space).

##### Solution

There are several such examples:
- In $\mathbf{HausTop}$, the category of $\mathbf{T_{2}}$ topological spaces with continuous maps, consider any space $X$ with a dense subset $A\subseteq X$ in the subspace topology, with the embedding $\iota :A\hookrightarrow X$. We claim that $\iota$ is both monic and epic (but of course not an homeomorphism). Firstly, for $f\ne g:Y\to A$, suppose $f(y)\ne g(y)$ with $y\in Y$. Then of course $\iota(f(g))\ne \iota(g(y))$ since $\iota$ is injective. So $\iota \circ f\ne \iota \circ g$, and $\iota$ is monic.
  Now suppose we have $f,g:X\to Y$ such that $f \circ\iota=g\circ\iota=:h$. So we have a continuous map $h: A\to Y$ that has extensions $f,g: \overline{A}=X\to Y$. Since the extension is unique, we see that $f=g$, hence $\iota$ is epic. But $\iota$ is not invertible since it is not a bijection.
- 

---

### Problem 2

Prove that the composite of monics is monic, and likewise for epis.

##### Solution

Suppose $f: a\to b$ and $g: b\to c$ are both monic. Suppose for $\alpha_{1},\alpha_{2}: x\to a$ we have $gf\alpha_{1}=gf\alpha_{2}$. Since $g$ is monic, we get $f\alpha_{1}=f\alpha_{2}$. Since $f$ is monic we conclude that $\alpha_{1}=\alpha_{2}$ so $gf$ is monic.

Now suppose both $f$ and $g$ are epi. And for $\beta_{1},\beta_{2}:c\to x$ we have $\beta_{1}gf=\beta_{2}gf$. Since $f$ is epi we have $\beta_{1}g=\beta_{2}g$. Since $g$ is epi we conclude that $\beta_{1}=\beta_{2}$.

---

### Problem 3

If a composite $g \circ f$ is monic, so is $f$. Is this true of $g$?

##### Solution

Suppose $f$ is not monic. Then there are $\alpha_{1},\alpha_{2}$ composable with $f$ such that $\alpha_{1}\ne \alpha_{2}$ but $f\alpha_{1}=f\alpha_{2}$. Then $gf\alpha_{1}=gf\alpha_{2}$, so $gf$ is not monic either. So by contrapositive, if $gf$ is monic then so is $f$.

It is possible that $g$ is not monic but $gf$ is monic. Consider $f: \left\{ 1 \right\}\hookrightarrow \left\{ 1,2 \right\}$ and $g: \left\{ 1,2 \right\}\twoheadrightarrow \left\{ 1 \right\}$. Then clearly $g$ is not monic, while $gf= \mathrm{id}_{\left\{ 1 \right\}}$ is.

---

### Problem 4

Show that the inclusion $\mathbf{Z} \to \mathbf{Q}$ is epi in the category $\mathbf{Rng}$.

##### Solution

Consider the inclusion $\iota : \mathbb{Z}\hookrightarrow\mathbb{Q}$ and let $\alpha_{1},\alpha_{2}: \mathbb{Q}\to R$ be homomorphisms in $\mathbf{Rng}$. If $\alpha_{1} \iota=\alpha_{2}\iota$, then we see that for every $n\in \mathbb{Q}\cap \mathbb{Z}$, $\alpha_{1}(n)=\alpha_{2}(n)$. Also, since $\varphi\left(  \frac{1}{n} \right)=\varphi(n)^{-1}$ ($n\ne 0$) for any homomorphism $\varphi$ from $\mathbb{Q}$, we see that for any $\frac{p}{q}\in \mathbb{Q}$, $$  \alpha_{1}\left( \frac{p}{q} \right)= \alpha_{1}(p)\alpha_{1}(q)^{-1} = \alpha_{2}(p)\alpha_{2}(q)^{-1}=\alpha_{2}\left( \frac{p}{q} \right).  $$
Therefore $\alpha_{1}=\alpha_{2}$, and $\iota: \mathbb{Z}\hookrightarrow\mathbb{Q}$ is epi.

---

### Problem 5

In $\mathbf{Grp}$ prove that every epi is surjective (Hint. If $\varphi : G \to H$ has image $M$ not $H$, use the factor group $H/M$ if $M$ has index 2. Otherwise, let $\text{Perm } H$ be the group of all permutations of the set $H$, choose three different cosets $M$, $M u$ and $M v$ of $M$, define $\sigma \in \text{Perm } H$ by $\sigma(x u) = x v$, $\sigma(x v) = x u$ for $x \in M$, and $\sigma$ otherwise the identity. Let $\psi : H \to \text{Perm } H$ send each $h$ to left multiplication $\psi_h$ by $h$, while $\psi'_h = \sigma^{-1} \psi_h \sigma$. Then $\psi \varphi = \psi' \varphi$, but $\psi \neq \psi'$).

##### Solution



---

### Problem 6

In $\mathbf{Set}$, show that all idempotents split.

##### Solution

Suppose $f$ is an arrow $f:a\to a$ in $\mathbf{Set}$ and $f^{2}=f$. There are arrows $\pi: a\twoheadrightarrow b$ and $\iota: b \hookrightarrow a$ where $b= a/\sim$ with the equivalence $\sim$ being defined by $x\sim y$ if and only if $f(x)=f(y)$. Then $f=\iota \pi$. We claim that $\pi\iota=\mathrm{id}_{b}$. This is because for any $[x]\in b$ where $x\in a$, if $y=\iota[x]$ then $f(x)=y$, so $f(y)=f(f(x))=f(x)=y$. Hence $x\sim y$ and $[x]=[y]$. Therefore $\pi(y)=[x]$ as well. This shows that $\pi\iota=\mathrm{id}_{b}$, i.e. any idempotent $f$ in $\mathbf{Set}$ splits.

---

### Problem 7

An arrow $f : a \to b$ in a category $C$ is *regular* when there exists an arrow $g : b \to a$ such that $f g f = f$. Show that $f$ is regular if it has either a left or a right inverse, and prove that every arrow in $\mathbf{Set}$ with $a \neq \emptyset$ is regular.

##### Solution

If $f$ has a left-inverse $g$, then $$fgf=f(gf)=f\mathrm{id}=f$$ and if $f$ has a right-inverse $h$ then also $$fgf=(fg)f=\mathrm{id}f=f.$$
Every function $f: a\to b$ can be written as $f=\iota \pi$ where $\pi: a\twoheadrightarrow c$ is the canonical projection onto $c\coloneqq a/\sim$ with $\sim$ being the fibre relation $a_{1}\sim a_{2}\iff f(a_{1})=f(a_{2})$, and $\iota: c\hookrightarrow b$ is the canonical injection of $c$ into $b$. Moreover, since $\pi$ and $\iota$ are surjective and injective respectively, there are functions $\pi': c\to a$ such that $\pi \pi'=\iota'\iota= \mathrm{id}_{c}$. This is possible if $a\ne \emptyset$ hence $c\ne \emptyset$. Then notice that $$  f(\pi'\iota')f = \iota \pi \pi'\iota'\iota \pi=\iota \mathrm{id}_{c}\mathrm{id}_{c}\pi=\iota \pi=f.  $$
Therefore every function $f:a\to b$ with $a\ne \emptyset$ is regular.

---

### Problem 8

Consider the category with objects $\langle X, e, t \rangle$, where $X$ is a set, $e \in X$, and $t : X \to X$, and with arrows $f : \langle X, e, t \rangle \to \langle X', e', t' \rangle$ the functions $f$ on $X$ to $X'$ with $f e = e'$ and $f t = t' f$. Prove that this category has an initial object in which $X$ is the set of natural numbers, $e = 0$, and $t$ is the successor function.

##### Solution

```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\{*\}
		\arrow[dr,"{e'}"]
		\arrow[d,"{e}"']
		& \\ 
 X
	\arrow[r,"f"']
	\arrow[d,"t"']
		& Y
			\arrow[d,"{t'}"]
		\\
X
	\arrow[r,"f"']
		& Y			

\end{tikzcd} 

\end{document}
```

From $\langle \omega,0,\sigma \rangle$, there is a unique morphism $f$ to $\langle X,e,t \rangle$. Define this map by $f(0)=e$ and $f(n+1)\coloneqq t(f(n))$ for all $n\in\omega$. This satisfies the criterion of being a morphism in the category. Moreover, if there is another morphism $g: \langle \omega,0,\sigma \rangle\to \langle X,e,t \rangle$ then necessarily $g(0)=e$ and $$  g(n+1)=g(\sigma(n))= t(g(n)).  $$
Therefore by induction we can show that $f=g$; they are defined by the same recursion. This shows that every $\langle X,e,t \rangle$ in the category has a unique map from $\langle \omega,0,\sigma \rangle$, making it the initial object in the category.

---

### Problem 9

If the functor $T : C \to B$ is faithful and $T f$ is monic, prove $f$ monic.

##### Solution

Suppose $\alpha_{1},\alpha_{2}: x\to a$ and $f: a\to b$ are morphisms in $C$, such that $\alpha_{1}\ne \alpha_{2}$. Since $T$ is faithful, we know $T\alpha_{1}\ne T\alpha_{2}$. Since $Tf$ is monic, we know that $$  (Tf)\circ (T\alpha_{1}) = T(f\alpha_{1})\ne T(f\alpha_{2})=(Tf)\circ (T\alpha_{2}).  $$
Therefore $f\alpha_{1}\ne f\alpha_{2}$ holds as well, so $f$ is monic.

---
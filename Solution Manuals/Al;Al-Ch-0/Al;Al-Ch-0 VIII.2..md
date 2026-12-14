---
aliases:
  - Section 2
---
### Problem 1

Let $M, N$ be $R$-modules, and assume that $N$ is cyclic. Prove that every element of $M\otimes_{R}N$ may be written as a pure tensor.

##### Solution

---

### Problem 2

Prove 'by hand' (that is, without appealing to the right-exactness of tensor) that $\mathbb{Z}/n\mathbb{Z}\otimes_{\mathbb{Z}}\mathbb{Z}/m\mathbb{Z}\cong 0$ if $m, n$ are relatively prime integers.

##### Solution

---

### Problem 3

Prove that $R[x_{1},...,x_{n}]\otimes_{R}R[y_{1},...,y_{m}]\cong R[x_{1},...,x_{n},y_{1},...,y_{m}].$

##### Solution

---

### Problem 4

Let $S, T$ be commutative $R$-algebras. Verify the following:
• The tensor product $S\otimes_{R}T$ has an operation of multiplication, defined on pure tensors by $(s_{1}\otimes t_{1})\cdot(s_{2}\otimes t_{2}):=s_{1}s_{2}\otimes t_{1}t_{2}$ and making it into a commutative $R$-algebra.
• With respect to this structure, there are $R$-algebra homomorphisms $i_{S}:S\rightarrow S\otimes T$, resp., $i_{T}:T\rightarrow S\otimes T$, defined by $i_{S}(s):=s\otimes 1, i_{T}(t):=1\otimes t$.
• The $R$-algebra $S\otimes_{R}T$, with these two structure homomorphisms, is a coproduct of $S$ and $T$ in the category of commutative $R$-algebras: if $U$ is a commutative $R$-algebra and $f_{S}:S\rightarrow U$, $f_{T}:T\rightarrow U$ are $R$-algebra homomorphisms, then there exists a unique $R$-algebra homomorphism $f_{S}\otimes f_{T}$ making the following diagram commute:
$$f_{S}: S \rightarrow U, \quad i_{S}: S \rightarrow S \otimes_{R} T$$
$$f_{T}: T \rightarrow U, \quad i_{T}: T \rightarrow S \otimes_{R} T$$
In particular, if $S$ and $T$ are simply commutative rings, then $S\otimes_{\mathbb{Z}}T$ is a coproduct of $S$ and $T$ in the category of commutative rings. This settles an issue left open at the end of §III.2.4.

##### Solution

---

### Problem 5

Let $S$ be a multiplicative subset of $R$, and let $M$ be an $R$-module. Prove that $S^{-1}M\cong M\otimes_{R}S^{-1}R$ as $R$-modules. (Use the universal property of the tensor product.)
Through this isomorphism, $M\otimes_{R}S^{-1}R$ inherits an $S^{-1}R$-module structure.

##### Solution

---

### Problem 6

Let $S$ be a multiplicative subset of $R$, and let $M$ be an $R$-module.
• Let $N$ be an $S^{-1}R$-module. Prove that $(S^{-1}M)\otimes_{S^{-1}R}N\cong M\otimes_{R}N$.
• Let $A$ be an $R$-module. Prove that $(S^{-1}A)\otimes_{R}M\cong S^{-1}(A\otimes_{R}M)$.
(Both can be done 'by hand', by analyzing the construction in Lemma 2.3. For example, there is a homomorphism $M\otimes_{R}N\rightarrow(S^{-1}M)\otimes_{S^{-1}R}N$ which is surjective because, with evident notation, $\frac{m}{s}\otimes n=m\otimes\frac{n}{s}$ in $(S^{-1}M)\otimes_{S^{-1}R}N$; checking that it is injective amounts to easy manipulation of the relations defining the two tensor products. Both isomorphisms will be easy consequences of the associativity of tensor products; cf. Exercise 3.4.)

##### Solution

---

### Problem 7

Changing the base ring in a tensor may or may not make a difference:
• Prove $\mathbb{Q}\otimes_{\mathbb{Z}}\mathbb{Q}\cong\mathbb{Q}\otimes_{\mathbb{Q}}\mathbb{Q}.$
• Prove that $\mathbb{C}\otimes_{\mathbb{R}}\mathbb{C}\cong\mathbb{C}\otimes_{\mathbb{C}}\mathbb{C}.$

##### Solution

---

### Problem 8

Let $R$ be an integral domain, with field of fractions $K$, and let $M$ be a finitely generated $R$-module. The tensor product $V:=M\otimes_{R}K$ is a $K$-vector space. Prove that $\dim_{K}V$ equals the rank of $M$ as an $R$-module, in the sense of Definition VI.5.5.

##### Solution

---

### Problem 9

Let $G$ be a finitely generated abelian group of rank $r$. Prove that $G\otimes_{\mathbb{Z}}\mathbb{Q}\cong\mathbb{Q}^{r}.$ Prove that for infinitely many primes $p$, $G\otimes_{\mathbb{Z}}(\mathbb{Z}/p\mathbb{Z})\cong(\mathbb{Z}/p\mathbb{Z})^{r}$.

##### Solution

---

### Problem 10

Let $k\subseteq k(\alpha)=F$ be a finite simple field extension. Note that $F\otimes_{k}F$ has a natural ring structure; cf. Exercise 2.4.
• Prove that $\alpha$ is separable over $k$ if and only if $F\otimes_{k}F$ is reduced as a ring.
• Prove that $k\subseteq F$ is Galois if and only if $F\otimes_{k}F$ is isomorphic to $F^{[F:k]}$ as a ring.
(Use Corollary 2.8 to 'compute' the tensor. The CRT from §V.6.1 will likely be helpful.)

##### Solution

---

### Problem 11

Complete the proof of Lemma 2.4.

##### Solution

---

### Problem 12

Let $S$ be a multiplicative subset of $R$. Prove that $S^{-1}R$ is flat over $R$. (Hint: Exercises 2.5 and 1.25.)

##### Solution

---

### Problem 13

Prove that direct sums of flat modules are flat.

##### Solution

---

### Problem 14

Prove that, according to the definition given in §2.4, $Tor_{0}^{R}(M,N)$ is isomorphic to $M\otimes_{R}N$.

##### Solution

---

### Problem 15

Prove that if $r\in R$ is a non-zero-divisor and $N$ is an $R$-module, the module $Tor_{1}^{R}(R/(r),N)$ is isomorphic to the $r$-torsion of $N$, that is, the submodule of elements $n\in N$ such that $rn=0$. (This is the reason why $Tor$ is called $Tor$.)

##### Solution

---

### Problem 16

Let $I, J$ be ideals of $R$. Prove that $Tor_{1}^{R}(R/I,R/J)\cong(I\cap J)/IJ$. (For example, this $Tor_{1}^{R}$ vanishes if $I+J=R$, by Lemma V.6.2.) Prove that $Tor_{i}^{R}(R/I,R/J)$ is isomorphic to $Tor_{i-1}^{R}(I,R/J)$ for $i>1$.

##### Solution

---

### Problem 17

Let $M, N$ be modules over a PID $R$. Prove that $Tor_{i}^{R}(M,N)=0$ for $i\ge 2$. (Assume $M, N$ are finitely generated, for simplicity.)

##### Solution

---

### Problem 18

Let $R$ be an integral domain. Prove that a cyclic $R$-module is flat if and only if it is free.

##### Solution

---

### Problem 19

The following criterion is quite useful.
• Prove that an $R$-module $M$ is flat if and only if every monomorphism of $R$-modules $A\hookrightarrow B$ induces a monomorphism of $R$-modules $A\otimes_{R}M\hookrightarrow B\otimes_{R}M$.
• Prove that it suffices to verify this condition for all finitely generated modules $B$. (Hint: For once, refer back to the construction of tensor products given in Lemma 2.3. An element $\sum_{i}a_{i}\otimes m_{i}\in A\otimes_{R}M$ goes to zero in $B\otimes_{R}M$ if the corresponding element $\sum_{i}(a_{i},m_{i})$ equals a combination of the relations defining $B\otimes_{R}M$ in the free $R$-module $F^{R}(B\times M)$. This will be an identity involving only finitely many elements of $B$; hence....)
• Prove that it suffices to verify this condition when $B=R$ and $A=I$ is an ideal of $R$. (Hint: We may now assume that $B$ is finitely generated. Find submodules $B_{j}$ such that $A=B_{0}\subseteq B_{1}\subseteq\cdot\cdot\cdot\subseteq B_{r}=B,$ with each $B_{j}/B_{j-1}$ cyclic. Reduce to verifying that $A\otimes_{R}M$ injects in $B\otimes_{R}M$ when $B/A$ is cyclic, hence $\cong R/I$ for some ideal $I$. Conclude by a $Tor_{1}^{R}$ argument or—but this requires a little more stamina—by judicious use of the snake lemma.)
• Deduce that an $R$-module $M$ is flat if and only if the natural homomorphism $I\otimes_{R}M\rightarrow IM$ is an isomorphism for every ideal $I$ of $R$.
If you believe in Tor's, now you can also show that an $R$-module $M$ is flat if and only if $Tor_{1}^{R}(R/I,M)=0$ for all ideals $I$ of $R$.

##### Solution

---

### Problem 20

Let $R$ be a PID. Prove that an $R$-module $M$ is flat if and only if it is torsion-free. (If $M$ is finitely generated, the classification theorem of §VI.5.3 makes this particularly easy. Otherwise, use Exercise 2.19.)
Geometrically, this says roughly that an algebraic set fails to be 'flat' over a nonsingular curve if and only if some component of the set is contracted to a point. This phenomenon is displayed in the picture in Example 2.14.

##### Solution

---

### Problem 21

Prove that flatness is a local property: an $R$-module $M$ is flat if and only if $M_{\mathfrak{p}}$ is a flat $R_{\mathfrak{p}}$-module for all prime ideals $\mathfrak{p}$, if and only if $M_{\mathfrak{m}}$ is a flat $R_{\mathfrak{m}}$-module for all maximal ideals $\mathfrak{m}$. (Hint: Use Exercises 1.25 and 2.6. The $\Rightarrow$ direction will be straightforward. For the converse, let $A\subseteq B$ be $R$-modules, and let $K$ be the kernel of the induced homomorphism $A\otimes_{R}M\rightarrow B\otimes_{R}M$. Prove that the kernel of the localized homomorphism $A_{\mathfrak{m}}\otimes_{R_{\mathfrak{m}}}M_{\mathfrak{m}}\rightarrow B_{\mathfrak{m}}\otimes_{R_{\mathfrak{m}}}M_{\mathfrak{m}}$ is isomorphic to $K_{\mathfrak{m}}$, and use Exercise V.4.12.)

##### Solution

---

### Problem 22

Let $M, N$ be $R$-modules, and let $S$ be a multiplicative subset of $R$. Use the definition of $Tor$ given in §2.4 to show $S^{-1}Tor_{i}^{R}(M,N)\cong Tor_{i}^{S^{-1}R}(S^{-1}M,S^{-1}N)$. (Use Exercise 1.25.) Use this fact to give a leaner proof that flatness is a local property (Exercise 2.21).

##### Solution

---

### Problem 23

Let $0\longrightarrow M\longrightarrow N\longrightarrow P\longrightarrow 0$ be an exact sequence of $R$-modules, and assume that $P$ is flat.
• Prove that $M$ is flat if and only if $N$ is flat.
• Prove that for all $R$-modules $Q$, the induced sequence $0\longrightarrow M\otimes_{R}Q\longrightarrow N\otimes_{R}Q\longrightarrow P\otimes_{R}Q\longrightarrow 0$ is exact.

##### Solution

---

### Problem 24

Let $R$ be a commutative Noetherian local ring with (single) maximal ideal $\mathfrak{m}$, and let $M$ be a finitely generated flat $R$-module.
• Choose elements $m_{1},...,m_{r}\in M$ whose cosets mod $\mathfrak{m}M$ are a basis of $M/\mathfrak{m}M$ as a vector space over the field $R/\mathfrak{m}$. By Exercise VI.3.10, $M=\langle m_{1},...,m_{r}\rangle$.
• Obtain an exact sequence $0\longrightarrow N\longrightarrow R^{\oplus r}\longrightarrow M\longrightarrow 0$, where $N$ is finitely generated.
• Prove that this sequence induces an exact sequence $0\longrightarrow N/\mathfrak{m}N\longrightarrow(R/\mathfrak{m})^{\oplus r}\longrightarrow M/\mathfrak{m}M\longrightarrow 0$. (Use Exercise 2.23.)
• Deduce that $N=0$. (Nakayama.)
• Conclude that $M\cong R^{\oplus r}$ is in fact free.
Thus, a finitely generated module over a Noetherian local ring is flat if and only if it is free. Compare with Exercise VI.5.5.

##### Solution

---

### Problem 25

Let $R$ be a commutative Noetherian ring, and let $M$ be a finitely generated $R$-module. Prove that $M$ is flat $\iff$ $Tor_{1}^{R}(M,R/\mathfrak{m})=0$ for every maximal ideal $\mathfrak{m}$ of $R$. (Use Exercise 2.21, and refine the argument you used in Exercise 2.24; remember that $Tor$ localizes, by Exercise 2.22. The Noetherian hypothesis is actually unnecessary, but the proofs are harder without it.)

##### Solution

---
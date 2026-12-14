---
aliases:
  - Section 7
---
### Problem 1

Assume that the complex $\cdots\rightarrow 0\rightarrow M\rightarrow 0\rightarrow\cdots$ is exact. Prove that $M\cong 0$.

##### Solution

By exactness we see that $$  M = \operatorname{ker}(M\to 0)=\operatorname{im}(0\to M)=0.  $$

---

### Problem 2

Assume that the complex $\cdots\rightarrow 0\rightarrow M\rightarrow M^{\prime}\rightarrow 0\rightarrow\cdots$ is exact. Prove that $M\cong M^{\prime}$.

##### Solution

By exactness we see that $$  \operatorname{ker}(M\to M') = \operatorname{im}(0\to M)=0,  $$
and $$  \operatorname{im}(M\to M')=\operatorname{ker}(M'\to 0)=M'.  $$


---

### Problem 3

Assume that the complex $\cdots\rightarrow 0\rightarrow L\rightarrow M\xrightarrow{\varphi} M^{\prime}\rightarrow N\rightarrow 0\rightarrow\cdots$ is exact. Show that, up to natural identifications, $L \cong \ker\varphi$ and $N \cong \operatorname{coker} \varphi$.

##### Solution

From exactness we see that $\operatorname{im}(L\to M)\cong L\cong\operatorname{ker}(\varphi)$ and $N=\operatorname{ker}(N\to0)=\operatorname{im}(M'\to N)$. 

---

### Problem 4

Construct short exact sequences of $\mathbb{Z}$-modules $0\rightarrow\mathbb{Z}^{\oplus\mathbb{N}}\rightarrow\mathbb{Z}^{\oplus\mathbb{N}}\rightarrow\mathbb{Z}\rightarrow 0$ and $0\rightarrow\mathbb{Z}^{\oplus\mathbb{N}}\rightarrow\mathbb{Z}^{\oplus\mathbb{N}}\rightarrow\mathbb{Z}^{\oplus\mathbb{N}}\rightarrow 0$.

##### Solution

---

### Problem 5

Assume that the complex $\cdots\rightarrow L\rightarrow M\rightarrow N\rightarrow\cdots$ is exact and that $L$ and $N$ are Noetherian. Prove that $M$ is Noetherian.

##### Solution

---

### Problem 6

Prove the 'split epimorphism' part of Proposition 7.5.

##### Solution

---

### Problem 7

Let $0\rightarrow M\rightarrow N\rightarrow P\rightarrow 0$ be a short exact sequence of $R$-modules, and let $L$ be an $R$-module.
(i) Prove that there is an exact sequence
$0\rightarrow Hom_{R-Mod}(P,L)\rightarrow Hom_{R-Mod}(N,L)\rightarrow Hom_{R-Mod}(M,L).$
(ii) Redo Exercise 6.17.
(iii) Construct an example showing that the rightmost homomorphism in (i) need not be onto.
(iv) Show that if the original sequence splits, then the rightmost homomorphism in (i) is onto.

##### Solution

---

### Problem 8

Prove that every exact sequence $0\rightarrow M\rightarrow N\rightarrow F\rightarrow 0$ of $R$ modules, with $F$ free, splits.

##### Solution

---

### Problem 9

Let $0\rightarrow M\rightarrow N\rightarrow F\rightarrow 0$ be a short exact sequence of $R$-modules, with $F$ free, and let $L$ be an $R$-module. Prove that there is an exact sequence
$0\rightarrow Hom_{R-Mod}(F,L)\rightarrow Hom_{R-Mod}(N,L)\rightarrow Hom_{R-Mod}(M,L)\rightarrow 0$.

##### Solution

---

### Problem 10

In the situation of the snake lemma, assume that $\lambda$ and $\nu$ are isomorphisms. Use the snake lemma and prove that $\mu$ is an isomorphism.

##### Solution

---

### Problem 11

Let $0\rightarrow M_{1}\rightarrow N\rightarrow M_{2}\rightarrow 0$ be an exact sequence of $R$-modules. Suppose there is any $R$-module homomorphism $N\rightarrow M_{1}\oplus M_{2}$ making the diagram
$$ \begin{CD} 0 @>>> M_{1} @>>> N @>>> M_{2} @>>> 0 \\ @. @| @VVV @| @. \\ 0 @>>> M_{1} @>>> M_{1}\oplus M_{2} @>>> M_{2} @>>> 0 \end{CD} $$
commute. Prove that the sequence splits.

##### Solution

---

### Problem 12

Practice your diagram chasing skills by proving the 'four-lemma': if
$$ \begin{CD} A_{1} @>>> B_{1} @>>> C_{1} @>>> D_{1} \\ @V{\alpha}VV @V{\beta}VV @V{\gamma}VV @V{\delta}VV \\ A_{0} @>>> B_{0} @>>> C_{0} @>>> D_{0} \end{CD} $$
is a commutative diagram of $R$-modules with exact rows, $\alpha$ is an epimorphism, and $\beta, \delta$ are monomorphisms, then $\gamma$ is an isomorphism.

##### Solution

---

### Problem 13

Prove another version of the 'four-lemma' of Exercise 7.12: if
$$ \begin{CD} B_{1} @>>> C_{1} @>>> D_{1} @>>> E_{1} \\ @V{\beta}VV @V{\gamma}VV @V{\delta}VV @V{\epsilon}VV \\ B_{0} @>>> C_{0} @>>> D_{0} @>>> E_{0} \end{CD} $$
is a commutative diagram of $R$-modules with exact rows, $\beta$ and $\delta$ are epimorphisms, and $\epsilon$ is a monomorphism, then $\gamma$ is an isomorphism.

##### Solution

---

### Problem 14

Prove the 'five-lemma': if
$$ \begin{CD} A_{1} @>>> B_{1} @>>> C_{1} @>>> D_{1} @>>> E_{1} \\ @V{\alpha}VV @V{\beta}VV @V{\gamma}VV @V{\delta}VV @V{\epsilon}VV \\ A_{0} @>>> B_{0} @>>> C_{0} @>>> D_{0} @>>> E_{0} \end{CD} $$
is a commutative diagram of $R$-modules with exact rows, $\beta$ and $\delta$ are isomorphisms, $\alpha$ is an epimorphism, and $\epsilon$ is a monomorphism, then $\gamma$ is an isomorphism.

##### Solution

---

### Problem 15

Consider the following commutative diagram of $R$-modules:
$$ \begin{CD} @. 0 @. 0 @. 0 @. \\ @. @VVV @VVV @VVV @. \\ 0 @>>> L_{2} @>>> M_{2} @>>> N_{2} @>>> 0 \\ @. @VVV @V{\alpha}VV @VVV @. \\ 0 @>>> L_{1} @>>> M_{1} @>>> N_{1} @>>> 0 \\ @. @VVV @V{\beta}VV @VVV @. \\ 0 @>>> L_{0} @>>> M_{0} @>>> N_{0} @>>> 0 \\ @. @VVV @VVV @VVV @. \\ @. 0 @. 0 @. 0 @. \end{CD} $$
Assume that the three rows are exact and the two rightmost columns are exact. Prove that the left column is exact.

##### Solution

---

### Problem 16

In the same situation as in Exercise 7.15, assume that the three rows are exact and that the leftmost and rightmost columns are exact.
• Prove that $\alpha$ is a monomorphism and $\beta$ is an epimorphism.
• Is the central column necessarily exact?

##### Solution

---

### Problem 17

Generalize the previous two exercises as follows. Consider a commutative diagram of $R$-modules in which the central column is a complex and every row is exact. Prove that the left and right columns are also complexes. Prove that if any two of the columns are exact, so is the third.


##### Solution

---
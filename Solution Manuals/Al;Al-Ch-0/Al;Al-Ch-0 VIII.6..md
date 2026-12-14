---
aliases:
  - Section 6
---
### Problem 1

Prove that an $R$-module $P$ is projective if and only if every epimorphism $M\rightarrow P$ splits and $Q$ is injective if and only if every monomorphism $Q\rightarrow M$ splits.

##### Solution

---

### Problem 2

Prove that the result of Proposition 5.13 holds more generally whenever $P$ is a projective module.

##### Solution

---

### Problem 3

Prove that an $R$-linear map $A\rightarrow B$ is injective if and only if the induced map $Hom_{R}(B,Q)\rightarrow Hom_{R}(A,Q)$ is surjective for all injective modules $Q$. (Hint: $R$-Mod has enough injectives.)

##### Solution

---

### Problem 4

Let $\{P_{i}\}_{i\in I}$ be a family of $R$-modules. Prove that $\bigoplus_{i}P_{i}$ is projective if and only if each $P_{i}$ is projective.

##### Solution

---

### Problem 5

Prove that the dual of a projective module is projective. Prove that finitely generated projective modules are reflexive (that is, isomorphic to their biduals).

##### Solution

---

### Problem 6

If $f: S \rightarrow R$ is a ring homomorphism and $P$ is a projective $S$-module, then $f^{*}(P)$ is a projective $R$-module.

##### Solution

---

### Problem 7

Give a proof of the fact that projective modules are flat, using adjunction. (Hint: $R$-Mod has enough injectives, and Exercise 6.3.)

##### Solution

---

### Problem 8

Prove that Exercises 2.24 and 6.7 together imply the result of Exercise VI.5.5.

##### Solution

---

### Problem 9

Prove that vector spaces are flat, injective, and projective. (Try to do this directly, without invoking Baer's criterion.)

##### Solution

---

### Problem 10

Prove that a finitely generated module over a PID is free if and only if it is projective if and only if it is flat.

##### Solution

---

### Problem 11

Prove that a finitely generated module over a local ring is projective if and only if it is free. (You have already done this, in Exercise VI.5.5.)

##### Solution

---

### Problem 12

An $R$-module $M$ is 'locally free' if $M_{\mathfrak{p}}$ is free as an $R_{\mathfrak{p}}$-module for every prime ideal $\mathfrak{p}$ of $R$. Prove that a finitely generated module over a Noetherian ring is locally free if and only if it is projective if and only if it is flat.

##### Solution

---

### Problem 13

Prove that $\mathbb{Q}$ is flat, but not projective, as a $\mathbb{Z}$-module.

##### Solution

---

### Problem 14

Prove that a module over a PID is injective if and only if it is divisible. (Use Baer's criterion.)

##### Solution

---

### Problem 15

Prove that $Q_{1}\oplus Q_{2}$ is injective if and only if $Q_{1}, Q_{2}$ are both injective. More generally, prove that if $\{Q_{i}\}_{i\in I}$ is a family of $R$-modules, then $\prod_{i}Q_{i}$ is injective if and only if each $Q_{i}$ is injective.

##### Solution

---

### Problem 16

Prove that $\mathbb{Z}\oplus\mathbb{Q}$ is flat as a $\mathbb{Z}$-module but neither projective nor injective.

##### Solution

---

### Problem 17

Prove that $Hom_{R}(M,N)\cong Ext_{R}^{0}(M,N)$, using any of the definitions provided for $Ext_{R}^{i}(M,N)$.

##### Solution

---

### Problem 18

Prove that if $R$ is a PID, then $Ext_{R}^{i}(M,N)=0$ for all $i\ge 2$ and all $R$-modules $M, N$.

##### Solution

---

### Problem 19

Let $r$ be a non-zero-divisor in $R$, and let $M$ be an $R$-module. Compute all $Ext_{R}^{i}(R/(r),M)$.

##### Solution

---

### Problem 20

Let $I$ be an ideal of $R$. Prove that $Ext_{R}^{1}(R/I,R/I)\cong Hom_{R}(I/I^{2},R/I)$. (Cf. Exercise 5.4.)

##### Solution

---

### Problem 21

Let $M, N, E$ be $R$-modules. An extension of $M$ by $N$ is an exact sequence
$$0\longrightarrow N\longrightarrow E\longrightarrow M\longrightarrow 0.$$
Two extensions are 'isomorphic' if there is a commutative diagram
$$ \begin{CD} 0 @>>> N @>>> E @>>> M @>>> 0 \\ @. @| @VV{\sim}V @| @. \\ 0 @>>> N @>>> E' @>>> M @>>> 0 \end{CD} $$
linking them. Extensions that are isomorphic to the standard sequence $0\rightarrow N\rightarrow N\oplus M\rightarrow M\rightarrow 0$ are 'trivial'.
Every extension $\mathcal{E}$ as above determines an element $\epsilon=\epsilon(\mathcal{E})\in Ext_{R}^{1}(M,N)$ as follows. The sequence induces a long exact sequence of $Ext$, i.e.,
$$\cdot\cdot\cdot\longrightarrow Hom_{R}(E,N)\longrightarrow Hom_{R}(N,N)\xrightarrow{\delta} Ext_{R}^{1}(M,N)\longrightarrow\cdot\cdot\cdot,$$
and we let $\epsilon(\mathcal{E})$ be the image in $Ext_{R}^{1}(M,N)$ of the distinguished element $id_{N}\in Hom_{R}(N,N)$.
Prove that if $\mathcal{E}$ and $\mathcal{E}'$ are isomorphic extensions, then $\epsilon(\mathcal{E})=\epsilon(\mathcal{E}')$. Prove that if $\mathcal{E}$ is a trivial extension, then $\epsilon(\mathcal{E})=0$.

##### Solution

---

### Problem 22

Exercise 6.21 teaches us that extensions determine elements of $Ext_{R}^{1}$. We get an even sharper statement by constructing an inverse to the map $\epsilon$: for every element $\kappa\in Ext_{R}^{1}(M,N)$, we will construct an extension $e(\kappa)$ such that $\epsilon(e(\kappa))=\kappa$ and such that $e(\epsilon(\mathcal{E}))$ is isomorphic to $\mathcal{E}$.
• Let $F$ be any free module surjecting onto $M$, and let $i:K\hookrightarrow F$ be the kernel of $\pi:F\rightarrow M$. Since $F$ is free (hence projective), a piece of the long exact sequence of $Ext$ tells us that there exists a homomorphism $k:K\rightarrow N$ mapping to the element $\kappa\in Ext_{R}^{1}(M,N)$.
• We now have a monomorphism $(i,k):K\rightarrow F\oplus N$. Let $E$ be the cokernel $(F\oplus N)/K$. Prove that the epimorphism $(\pi,0):F\oplus N\rightarrow M$ factors through this cokernel, defining an epimorphism $E\rightarrow M$.
• Prove that the natural monomorphism $N\cong 0\oplus N\hookrightarrow F\oplus N$ defines a monomorphism $N\hookrightarrow E,$ identifying $N$ with the kernel of $E\rightarrow M.$
• We let $e(\kappa)$ be the extension $0\longrightarrow N\longrightarrow E\longrightarrow M\longrightarrow 0$ that we have obtained. Prove that different choices in the procedure lead to isomorphic extensions.
• Prove that $e(\epsilon(\mathcal{E}))$ is isomorphic to $\mathcal{E}$ and that $\epsilon(e(\kappa))=\kappa$.

##### Solution

---

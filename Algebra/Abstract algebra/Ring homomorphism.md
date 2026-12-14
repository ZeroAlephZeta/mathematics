---
context:
  - "[[Abstract algebra]]"
  - "[[Ring theory]]"
tags:
  - algebra
  - abstract-algebra
  - ring-theory
---

>[!definition]+ Homomorphism
> For rings $R$ and $S$, a *ring homomorphism* is a function $\varphi:R\to S$ that preserves the ring operations, i.e. for all $a,b\in R$, $\varphi(a+b) =\varphi(a) + \varphi(b)$ and $\varphi(ab) = \varphi(a) \varphi(b)$.
> 
> If both rings $R$ and $S$ are *unital* then we a homomorphism is also required to preserve mutliplicative identity, i.e. $\varphi(1_{R})=1_{S}$.

>[!proposition]- Identity and composition
> 1. Given any ring $R$, the identity map $\mathrm{id}_{R}$ is a ring homomoprhism.
> 2. Given homomorphisms $\varphi: R\to S$ and $\psi: S\to T$, the composition $\psi \circ\varphi:R\to T$ is a ring homomorphism.

>[!proof]+


---
tags:
  - foundations
  - category-theory
---
>[!theorem]+ Yoneda lemma
> Let $\mathsf{C}$ be a locally small category. For any functor $F:\mathsf{C}\to \mathsf{Set}$, and object $X\in \mathsf{C}$, the following isomorphism holds:
> $$  F(X)\cong \mathrm{Nat}(\mathrm{Hom}_{\mathsf{C}}(X,-),F).  $$

^bc232d

>[!proof]-
> We make a key observation regarding natural transformations from representable functors. Given any natural transformation $\lambda$, and for object $X\in \mathsf{C}$, note that it has component $\lambda_{X}$. Then for any object $A\in \mathsf{C}$, and map $f:X\to A$ we have the naturality condition: $\lambda_{A}\mathrm{Hom}_{\mathsf{C}}(X,f)=Ff\lambda_{X}$, both maps from $\mathrm{Hom}_{\mathsf{C}}(X,X)$. Therefore, at the input $\mathrm{id}_{X}$, we see that $$  \lambda_{A}(f)=\lambda_{A}\mathrm{Hom}_{\mathsf{C}}(X,f)(\mathrm{id}_{X})=(Ff)\lambda_{X}(\mathrm{id}_{X}).  $$
> Notice that for any $\lambda:\mathrm{Hom}_{\mathsf{C}}(X,-)\Rightarrow F$, the element $\lambda_{X}(\mathrm{id}_{X})\in FX$ is uniquely defined for each $X\in \mathsf{C}$. Define $\Phi:\mathrm{Nat}(\mathrm{Hom}_{\mathsf{C}}(X,-),F)\to F(X)$ by $\Phi(\lambda):=\lambda_{X}(\mathrm{id}_{X})$. We now show that this map is injective and surjective.
>
> *Injection.* If $\Phi(\lambda)=\Phi(\mu)$ for two natural transformations $\lambda$ and $\mu$, then by definition $\lambda_{X}(\mathrm{id}_{X})=\mu_{X}(\mathrm{id}_{X})$. Now we show that $\lambda=\mu$. Consider any object $A\in \mathsf{C}$, and any map $f\in \mathrm{Hom}_{\mathsf{C}}(X,A)$. Then notice that $$  \lambda_{A}(f)=(Ff)\lambda_{X}(\mathrm{id}_{X})=Ff(\Phi(\lambda))= Ff(\Phi(\mu))=\mu_{A}(f). $$
> This shows that $\lambda=\mu$, so $\Phi$ is injective.
>
> *Surjection.* To show that $\Phi$ is surjective, for any $x\in FX$, we have to find a natural transformation $\lambda^{x}$ such that $\Phi(\lambda)=x$. Define this natural transformation as follows:
> $$  \forall A\in \mathsf{C},\,\forall f\in \mathrm{Hom}_{\mathsf{C}}(X,A), \lambda^{x}_{A}(f):= Ff(x).  $$
> Then notice that for objects $A,B\in \mathsf{C}$ and map $\alpha:A\to B$, naturality holds: $$  (F\alpha)\lambda^{x}_{A}(f)=(F\alpha)(Ff)(x)=(F\alpha f)(x)=\lambda^{x}_{B}(\alpha f) = \lambda^{x}_{B}\mathrm{Hom}_{\mathsf{C}}(X,\alpha)(f),\, \forall f\in \mathrm{Hom}_{\mathsf{C}}(X,A).  $$
> And clearly $$  \Phi(\lambda^{x})= \lambda^{x}_{X}(\mathrm{id}_{X})= F\mathrm{id}_{X}(x)=\mathrm{id}_{FX}(x)=x.  $$
> Therefore $\Phi$ is a surjection as well. And we have the required isomorphism. <div style="text-align: right;"> Q.E.D.  </div>

>[!corollary]+ Contravariant Yoneda lemma
> One can also show with the same constructions that for any contravariant functor $G:\mathsf{C}\to \mathsf{Set}^{\mathrm{op}}$, the isomorphism is $$  F(X)\cong \mathrm{Nat}(\mathrm{Hom}_{\mathsf{C}}(-,X),F).  $$


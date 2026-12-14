---
tags:
  - foundations
  - set-theory
---
## Russell's paradox

> In a village there is only one barber who shaves everyone who don't shave themselves. Who shaves the barber?

Cosider the set of all sets that do not contain themselves: $R:=\{X|X\notin X\}$. Then $R \in R \Leftrightarrow R\notin R$. This originates from the principle of *unrestricted comprehension*.

**Resolution.** *There is no universe.* $\forall x\; \exists y\notin x$.
	Consider any set $x$. Then by *Axiom of restricted comprehension*, $\exists y:=\{z\in x| \ z\notin z\}$. If $y\in x$ then we are in the paradox, so the only conclusion (*excluded middle*) is that $y\notin x$. Hence resolution.


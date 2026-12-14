---
tags:
  - discrete-mathematics
  - graph-theory
---
>[!definition]+ Graph
> A *graph* $G$ is a tuple $(V,E,\varphi)$ where $V,E$ are sets of *vertices* and *edges* respectively and $\varphi:E\to \mathcal{P}(V)$ is a map.

>[!definition]+ Finite simple graph
> A graph $G=(V,E,\varphi)$ is called *simple* if for all $e\in E$ there are $u\ne v\in V$ such that $\varphi(e)=\{ u,v \}$, and it is called finite if $V$ is finite
> 
> A *finite simple graph* is conventionally treated as a pair $(V,E)$ such that $V$ is finite and for all $e\in E$, $e\subseteq V$ with $\lvert e \rvert=2$. An edge $\{ u,v \}$ is also denoted just $uv$.

>[!remark]- Convention
> The definition of a finite simple graph subtly removes the possibilities of there being distinct parallel edges and loops in the graph.

## flow

Graph $(V,E)$ is a set $V$ with $E$ being a collection of $2$-element subsets of $V$. Such an $E$ is uniquely identified with a symmetric relation on $V$, possibly a anti-reflexive symmetric relation if we do not allow self-loops. So any relation on $V$ which is symmetric but anti-reflexive gives a graph. On the other hand a graph also gives a symmetric anti-reflexive relation on $V$, namely, *adjacency*.


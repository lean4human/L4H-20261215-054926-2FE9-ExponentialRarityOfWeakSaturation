# Exponential rarity of weak saturation among minimally rigid graphs

## Original statement

For some $\rho>0$ depending only on $d$, for all sufficiently large $n$ this class is nonempty and the probability of reaching the complete graph by adding one edge at a time, each completing a new $K_{d+2}$, is at most $e^{-\rho n}$.

## Source or original work

Oren Dubin and Yuval Peled, arXiv 2612.01128v1, Theorem 1.6.

## Definitions and assumptions

Fix $d\ge2$. Choose a graph uniformly among labelled simple graphs on $n$ vertices with $dn-\binom{d+1}2$ edges whose rigidity matrix has rank $dn-\binom{d+1}2$ at every placement in $\mathbb R^d$ with algebraically independent coordinates over $\mathbb Q$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On the structure of minimally weakly saturated graphs for cliques

https://arxiv.org/pdf/2612.01128v1

File SHA-256: 51c21ee4707a66bd6eb135613aa00a86d2664fbfb0854def745dc75ebb2b794b

p. 4, Theorem 1.6

Theorem1.6. Fix r≥4 and set d= r−2. Let Gbe chosen uniformly from the minimally
d-rigid graphs on the labelled vertex set [n]. Then there exists a constant ρ= ρ(r) > 0
such that for all sufficiently large n,
Pr G is Kr-weakly saturated ≤e−ρn
.

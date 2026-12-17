# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Rubin–Taylor conjecture on strictness of the Property B bound for arbitrarily large list sizes

## Original statement

    Is $n(k)<2m(k)$ for arbitrarily large $k$? Equivalently, for every integer $K\ge 2$ does there exist an integer $k\ge K$ with $n(k)<2m(k)$? This makes precise the prediction that equality will not persist for large list sizes.
    
    Erdős, Rubin and Taylor proved $m(k)\le n(k)\le 2m(k)$. Thus the known Property B estimates give the bounds $c\,2^k\sqrt{k/\log k}\le n(k)\le C\,k^2 2^k$ for some positive constants $c,C$ and all sufficiently large $k$.

## Source or original work

    Paul Erdős, Arthur L. Rubin and Herbert Taylor, Choosability in Graphs, Congressus Numerantium 26 (1980), pp. 125–157. Printed p. 129 (PDF p. 5), paragraph immediately after the table of exact values and bounds for the first three list sizes, remark about equality persisting for large list sizes.

## Definitions and assumptions

    A finite simple graph $G$ is $k$-choosable if for every assignment of a set $L(v)$ of exactly $k$ colors to each vertex $v$, there exists a proper vertex coloring $c$ with $c(v)\in L(v)$ for every $v$. The lists may differ between vertices. A proper coloring satisfies $c(u)\ne c(v)$ for every edge $uv$. Let $n(k)$ be the least number of vertices of a bipartite graph that is not $k$-choosable. For $k\ge 2$, let $m(k)$ be the smallest size of a finite family of distinct $k$-element sets without Property B. A family has Property B if there exists a set that meets every member and whose complement also meets every member.

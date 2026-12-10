# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Song’s Question 2 on unbounded complete PST class size in globally periodic mixed graphs

## Original statement

    Can complete PST classes have arbitrarily large size in connected globally periodic mixed graphs?
    
    In other words, for every positive integer $k$, does there exist a connected globally periodic mixed graph and a vertex $a$ in that graph with $\lvert\mathcal{T}_H(a)\rvert\ge k$?

## Source or original work

    Xingkun Song, Perfect state transfer on mixed graphs: complete classes and transfer times, arXiv:2610.08333v1 (6 October 2026). DOI 10.48550/arXiv.2610.08333. Section 8, Question 2 (Thmquestion2), and the paragraph immediately after it (S8.p2). Section 2 defines the adjacency matrix, the complete PST class and a global period.

## Definitions and assumptions

    Let $X$ be a finite unweighted mixed graph whose underlying undirected graph is simple. Connectedness refers to that underlying graph. The Hermitian adjacency matrix $H$ has zero diagonal. An undirected edge $ab$ gives $H_{a,b}=H_{b,a}=1$, and an arc $a\to b$ gives $H_{a,b}=\mathrm{i}$ and $H_{b,a}=-\mathrm{i}$. All other entries are zero.
    
    The walk is $U_H(t)=\exp(-\mathrm{i}tH)$ for $t\in\mathbb{R}$. Perfect state transfer (PST) from $a$ to $b$ at time $t$ means $U_H(t)\mathbf{e}_a=\gamma\mathbf{e}_b$ for some $\gamma\in\mathbb{C}$ with $\lvert\gamma\rvert=1$, where $\mathbf{e}_a$ and $\mathbf{e}_b$ are standard basis vectors. Equivalently, $\lvert U_H(t)_{b,a}\rvert=1$. Using all real times, the complete PST class is
    $$
    \mathcal{T}_H(a)=\{b\in V(X):\exists t\in\mathbb{R},\ \lvert U_H(t)_{b,a}\rvert=1\}.
    $$
    
    The same graph $X$ is globally periodic if some $T>0$ and some $\omega\in\mathbb{C}$ with $\lvert\omega\rvert=1$ satisfy $U_H(T)=\omega I$ as a matrix identity on the whole vertex space.

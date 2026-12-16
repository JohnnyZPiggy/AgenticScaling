# Notation (initial convention)

| Symbol | Meaning |
|---|---|
| $N_n=\{1,\ldots,n\}$ | Agent slots at size $n$ |
| $2^{N_n}$ | All coalitions |
| $v_n:2^{N_n}\to\mathbb R$ | Normalized coalition value, $v_n(\varnothing)=0$ |
| $V(n)=v_n(N_n)$ | Value of the full system |
| $m_n(T)$ | Möbius coefficient of coalition $T$ |
| $\Delta_Tv(S)$ | Discrete derivative on disjoint $S,T$ |
| $I_v(T)$ | Shapley interaction index for nonempty $T$ |
| $A_r(n)=\sum_{|T|=r}m_n(T)$ | Total signed order-$r$ Möbius contribution |
| $\bar m_r(n)=A_r(n)/\binom nr$ | Order-$r$ mean for $1\le r\le n$ |
| $B$, $b$ | Total and per-agent resource budgets |
| $\tau,\pi$ | Task distribution and collaboration/evaluation protocol |

Use ordinary normalized games (possibly nonmonotone) unless a capacity or other monotonicity assumption is explicitly stated. These are working conventions, not claims about actual AI systems.

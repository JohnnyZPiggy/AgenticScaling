# Candidate model: agentic cooperative-game sequences

**Status:** draft for discussion, not an established scaling law.

Given agent slots $N_n=\{1,\ldots,n\}$, fix a task distribution $\tau$, protocol $\pi$, model/role assignment, performance score $Y_n(S;\omega)$, and budget convention for each coalition $S$. A candidate expected normalized value is
$$
v_n(S)=\mathbb E_\omega[Y_n(S;\omega)-Y_n(\varnothing;\omega)].
$$
Assume the expectation exists; define the empty-coalition baseline consistently. Agents can hurt performance; monotonicity is optional. Fix what is held constant when agents are removed: the role assignment, communication, tools and resource allocation rule.

## Two different game families

1. **Restriction-consistent:** $v_{n+1}(S)=v_n(S)$ for all $S\subseteq N_n$. In this case all old-coalition Möbius coefficients are unchanged, by their definition.
2. **Population-dependent:** no restriction-consistency assumption. Old agents can change behavior because of shared resources, communication, or protocol reconfiguration. The same labeled subset can have a different value at a different ambient size. Do not conflate a larger full coalition with changing the experiment itself.

Treat fixed total budget $B$ and fixed per-agent budget $b$ (total $nb$) as distinct experiments. For bounded accuracy-like scores, consider saturation or loss to an attainable limit, not an unbounded growth law. For throughput, report the time and budget normalization. A cost-adjusted value must declare its cost units.

## Exact starting identity

Define $V(n)=v_n(N_n)$ and $A_r(n)=\sum_{|T|=r}m_n(T)$. Then
$$
V(n)=\sum_{r=1}^n A_r(n)=\sum_{r=1}^n \binom nr\bar m_r(n).
$$

That is a classical regrouping, valid for every normalized finite game; it does not predict $V(n)$ without further assumptions. In particular, for fixed $r$, $\bar m_r(n)\sim c_r n^{-\beta_r}$, $c_r\ne0$, implies $A_r(n)\sim(c_r/r!)n^{r-\beta_r}$. Extending this to aggregate scaling requires control of the other orders, including tails, signs and cancellation. These assumptions need independent justification from the model, not fitting by definition alone.

## First question

See [Issue #5](https://github.com/JohnnyZPiggy/AgenticScaling/issues/5): which interpretable coalition and resource assumptions yield nontrivial bounds? Distinguish known results, elementary corollaries, candidate conjectures and genuinely new questions.

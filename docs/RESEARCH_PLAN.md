# AgenticScaling — Research Program V0.1

**Scientist-approved direction (2026-12-16): A Cooperative Game-Theoretic Approach to Scaling Agentic Systems.**

## 1. Scientific objective

Extend Michel Grabisch's cooperative-game and set-function theory to understand how coalition interactions determine the scaling of agentic systems as the number of agents increases. The goal is a narrow mathematical research program, not a universal theory of AI, a large software project, or a predetermined publication pipeline.

Micro: individual agent contributions. Meso: complementarity, redundancy and higher-order coalition interactions. Macro: aggregate scaling, growth bounds and saturation. Seek mathematical bridges between these levels.

## 2. Mathematical foundations

Start with normalized cooperative games, Möbius inversion/unanimity basis, Shapley and Banzhaf values and interaction indices, k-additivity, supermodularity and submodularity. Consult [the reading list](../literature/READING_LIST.md) and distinguish a general normalized game from a monotone capacity. Core sources include [Grabisch (2016)](https://doi.org/10.1007/978-3-319-30690-2), [Grabisch (1997)](https://doi.org/10.1016/S0165-0114(97)00168-1), [Grabisch & Roubens (1999)](https://doi.org/10.1007/s001820050125), [Grabisch, Marichal & Roubens (2000)](https://doi.org/10.1287/moor.25.2.157.12225) and [Denneberg & Grabisch (1999)](https://doi.org/10.1016/S0020-0255(99)00099-7).

Empirical anchor: [Kim et al. (2025)](https://arxiv.org/abs/2512.08296). Check variable-population, large/infinite-player, symmetric cardinality and population-monotonicity literature before claiming novelty (e.g. [Sprumont, 1990](https://www.sciencedirect.com/science/article/pii/089982569090006G) for allocation schemes, not itself a scaling theory). This is a reading agenda, not a completed literature review or a claim of originality.

## 3. Initial model

Let $N_n=\{1,\ldots,n\}$, $\mathcal G_n=(N_n,v_n)$ and $v_n:2^{N_n}\to\mathbb R$, $v_n(\varnothing)=0$. The target is the sequence $\mathfrak G=(\mathcal G_n)_{n\ge1}$ and its full coalition value $V(n)=v_n(N_n)$.

Define a candidate value $v_n(S)=\mathbb E[Y_n(S)-Y_n(\varnothing)]$ when the expectations exist. Document the task, baseline, role assignment, protocol, value units and budget convention.

- **Type I — restriction-consistent:** $v_{n+1}(S)=v_n(S)$ for all $S\subseteq N_n$. Old-coalition Möbius coefficients are unchanged. Study this clean case first.
- **Type II — population-dependent:** the restriction equality is not imposed. Old coalition values may change with ambient population, shared resources or protocol. Extend Type I only after its assumptions and implications are clear.

Compare fixed total budget $B$ to fixed per-agent budget $b$ (total $nb$) separately. Start with agent count while fixing task and budget rule. For additive throughput versus bounded accuracy/success probability, use different growth/saturation metrics. A negative dividend is not necessarily coordination cost; coefficients depend on the performance aggregation rule.

See [notation](../theory/NOTATION.md), [foundations](../theory/FOUNDATIONS.md), [model](../theory/MODEL.md) and [results ledger](../theory/RESULTS.md).

## 4. Core mathematical representation

For any normalized finite game,
$$
m_n(T)=\sum_{S\subseteq T}(-1)^{|T|-|S|}v_n(S),
\qquad V(n)=\sum_{\varnothing\ne T\subseteq N_n}m_n(T).
$$
Write
$$
A_r(n)=\sum_{|T|=r}m_n(T),\qquad
\bar m_r(n)=\frac{A_r(n)}{\binom nr},\qquad
V(n)=\sum_{r=1}^{n}\binom nr\bar m_r(n).
$$
This is a classical regrouping, not a predictive scaling law. Distinguish Möbius coefficients from averaged interaction indices, signed sums from magnitudes, and within-game properties from cross-population comparisons.

## 5. Five research questions (candidate directions, not novelty claims)

### RQ1 — Symmetric agentic scaling
If $v_n(S)=f(|S|)$ for one common cardinality function under Type I consistency, then for $|T|=r$, $m(T)=\Delta^r f(0)$. For a uniformly at-most-k-additive family,
$$
V(n)=\sum_{r=1}^{k}\binom nr m_r
$$
with $\binom nr=0$ for $r>n$. Explore conditions for monotonicity, increasing/decreasing marginal returns and saturation. The common finite-order coefficients imply a polynomial; across all $n$, a nonconstant such polynomial is unbounded in magnitude. Thus nonconstant bounded success curves require a different family (e.g. unbounded interaction order or population-dependent coefficients). This is an elementary observation, not a new theorem.

### RQ2 — Higher-order interactions
For fixed $r$ and $c_r\ne0$, if $\bar m_r(n)\sim c_r n^{-\beta_r}$, then
$$
A_r(n)\sim (c_r/r!)n^{r-\beta_r}.
$$
Seek interpretable coalition, protocol or resource assumptions that imply useful interaction bounds rather than assuming a desired macroscopic power law. Control cancellation of signed terms, growing interaction orders and tails. A dominant exponent is valid only with appropriate non-cancellation and remainder conditions.

### RQ3 — Sparse versus dense interactions
Let $M_r(n)=|\{T:|T|=r, m_n(T)\ne0\}|$. If all those magnitudes are at most $w_r(n)$,
$$
|A_r(n)|\le M_r(n)w_r(n).
$$
Pairwise interactions can be absent, $O(n)$ under bounded-degree local structure, or $O(n^2)$ in dense systems. Seek mathematically justified upper and lower scaling bounds from effective support, aggregate signed weight, order and sparsity. Upper bounds by themselves do not prove a growth rate or a lower bound.

### RQ4 — Population changes
For general population-dependent sequences, the elementary increment decomposition is
$$
\begin{aligned}
V(n+1)-V(n)={}&\sum_{T\subseteq N_{n+1}:\ n+1\in T}m_{n+1}(T)\\
&+\sum_{T\subseteq N_n}[m_{n+1}(T)-m_n(T)].
\end{aligned}
$$
First term: interactions involving the new slot; second: changes in old-coalition coefficients. The second term is zero for Type I. Explore when it is negligible, bounded, or dominant. This is descriptive, not a causal attribution without a justified protocol.

### RQ5 — Low-order approximation
For the truncation $V_k(n)=\sum_{r=1}^{\min(k,n)}A_r(n)$,
$$
|V(n)-V_k(n)|\le\sum_{r=k+1}^{n}\sum_{|T|=r}|m_n(T)|.
$$
Find assumptions under which a useful error bound holds uniformly in scale, what order is needed at a given error tolerance, and whether small-coalition information transfers to large systems. Account for cancellation and distinguish exact k-additivity from approximation.

## 6. Roadmap (P0–P3 only)

| Phase/module | Research work |
|---|---|
| P0.1 | Set functions and cooperative games |
| P0.2 | Möbius inversion and unanimity basis |
| P0.3 | Shapley, Banzhaf and interaction indices |
| P0.4 | k-additivity |
| P0.5 | Supermodularity and submodularity |
| P0.6 | Agentic scaling and growing-game literature |
| P1.1 | Agentic cooperative-game definitions |
| P1.2 | Coalition value, task, baseline and resource normalization |
| P1.3 | Restriction-consistent sequences |
| P1.4 | Population-dependent sequences |
| P1.5 | Homogeneous and heterogeneous agents |
| P2.1 | Order-wise Möbius decomposition (RQ2) |
| P2.2 | Symmetric games and finite differences (RQ1) |
| P2.3 | Uniform finite-order additivity for growing sequences (RQ1, RQ2) |
| P2.4 | Sparse versus dense interactions (RQ3) |
| P2.5 | Interaction truncation and approximation (RQ5) |
| P3.1 | Marginal scaling decomposition (RQ4) |
| P3.2 | Conditions for linear/sublinear/superlinear growth (RQ1–RQ4) |
| P3.3 | Bounded performance and saturation (RQ1, RQ5) |
| P3.4 | Growth bounds and approximation errors (RQ2–RQ5) |
| P3.5 | Consolidate proof, counterexamples, originality and limitations |

P0 → P1 → P2 → P3 is the primary logic, not a forced calendar. Architect may order closely dependent literature/proof checks inside a phase. First review the existing [P0 handoff on #3](https://github.com/JohnnyZPiggy/AgenticScaling/issues/3#issuecomment-7784913998), address selected gaps, then use [#4](https://github.com/JohnnyZPiggy/AgenticScaling/issues/4) and [#5](https://github.com/JohnnyZPiggy/AgenticScaling/issues/5). P4+ requires a new Scientist decision.

## 7. Minimal mathematical benchmark family

These are proposed analytic toy models, not measured AI experiments.

| Model | Value | Purpose |
|---|---|---|
| B1 | $V(n)=an$ | Additive independent throughput |
| B2 | $V(n)=an+b\binom n2$ | Pairwise positive synergy ($b>0$) |
| B3 | $V(n)=1-(1-p)^n$, $0<p<1$ | Independent attempts with a bounded score |
| B4 | $v(S)=\sum_{i\in S}a_i+\sum_{\{i,j\}\in E,\ \{i,j\}\subseteq S}b_{ij}$ | Local/sparse support |
| B5 | $V(n)=an-c\binom n2$, $c>0$ | Negative pairwise contribution |

For B3, independent successes aggregated by “at least one succeeds” give $v(S)=1-(1-p)^{|S|}$. Its dividend for any nonempty $T$ is $(-1)^{|T|+1}p^{|T|}$ by binomial expansion. Thus nonzero high-order Möbius terms can arise without any communication or social cooperation: the evaluation rule itself creates nonadditivity. Fixed-order truncation of this bounded curve on an unbounded population need not stay bounded. Do not equate all positive interaction coefficients with causal synergy or negative coefficients with actual coordination costs.

## 8. Acceptance criteria and integrity

| Phase | Exit |
|---|---|
| P0 | Necessary source sections actually read or marked inaccessible; definitions, assumptions and relevant classical identities reconstructed and checked. |
| P1 | Precise and internally coherent models, value/budget semantics, notation and counterexamples. |
| P2 | Rigorous interaction properties, limitations and candidate research questions; distinguish descriptive decompositions from prediction. |
| P3 | Attempt proof or counterexample of at least one nontrivial, prior-art-checked scaling question; clearly state valid implications, failures and limits. |

Claim ledger uses CLASSICAL / PROVED (author's proposed proof) / CONJECTURED / DISPROVED (with counterexample) / UNVERIFIED / OPEN. Architect adds VERIFIED only after independent checking; bounded examples alone cannot verify universal claims. Distinguish source access level and exact location, proof status, observations, and novelty. Negative results and corrections are valid scientific outputs.

## 9. Operating principles

Literature First · Theory First · Minimal Extension · Rigor First · Prior Art Before Novelty. The Scientist sets direction, the Architect coordinates and verifies, and the Mathematician solves dispatched research questions. Exactly two AI roles initially; their collaboration follows [AGENTS.md](../AGENTS.md) and [scheduled trial](SCHEDULED_TRIAL.md). No additional Engineers or automated research infrastructure are needed for this phase. The Architect integrates reviewed results into the ledger and theory notes; use the smallest necessary exact arithmetic or symbolic check as part of verification. No fixed deadline per phase or quota for PRs/theorems/papers.

## 10. Outside scope

No large software package, GPU/CUDA, RSI, fixed-point or dynamic-game extensions, mass LLM benchmarks, paid compute or preassigned publication count. Preserve the public-safe repository; no unpublished private materials or restricted PDFs. If a genuine bottleneck requires another role, tool or direction, ask the Scientist before expanding.

# Finite cooperative-game foundations

Scope: classical identities and representations, not new results. Initial algebra is independently derivable; detailed source theorem locations remain a P0 reading task. References: [reading list](../literature/READING_LIST.md).

Let $N$ be finite and $v:2^N\to\mathbb R$, $v(\varnothing)=0$.

## Möbius representation (classical)

$$
m(T)=\sum_{S\subseteq T}(-1)^{|T|-|S|}v(S), \qquad
v(S)=\sum_{T\subseteq S}m(T).
$$

Substitution in the second expression gives a coefficient of $v(R)$ equal to $\sum_{R\subseteq T\subseteq S}(-1)^{|T|-|R|}=(1-1)^{|S\setminus R|}$, hence exactly $v(S)$.

For disjoint $S,T$, define the discrete derivative
$$
\Delta_Tv(S)=\sum_{R\subseteq T}(-1)^{|T|-|R|}v(S\cup R).
$$
In particular $m(T)=\Delta_Tv(\varnothing)$; a second derivative at an arbitrary background coalition is not necessarily the same as the respective Möbius coefficient.

## Shapley interaction and k-additivity (classical)

For nonempty $T\subseteq N$ and $n=|N|$,
$$
I_v(T)=\sum_{S\subseteq N\setminus T}
\frac{|S|!(n-|S|-|T|)!}{(n-|T|+1)!}\Delta_Tv(S).
$$

Equivalently $I_v(T)=\sum_{U\supseteq T}m(U)/(|U|-|T|+1)$.
The singleton index is the Shapley value. Higher-order terms contribute to indices of lower-order subsets; summing interaction indices is not the same as summing Möbius coefficients. The Banzhaf interaction uses uniform weight $2^{-(n-|T|)}$ instead.

At-most-$k$-additivity means $m(T)=0$ for all $|T|>k$; exact $k$-additivity additionally requires a nonzero coefficient of order $k$. This representation is meaningful without assuming monotonicity, but any theorem requiring a capacity must retain its monotonicity premise.

Supermodularity corresponds to $\Delta_{\{i,j\}}v(S)\ge 0$ for every relevant pair and disjoint background $S$; submodularity reverses the inequality. These are properties across coalitions within a fixed game, not by themselves statements about a sequence of games.

## Three-agent sanity example

Take $v(S)=|S|+2\,\mathbf1_{\{1,2\}\subseteq S}-\mathbf1_{\{1,2,3\}\subseteq S}$.
The singleton dividends are 1 each, the pair $\{1,2\}$ dividend is 2, the triple dividend is −1, and all other dividends vanish. Thus $v(N)=4$; $I_v(\{1,2\})=2-1/2=3/2$, illustrating why the two representations are distinct.

## What is open

How do interaction orders and magnitudes change across populations under a well-defined resource and protocol comparison? The classical finite identities alone do not answer this.

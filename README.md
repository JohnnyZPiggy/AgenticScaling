# AgenticScaling

**A cooperative game-theoretic approach to scaling agentic systems.**

A theory-first research project inspired by Michel Grabisch's work on cooperative games, set functions, Möbius transformations, interaction indices, and k-additivity.

## Research question

How do coalition interactions determine the change in aggregate agentic-system performance as the number of agents increases?

We start with finite cooperative games and investigate the minimal extension to sequences of growing games. We distinguish classical identities, conjectures, proved results, and empirical observations. Agent count, task, protocol and resource budget must be specified before comparing systems.

## Initial research plan

| Phase | Focus | Status |
|---|---|---|
| P0 | Literature and mathematical foundations | Initial index prepared; deep reading queued |
| P1 | Coalition-value model and normalization | Draft definitions |
| P2 | Interaction representation | Classical identities indexed |
| P3 | Scaling laws and bounds | Open research question |

See [research plan](docs/RESEARCH_PLAN.md), [notation](theory/NOTATION.md), [foundations](theory/FOUNDATIONS.md), [model](theory/MODEL.md), [results ledger](theory/RESULTS.md), and [reading list](literature/READING_LIST.md).

## SAE research workflow

The project uses [SAE-Framework](https://github.com/JohnnyZPiggy/SAE-Framework) at a fixed commit. The Scientist sets the problem; the Architect coordinates and checks results; the Mathematician develops proofs and counterexamples; Engineers support literature and independent checks. See [AGENTS.md](AGENTS.md), [SAE reference](.sae/README.md), and [agent startup prompts](docs/AGENT_START.md).

- [Research charter #1](https://github.com/JohnnyZPiggy/AgenticScaling/issues/1)
- [Live coordination #2](https://github.com/JohnnyZPiggy/AgenticScaling/issues/2)
- [Literature tasks #3](https://github.com/JohnnyZPiggy/AgenticScaling/issues/3) and [#4](https://github.com/JohnnyZPiggy/AgenticScaling/issues/4)
- [First math problem #5](https://github.com/JohnnyZPiggy/AgenticScaling/issues/5)

No software package, large-scale experiments or scheduled agents are required to begin. This is a research workspace, not evidence that a new scaling theory has already been established.

## License and sources

The existing [LICENSE](LICENSE) is preserved. Original repository material is subject to that license; third-party literature remains subject to its own rights. Bibliography and accessible links are in [literature](literature/READING_LIST.md).

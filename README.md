# Shawn Skelly

**I build AI systems, and the evals that show whether they actually work.**

AI systems tend to fail quietly: a judge model whose scores nobody can reproduce, test queries that leak into the holdout, an agent that reports a task done when nothing checked it. Most of what I build is meant to catch that, with deterministic eval harnesses, holdout-gated promotion, and checks that grade the shipped product instead of the agent's own report.

[Portfolio](https://shawnskelly.com/) · [Writing](https://shawnskelly.com/blog/) · [Resume](https://shawnskelly.com/resume.pdf) · Western North Carolina

## Start here

**Case studies**

- [The reranker won every dev sweep and still didn't ship](https://shawnskelly.com/blog/the-reranker-won-every-dev-sweep-and-still-didnt-ship/): reranker configurations that looked like wins on the dev split, and the one cheaper-index result that survived the holdout.
- [The agent said done. Nothing tested done.](https://shawnskelly.com/blog/the-agent-said-done-nothing-tested-done/): unattended coding-agent runs that would have passed the usual checks, the orchestration rules they led to, and the benchmark I'm building to grade the installed product against a holdout the agent never sees.

**Projects**

| Project | Status | What it is | Links |
| --- | --- | --- | --- |
| **retrieval-eval** | Public | Retrieval eval harness built like a test framework: deterministic metrics, committed baselines that gate CI, dev/holdout splits with sign tests. An LLM audits labels but never scores. | [Source](https://github.com/spskelly/retrieval-eval) · [Page](https://shawnskelly.com/projects/retrieval-eval/) |
| **Refusal Anatomy** | Active research, results unpublished | Checkpointed, self-auditing eval harness for an interpretability study of how a small open model refuses harmful requests. | [Page](https://shawnskelly.com/projects/refusal-anatomy/) |
| **TALON** | Closed beta | Land-analysis platform for 14 western North Carolina counties: natural-language search runs as tool calls over 1m LiDAR and parcel data. FastAPI, PostGIS, Astro. | [Page](https://shawnskelly.com/projects/talon/) |
| **Docket Lens** | Public | LLM pipeline that turns public comment dockets into source-linked reports, with measured classifier bias and automated quote verification. | [Source](https://github.com/spskelly/docket-lens) |
| **Playwright E2E Guides** | Public template | End-to-end tests that double as validated user guides. | [Source](https://github.com/spskelly/playwright-e2e-guides-template) |
| **Entropy Ledger** | Public research POC | Messaging protocol checked with a TLA+ model, crash-safe SQLite and fault-injection sweeps. | [Source](https://github.com/spskelly/entropy-ledger) · [Sandbox](https://spskelly.github.io/entropy-ledger/demo.html) |

## Also here

Local models on real sensors ([Fieldstation](https://spskelly.github.io/fieldstation-site/)), interpretability visuals ([Transformer Architecture Animations](https://spskelly.github.io/transformer-architecture-animations-site/)), provenance-first investigations ([Venus Skylights](https://spskelly.github.io/venus-skylights-site/), [Well Atlas](https://spskelly.github.io/well-atlas-site/), [Drawers](https://spskelly.github.io/drawers-site/)), western North Carolina planners ([Blue Ridge Skyline](https://spskelly.github.io/dark-sky/), which reuses TALON's terrain, plus [WNC Bloom](https://spskelly.github.io/wnc-bloom/) and [Loops](https://spskelly.github.io/loops/)), and small offline browser tools ([Apex Log Parser](https://spskelly.github.io/apex-log-parser/), [Diegeist](https://spskelly.github.io/diegeist/), [SnailCalc](https://www.snailcalc.com), and viewers for [Diff](https://github.com/spskelly/diff-viewer), [CSV](https://github.com/spskelly/csv-viewer), [JSON](https://github.com/spskelly/json-viewer) and [Markdown](https://github.com/spskelly/markdown-viewer)).

## How I work

I came up through software quality and test automation, so tests come first and a model's output gets measured before I rely on it. Scoring stays deterministic wherever it can, the model doesn't make decisions it can't justify, and limitations sit next to the results they qualify.

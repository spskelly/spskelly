# Shawn Skelly

**AI engineer. I build AI systems, the evals that check them, and evidence-first software.**

I build LLM pipelines, retrieval systems, interpretability and research tooling, agent workflows, and local-ML applications, alongside the deterministic tests, formal checks, and provenance pipelines that keep them honest.

My background is enterprise quality engineering, so I write the tests first and I measure a model's output before I rely on it. I also build geospatial, scientific, and offline browser tools.

[Portfolio and case studies](https://shawnskelly.com/) · [Writing](https://shawnskelly.com/blog/) · Based in western North Carolina

## Start here

| Project | What it does | Explore |
| --- | --- | --- |
| **Transformer Architecture Animations** | 51 deterministic Three.js WebGL scenes across five series (transformer anatomy, refusal anatomy, BFF tape soup, efficient attention/memory, and modern cell/column architectures) plus a primary-source Field Guide covering 60 families, 293 mechanisms, and 9 model cards. | [Source](https://github.com/spskelly/transformer-architecture-animations-site) · [Live site](https://spskelly.github.io/transformer-architecture-animations-site/) |
| **Entropy Ledger** | Research proof-of-concept for pairwise asynchronous messaging with zero computational hardness assumptions: one-time pad, Wegman-Carter Toeplitz MAC, 40/40 TLA+/TLC checks, crash-safe SQLite, and 180 hostile-network sweeps. | [Source](https://github.com/spskelly/entropy-ledger) · [Browser sandbox](https://spskelly.github.io/entropy-ledger/demo.html) |
| **Docket Lens** | Bias-measured LLM pipeline that turns federal comment dockets into structured classifications and source-linked reports, with automated quote verification and documented limitations. | [Source](https://github.com/spskelly/docket-lens) · [Example reports](https://github.com/spskelly/docket-lens/tree/master/reports) |
| **Drawers** | Provenance-first registry of East and Southeast Asian hominin fossil evidence extracted from published literature, where every value keeps its source paper, page, quote, and origin verdict. MIT code, CC-BY-4.0 data. | [Source](https://github.com/spskelly/drawers-site) · [Live site](https://spskelly.github.io/drawers-site/) |
| **Venus Skylights** | Exploratory Magellan radar search for candidate Venus lava-tube skylights, publishing a 35-case evidence gallery, coordinate map, and explicit scientific gates that remain open. | [Source](https://github.com/spskelly/venus-skylights-site) · [Live site](https://spskelly.github.io/venus-skylights-site/) |
| **Fieldstation** | Automated backyard bird station running vision and audio classifiers locally, publishing a static field log and JSON detection dataset. | [Output and data](https://github.com/spskelly/fieldstation-site) · [Live site](https://spskelly.github.io/fieldstation-site/) |

## What I build

My work spans five recurring areas, all shaped by the same habit: keep deterministic logic in code, preserve provenance to primary sources, and state limitations next to results.

- **AI research, interpretability and evals.** [Transformer Architecture Animations](https://spskelly.github.io/transformer-architecture-animations-site/) pairs WebGL animations with a primary-source catalog where secondary or unverified claims are blocked by tests. [evalharness](https://shawnskelly.com/projects/evalharness/) treats retrieval evaluation like a test framework: deterministic metrics, committed baselines, CI gates, and holdout-gated promotion. Ongoing private studies include probing small transformers trained on a digital origin-of-life tape soup (featured in Series 3 of the animations), separating harm recognition from refusal decisions (Series 2), and evidence-gated self-improvement benchmarks.
- **Agent systems, LLM pipelines and retrieval.** [Docket Lens](https://github.com/spskelly/docket-lens) and [Reddit Research](https://shawnskelly.com/projects/reddit-research/) ingest raw public corpora into cited reports; [SF-Assistant](https://shawnskelly.com/projects/sf-assistant/) and [Salesforce Vector Knowledge](https://shawnskelly.com/projects/salesforce-vector-knowledge/) apply hybrid retrieval to enterprise codebases and knowledge bases. On the agent side, [Playwright E2E Guides Template](https://github.com/spskelly/playwright-e2e-guides-template) turns regression tests into validated user guides, and longer-running agent loops (including an MCP-driven city-builder runner with separate research, implementation, review, and integration roles) feed into my writing on [agent workflows and verification](https://shawnskelly.com/blog/).
- **Geospatial, sensing and scientific investigations.** [TALON](https://shawnskelly.com/projects/talon/) is a 14-county western North Carolina LiDAR, parcel, and terrain platform with tool-calling natural-language search. That terrain foundation powers [Blue Ridge Skyline](https://spskelly.github.io/dark-sky/) ([source](https://github.com/spskelly/dark-sky)) and my [GOES-19 ground station](https://shawnskelly.com/projects/satellite/). Recent provenance-first investigations publish curated public findings alongside explicit data limits: [Venus Skylights](https://spskelly.github.io/venus-skylights-site/), [Buncombe Well Atlas](https://spskelly.github.io/well-atlas-site/) ([source](https://github.com/spskelly/well-atlas-site)), [Drawers](https://spskelly.github.io/drawers-site/), and [WNC Bloom](https://spskelly.github.io/wnc-bloom/) ([source](https://github.com/spskelly/wnc-bloom)).
- **Verification, cryptography and engineering tooling.** [Entropy Ledger](https://github.com/spskelly/entropy-ledger) pairs a TLA+ formal model with crash-safe SQLite and fault-injection sweeps. [RepoAudit](https://shawnskelly.com/projects/repoaudit/) analyzes codebases across architecture, security, and documentation profiles; [PRISM](https://shawnskelly.com/projects/prism/) audits running web applications.
- **Offline browser tools and interactive work.** Zero-dependency or minimal-dependency tools that run locally in the browser: [Loops](https://spskelly.github.io/loops/) ([source](https://github.com/spskelly/loops)) for elevation-aware walking routes, [Diegeist](https://spskelly.github.io/diegeist/) ([source](https://github.com/spskelly/diegeist)) for a single-file procedural roguelike, [Apex Log Parser](https://spskelly.github.io/apex-log-parser/) ([source](https://github.com/spskelly/apex-log-parser)), [SnailCalc](https://www.snailcalc.com) ([source](https://github.com/spskelly/snailcalc)), and installable file-handler PWAs for [Diff](https://github.com/spskelly/diff-viewer), [CSV](https://github.com/spskelly/csv-viewer), [JSON](https://github.com/spskelly/json-viewer), and [Markdown](https://github.com/spskelly/markdown-viewer).

## Recently active

<!-- recent:start -->
- [TALON](https://shawnskelly.com/projects/talon/), active Dec 2026
- [Fieldstation](https://shawnskelly.com/projects/fieldstation/), active Nov 2026
- [Blue Ridge Skyline](https://shawnskelly.com/projects/dark-sky/), active Oct 2026
- [GOES-19 Ground Station](https://shawnskelly.com/projects/satellite/), active Oct 2026
- [PRISM](https://shawnskelly.com/projects/prism/), active Oct 2026
- [Salesforce Vector Knowledge](https://shawnskelly.com/projects/salesforce-vector-knowledge/), active Oct 2026
<!-- recent:end -->

## Engineering approach

Define acceptance criteria before implementation. Use deterministic fixtures and deterministic scoring where possible, and keep the model out of decisions it cannot justify. Keep failure evidence available for diagnosis, distinguish generated artifacts from source, and make limitations explicit.

My goal is less repeated setup and supervision, without making the resulting software harder to review or maintain.

Longer project write-ups, architecture notes, and essays are on [shawnskelly.com](https://shawnskelly.com/).

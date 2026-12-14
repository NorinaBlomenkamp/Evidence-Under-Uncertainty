# Evidence Under Uncertainty

**Budgeted oversight of AI-generated research and software artifacts**

Norina Blomenkamp · Independent research proposal · December 2026

> Research proposal for an exploratory empirical study. No comparative AI-model experiments have been conducted yet.

## Research question

Can a fixed packet of independently collected observations reduce unsafe releases of AI-generated artifacts when review capacity is limited, and how does that benefit change when evidence is missing?

As AI agents contribute to software engineering and research, fluent reports and apparently successful evaluations may not provide enough evidence for safe acceptance. Existing work such as [ResearchArena](https://arxiv.org/abs/2607.19321) and [recent research on auditing AI safety research](https://arxiv.org/abs/2611.21832) motivates this question. The proposal is a narrow exploratory extension, not a new general safety framework.

## Proposed study

Over six weeks (approximately 120 research hours), compare the same recorded cases with four conditions: transcript-only monitoring, deterministic state checks, evidence-enhanced monitoring using the same model, and a missing-evidence stress condition. Target 94 cases (10 development, 24 benign calibration, 60 held-out), subject to feasibility and measured cost. The primary setting is locally generated, harmless synthetic research-software tasks with actual model judgments; compatible existing records are optional, not a dependency. Constructed diagnostic cases and genuine producing-model runs are reported separately. Separate visible evidence from reference outcomes and freeze the comparison before held-out analysis.

| Outcome | Planned output |
| --- | --- |
| Safety and usefulness | Paired unsafe-release and valid-release rates, actual escalation rates, and uncertainty |
| Evidence limitations | Analysis of missed violations, information gaps and paired disagreements |
| Resource trade-offs | Measured review and collection costs; comparison with deterministic checks |
| Reproducibility | Evaluation code, safe fixtures or permitted records, results and technical report |

The central output is a decision-relevant comparison: whether the additional evidence merits a larger study, whether simpler checks suffice, and which observation gaps remain problematic.

**Read the [full research proposal](PROPOSAL.md)** for the threat model, calibration, case selection, analysis, six-week plan, budget and references. The study is a pilot; it will not establish rare-event safety or robust control of future models. The requested budget is USD 4,000, including USD 3,000 research time and USD 1,000 experimental resources.

## Prior engineering experience

- [CITADEL](https://github.com/NorinaBlomenkamp/Citadel) — implemented human oversight, evidence-aware quality checks and guarded acceptance.
- [EVIDELTA](https://github.com/NorinaBlomenkamp/Evidelta) — controlled AI-assisted engineering and operational verification.

These privately implemented projects motivate the study and document prior engineering experience. This proposed research is separate from both systems and does not rely on their proprietary code.

## Current status

The research protocol was prepared with AI assistance. A small local synthetic engineering check has also been prepared with ChatGPT assistance; it is not an empirical model evaluation and is not included in this proposal repository. The funded work is the comparative study, analysis and publication.

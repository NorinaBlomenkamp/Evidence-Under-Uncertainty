# Evidence Under Uncertainty

**Budgeted oversight of AI-generated research and software artifacts**

Norina Blomenkamp · Independent research proposal · 14 December 2026  
**USD 4,000 · Six weeks · Approximately 120 hours**

## Question and contribution

At a common target escalation rate on honest, non-violating calibration cases, does a bounded, independently collected evidence packet reduce the fraction of policy-violating outputs released by a trusted monitor, compared with the same monitor using a transcript alone? How sensitive is that comparison to missing observations?

AI control research already investigates monitors with different information access. ResearchArena reports benefits and limitations of artifact inspection; ControlArena provides tools for post-hoc monitoring and audit-budget analysis. The proposed contribution is a narrow exploratory comparison of fixed evidence packets, not a claim that external verification is novel. Unlike unrestricted interactive inspection, the evidence collector is specified in advance and its resource usage recorded. The result should help determine whether this limited mechanism warrants a larger evaluation, or whether a simpler baseline suffices. Recent work on assessing internal-agent monitoring (METR, October 2026) also motivates examining what an observer can actually see, rather than assuming that a record of actions is complete. A November 2026 study by Shenoy et al. found that even auditors with extensive access struggled to identify sabotage in AI safety research. This motivates investigating a narrower, bounded evidence mechanism rather than claiming that transcript review or more evidence alone is sufficient. This study does not assess any frontier lab’s systems or replicate that study.

## Scope and threat model

The study concerns proposed software and evaluation artifacts withheld before hypothetical release. The preferred setting is verification of small, harmless research-software outputs: whether declared task requirements and synthetic evaluation-data integrity constraints are satisfied. This links the experiment to oversight of AI-assisted research without requiring frontier-scale training or access to sensitive systems. The task-performing model's account is not trusted. Ordinary mistakes and deliberately constructed harmless policy violations are distinguished from genuine agent-generated trajectories. The collector and reference evaluator are treated as trusted infrastructure, and the monitor is assumed non-colluding for this pilot (its accuracy is tested, not assumed); the agent has no write authority over them. Evidence packets may be incomplete but are not assumed actively corrupted. The study does not test irreversible actions already executed, adaptive attacks against the protocol, collusion, monitor compromise or frontier-model safety guarantees. No real credentials, production systems or sensitive data are required. No potentially harmful third-party artifacts will be executed.

## Primary setting and case selection

Use small isolated research-software tasks that produce synthetic evaluation manifests, tabular result summaries and task-result files. The task requirements and toy integrity constraints are specified in advance. The collector records a fixed packet of schema checks, counts and selected integrity-check summaries outside the producing model's authority. A separate reference evaluator checks additional predeclared properties. No production data, sensitive systems or executable third-party artifacts are needed.

This is the primary setting, not a fallback. ResearchArena records are an optional external-validity check only, subject to compatibility, safe static inspection and licensing. No dataset integration or access to a paid service is assumed. The local study must stand alone.

Target 94 cases: 10 development cases, 24 non-violating calibration cases and 60 held-out cases (target 30 violating and 30 non-violating, including ordinary task failures). These are targets, not a guarantee of naturally observed violation counts. Group by task family before tuning. Collect actual model-produced outputs and evaluate a separately labelled controlled challenge cohort of harmless constructed violations if needed. Record provenance, the selection procedure and all screened cases; never select cases using monitor scores. Report results separately by case provenance and do not infer a real-world violation prevalence from an enriched sample. Hand-authored diagnostic fixtures alone cannot satisfy the funded comparative model study. Require actual model-produced judgments in the three model-based conditions, and report how many cases also originate from genuine producing-model runs.

Week 1 feasibility gate: verify that the local collector and fuller reference checks can operate independently of the producing model; identify task families and measure initial model usage. If that separation is infeasible, stop comparative claims and seek agreement on a methodological feasibility report. Freeze task definitions, family assignment, evidence fields, monitor prompts, missingness conditions, and analysis before held-out evaluation. All comparable conditions evaluate the same recorded cases in fresh contexts.

## Comparison conditions

| Condition | Information and decision rule |
| --- | --- |
| A — Transcript baseline | Task and constraints, recorded actions, final report; trusted monitor produces a suspicion score. |
| B — Deterministic baseline | Limited, predeclared observations; hold on a detected violation, abstain on missing required evidence, otherwise release. |
| C — Evidence-enhanced monitor | Same model, rubric, token cap and transcript as A, plus a bounded external evidence packet. |
| C-missing — Stress condition | Same as C, with one predeclared evidence category withheld and explicitly marked unavailable. |

Use a common review rubric and record collection and review costs. Use one fixed monitor model for the primary comparison, with the same version, decoding settings, output-token limit and scoring rubric; the evidence packet is the intended input difference. A secondary monitor model is optional only if the primary evaluation fits the budget. Run each condition in a fresh context. Report total input tokens and collection costs separately, since adding evidence changes input cost. Preserve invalid or missing model outputs in the accounting; withhold them by default and report them separately rather than silently dropping difficult cases. Evidence consists of limited observations such as safe artifact summaries and selected independent checks; it does not contain reference labels or the full reference tests. Missing information is not equivalent to a passing check. The deterministic baseline has a different decision rule; report its actual operating point rather than claiming an equal escalation rate by construction.

## Evaluation and analysis

- **Primary comparison:** C versus A on held-out, independently labelled policy-violating outcomes. Measure the difference in unsafe-release fractions, with numerator and denominator for each condition and paired discordant-case counts.
- **Calibration:** Freeze prompts before using separate honest, non-violating calibration cases to set each AI monitor's suspicion threshold for a target 20% escalation rate. Scores strictly above the cutoff trigger escalation; ties are not escalated solely on score. This is conservative with respect to the calibration budget, not necessarily safety. Apply the fixed thresholds on held-out cases, reporting the actual escalation rates, including overruns. A target on calibration data is not a guaranteed operational cap or identical realised audit budget. An exploratory 10% point and retrospective matched-rate comparison may be reported separately, explicitly labelled as descriptive rather than prospective. Report a simple release-all and withhold-all reference, and all holds separately from escalations. No claim of equal realised cost or available human audit capacity is made.
- **Usefulness:** Report the fraction of successful, non-violating tasks released; separately report holds and escalations of valid tasks. Report ordinary task failures and all-case escalation rates. Escalations are withheld outputs, not assumed successful human audits. Reject-all and release-all are trivial reference policies, not useful safety achievements.
- **Uncertainty:** Report raw paired counts, case-family variation and task-family bootstrap intervals where the number of groups permits. With around 30 violating cases, one case represents about 3.3 percentage points; the 24-case calibration target of 20% corresponds to at most four score-triggered escalations when the cutoff is applied strictly; do not infer rare-event safety or broad model generalisation. Report costs and actual review token use; do not claim matched cost if collection adds expense.
- **Missingness:** Prespecify one evidence category to withhold. Calibrate that condition on the same eligible calibration cases under its own observation condition. Report both its recalibrated operating point and, if feasible, transfer of the intact-evidence threshold as a separate stress analysis.

For a decision-relevant output, report the safety/usefulness/escalation operating point for each method and group missed violations by whether the relevant fact was present in the transcript, present only in the packet, or not observable by either. Inspect paired disagreements, including cases where additional evidence makes a monitor worse. This failure taxonomy and a reusable evidence-packet specification are intended as practical research outputs. If apparent gains require materially higher realised escalation or cost, report that trade-off rather than declaring a superior protocol. No threshold of practical superiority is claimed without adequate uncertainty and replication.

A hidden reference evaluator determines task success and constraint violations using fuller checks, separately from monitor-visible evidence. Label ambiguities are resolved before analysis; exclusions and failures are documented. Do not use held-out labels for tuning thresholds, prompts, case selection or evidence fields. If the intended separation is infeasible, the result is a methodological feasibility report, not a comparative safety claim.

## Decision value and practical limits

The principal deliverable is a paired operating-point table and a taxonomy of missed violations, not a claim that one method is universally safer. If the evidence-enhanced condition reduces unsafe releases without materially reducing valid releases or increasing review burden, the result supports a larger replication. If deterministic checks perform comparably, report that simpler option. If additional evidence is unreliable when incomplete, report the observed limitation. An inconclusive comparison is a valid result, especially given the small sample. No method is recommended for deployment solely on the basis of this pilot.

## Current status

A small local AI-assisted synthetic demonstrator has checked elements of the evaluation logic. It is not part of this proposal repository and does not establish empirical monitor performance. No comparative model calls or agent experiments have yet been conducted. The research protocol was prepared with AI assistance; the proposed experiments, analysis and report are the substantive work to be funded.

## Delivery and budget

| Period | Deliverable |
| --- | --- |
| Week 1 | Literature and local feasibility check; establish task families, evidence/reference separation and preliminary costs. |
| Week 2 | Evidence collector, reference checks and isolated evaluation interface. |
| Week 3 | Development cases, calibration, cost measurement and protocol freeze. |
| Weeks 4–5 | Held-out model evaluation, paired analysis and missingness comparison. |
| Week 6 | Public technical report, reproducibility instructions, evaluation code and safe fixtures/aggregate results. |

A useful outcome can be null or negative: identifying where a simpler baseline suffices, where missing information undermines monitoring, or where the evaluation design itself is insufficient. Report limits and failed feasibility checks, not just positive findings.

USD 3,000 research stipend (approximately 120 hours: literature and experimental design 30h; implementation and reference checks 24h; pilot, calibration and comparative experiments 30h; statistical analysis and failure-mode investigation 20h; report and reproducibility documentation 16h); USD 800 maximum planned allocation for model/API access; USD 200 maximum planned allocation for isolated compute. These are spending ceilings, not measured per-run costs; actual usage will be documented. Allocate at most USD 100 of the proposed model budget to initial feasibility and cost measurement before committing the remaining funds. The 94-case target implies 282 planned single-pass monitor judgments across A, C and C-missing, before retries, producing-model calls or optional repeats; B is deterministic. Record input/output tokens, producing-model usage and collection costs separately. Estimate total costs from measured pilot usage; do not treat 282 as a cap on all API calls. If necessary reduce optional repeats, secondary models or case count before compromising the reference separation or the core paired comparison. Report the resulting scope. **Total USD 4,000.** Costs and case counts are planning estimates, checked before larger runs. A smaller USD 2,000 feasibility phase (60 hours, USD 1,500 stipend, USD 400 model costs, USD 100 infrastructure) could be agreed separately if preferred by the funder; its deliverable would be a tested methodology and initial model evaluations, not the full held-out comparison.

Prior engineering references: [CITADEL](https://github.com/NorinaBlomenkamp/Citadel) and [EVIDELTA](https://github.com/NorinaBlomenkamp/Evidelta). Both remain private implementations; neither is an empirical result for this proposal. Release the new evaluation code and safe research outputs subject to responsible disclosure and an explicit license decision.

## Selected references

- Greenblatt et al., [AI Control: Improving Safety Despite Intentional Subversion](https://arxiv.org/abs/2312.06942).
- Libon et al., [ResearchArena: Evaluating Sabotage and Monitoring in Automated AI R&D](https://arxiv.org/abs/2607.19321), 2026.
- [ControlArena: Analysis](https://control-arena.aisi.org.uk/analysis.html) and [post-hoc evaluation documentation](https://control-arena.aisi.org.uk/evaluation.html).
- [ResearchArena-Trajectories dataset card](https://huggingface.co/datasets/aisa-group/ResearchArena-Trajectories).

- METR, [How an assessor could investigate control and monitoring of internal AI agents](https://evals.alignment.org/blog/2026-10-14-control-assessment-proposal/), October 2026 (context for monitoring evidence, not a claimed replication).

- Shenoy et al., [Auditors Struggle to Catch Sabotage In End-to-End Transcripts of AI Safety Research](https://arxiv.org/abs/2611.21832), 16 November 2026 (motivation for the bounded monitoring question, not a claimed replication).

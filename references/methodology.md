# Chapter 3: Methodology

## Purpose

Explain **how each research question will be answered**, why the chosen design is appropriate, what data/materials will be used, how results will be analysed, and how validity and ethics will be upheld. The chapter should be feasible, reproducible, and aligned to the objectives.

## Components

### Research design
- Name the research design/paradigm: quantitative, qualitative, mixed-methods, experimental/benchmark, design science, case study, survey, interview, etc.
- Justify why it fits the questions: e.g. comparisons need controlled experimental or benchmark design; user recovery needs task-based user study; perceptions need interviews/survey.
- For computing projects, a design-science approach may combine artifact development with controlled evaluation. Architecture/implementation detail supports the research but does not replace the method.

### Setting, participants, data and materials
- Study site/population and sampling strategy (include inclusion/exclusion criteria, sample size rationale where relevant).
- Permissions/consent and ethics review.
- Dataset description: source, size, language/domain, public vs institutional, license, reference transcripts/annotations, ground truth creation.
- For recordings: consent, permitted-use scope, privacy/anonymisation, storage, retention.
- Selection/splitting: split by original recording/speaker before tuning to avoid leakage; keep held-out test data separate.
- Materials/hardware/software versions and constraints (CPU-only, budget, time).

### Technical method / proposed system (if the study builds an artifact)
- Draw a pipeline sketch before writing.
- For each major module/subsystem, state:
  1. **Design:** input -> processing steps -> output; data structures/algorithms/settings.
  2. **Motivation:** which problem or research question requires this module.
  3. **Technical advantage:** why this approach over alternatives; tie to measurable behavior where possible.
- Make the method reproducible: settings, models, prompts, decoding parameters, thresholds, preprocessing, execution environment.
- Keep solution detail proportionate; this is a proposal, so describe planned method rather than pretending it is already complete. Clearly separate exploratory pilot work from the planned study.

### Evaluation and analysis plan
- Define each metric/formula, direction (higher/lower is better), unit, and aggregation.
- Baselines/comparisons: strong and fair; same data, preprocessing, compute budget, and evaluation protocol.
- For prediction/recognition: error/accuracy metrics broken down where informative (substitutions, deletions, insertions, precision/recall, etc.).
- For retrieval: relevance criteria, ground truth, Recall@k, MRR, nDCG, or task time/accuracy as appropriate.
- For user studies: task protocol, measures (time, accuracy, satisfaction), analysis method.
- For qualitative data: coding approach, theme derivation, triangulation/inter-rater checks.
- Ablations/stress tests: how design choices and harder conditions will be tested.
- Repeat runs / non-determinism / statistical checks if relevant.

### Validity, limitations, risks
- Internal validity: confounds, leakage, tuning, implementation bugs, baseline fairness.
- External validity: sample/domain/setting limits; single-dataset or single-recording caution.
- Construct validity: whether metrics actually measure the intended outcome.
- Reliability/reproducibility: scripts, manifests, versions, seeds, logs.
- Risks and mitigation: data access delays, model failures, participant recruitment, compute limits.

### Ethics and permissions
- Informed consent, right to withdraw, anonymisation, data protection, storage/access, institutional approvals, recording permissions, licenses for datasets and third-party software.

## Alignment table

| RQ | Objective | Method / Activity | Data / Materials | Analysis / Metric | Expected Output |
| --- | --- | --- | --- | --- | --- |
| RQ1 | ... | ... | ... | ... | ... |

Fill every row before drafting prose. If a method has no RQ, remove or reattach it; if an RQ has no method or metric, the proposal is incomplete.

## Paragraph and chapter clarity

- Each paragraph has one message with a first-sentence topic sentence: context, gap, design, method, advantage, evaluation, or limitation.
- Terms and notation match Chapters 1-2.
- Use future tense/conditional for planned work ("will be collected", "will be compared") and label already-completed pilots as preliminary.
- Include a clear mapping from objectives to methods and from methods to deliverables.

## Checklist

- Design is justified for every RQ.
- Data are accessible, permitted, described, and adequately sized; licensing/consent stated.
- Baselines and evaluation protocol are fair and reproducible.
- Every metric is defined with unit/direction; no vague "performance will be evaluated".
- Sample/split logic prevents leakage.
- Threats to validity and mitigations are named.
- Ethics/permissions are addressed.
- Resource/compute limits from Chapter 4 are realistic for this method.
- Chapter ends with expected output/analysis per RQ, not results.
- No fabricated results or unsupported claims.

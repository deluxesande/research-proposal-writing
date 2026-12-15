# Flow, Claim-Evidence, and Adversarial Proposal Review

Adapted from `research-paper-writing` (Master-cai, MIT; derived from Prof. Peng Sida's open notes) for research proposals.

## 1. Paragraph clarity and flow

One paragraph carries one message. Put the message in the first sentence.

Check as an external reader:

1. Does the paragraph have one explicit message?
2. Does the first sentence state what the paragraph will do?
3. Are all key nouns/terms readable without hidden context, and defined before reuse?
4. Does each sentence connect to the previous with a clear relation: cause, contrast, consequence, refinement, example?
5. Does the paragraph advance the chapter's argument toward the research gap/question/method?

Useful section headers/transition phrases during drafting: because, however, therefore, for example, in contrast, as a result. Keep terminology stable across chapters.

Prose style is part of flow. Run the revision pass in `references/prose-style.md` on every drafted section before review.

## 2. Reverse outlining

For each section:

1. Write the section's thesis/central claim (or its role in the proposal).
2. Write each paragraph's topic sentence.
3. List the evidence/explanation points under each paragraph.
4. Check mapping: topic sentence -> section thesis; evidence -> topic sentence.
5. Revise or remove any paragraph that cannot be mapped cleanly.

If reverse outlining is hard, the paragraph or section topic sentence is unclear.

## 3. Claim-evidence map

List every major claim about the problem, gap, feasibility, expected benefit, or pilot result:

| Claim | Evidence (citation / data / pilot / artifact) | Status | Fix |
| --- | --- | --- | --- |
| ... | ... | supported / needs citation / needs evidence / overclaim | ... |

Hard rule: unsupported claims are weakened, removed, or marked as an explicit planned question/contribution. Never present a single small pilot as general proof. State sample, conditions, and limits.

## 4. Adversarial proposal review (reviewer/panel mindset)

Read the proposal as a skeptical panel member. Score each item `pass`, `needs revision`, or `needs evidence`.

### A. Contribution and significance
1. What new knowledge/evidence does this study add beyond building an app?
2. Is the problem meaningful and specific, not trivial or generic?
3. Is the contribution clear, non-obvious, and verifiable?
4. Is the gap supported by literature/evidence rather than assertion?

### B. Writing clarity and structure
1. Can a knowledgeable reader restate the problem, question, method, and contribution after one reading?
2. Are terms/notation consistent across chapters?
3. Does each paragraph carry one message with a clear topic sentence?
4. Does every chapter serve the research question(s)?
5. Is the proposal in research genre rather than a product/feature pitch?

### C. Methodological strength
1. Does the design fit the research questions?
2. Are baselines/controls/participants/data adequate and fair?
3. Are metrics standard, defined, and appropriate for the outcome?
4. Is the study reproducible (settings, data split, protocol, versions)?
5. Are assumptions realistic and limitations/threats addressed?

### D. Evaluation completeness
1. Does every RQ/objective have a method, data source, metric/analysis, and expected output?
2. Are ablations/stress tests or qualitative checks included where needed?
3. Are the planned data accessible/permitted and adequately sized?
4. Are ethics/consent/privacy/licensing addressed?
5. Would the results let the student answer each RQ honestly, including negative/mixed findings?

### E. Scope, resources, and feasibility
1. Is the scope bounded, with clear out-of-scope/future work?
2. Does the budget support the methods realistically without invented costs?
3. Does the timeline include lead times, reviews, and buffer for the full study?
4. Are risks and fallbacks stated?
5. Do artifacts, deliverables, and assessment expectations fit the programme?

## 5. Issue output format

Return:

1. **Verdict:** ready / revise before submission / not yet a research proposal.
2. **Issues:** ranked `critical`, `major`, `minor`, each with location, failure criterion, and concrete fix.
3. **Claim-evidence map** for major claims if the draft contains claims.
4. **Required evidence/decisions list** rather than inventing missing facts.
5. **Self-review checklist:** clarity, flow, plain prose style, terminology consistency, RQ alignment, unsupported claims, missing evidence.

Also run `references/critique-checklist.md` on every review. It holds the per-chapter checks (Chapters 1 to 7 and cross-chapter consistency).

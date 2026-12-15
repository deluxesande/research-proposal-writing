# Review method

Adapted in part from `research-paper-writing` (Master-cai, MIT; derived from Prof. Peng Sida's open notes). See the README credits.

## 1. Flow and clarity
Each paragraph has one message in its first sentence, defined terms, and a clear relation between sentences. Run the revision pass in `references/prose-style.md` before review.

## 2. Reverse outline
For each section write its thesis and each paragraph's topic sentence, list the evidence under each, and check the mapping. Remove or revise any paragraph that does not map.

## 3. Claim-evidence map

| Claim | Evidence (citation, data, artefact) | Status | Fix |
| --- | --- | --- | --- |
| ... | ... | supported / needs citation / needs evidence / overclaim | ... |

Unsupported claims are weakened, removed or turned into a planned objective. A single small pilot is never general proof. State sample, conditions and limits.

## 4. Panel review (project mode)
Read as a skeptical panel member. Score each `pass`, `needs revision` or `needs evidence`.

- **Fit and contribution:** Is this a project proposal with a buildable, scoped system and a built-in evaluation, not a feature pitch and not a research paper? Does every objective trace to the problem?
- **Build ownership:** Does an objective own the whole build, including app, backend and integration, with an observable pass condition?
- **Methods:** Does each objective have a method, data, measure and scorer? Are targets set with a basis? Is every tool the build uses justified?
- **Claims versus the stack:** Compare claims about hosting, offline use, hardware and cost with what the code actually does.
- **Feasibility:** Is the workload realistic? Budget without invented costs? Timeline with lead times, reviews and buffer? Risks and fallbacks?
- **Evaluation completeness:** Could the results answer each objective honestly, including mixed findings? Are permissions, consent and privacy covered?

Research mode adds contribution to knowledge, baselines and controls, statistical validity and ablations.

## 5. Output format
1. **Verdict:** ready, revise before submission, or not yet a proposal.
2. **Issues:** critical, major, minor, each with location, why it fails, and a concrete fix.
3. **Claim-evidence map** for the main claims.
4. **Required evidence and decisions**, never invented facts.
5. **Self-review:** clarity, flow, prose style, terminology, alignment, unsupported claims.

Always run `references/critique-checklist.md`.

## 6. External reviewers
Treat reviewer comments as hypotheses and check each against the current file before acting.

- Check which version they read. Reviewers often read an older draft, so a "missing" section may already exist.
- Verify claims about truncated URLs, missing text or dates against the PDF link annotations and `pdftotext -layout`. Hyphens lost at line breaks are artefacts.
- Reject advice that conflicts with the mode (research-gap framing, "no system does X" claims) or the Chapter 1 boundary.
- Reject fabricated-verification caveats ("checked from memory") when you did verify, and say what you did read.
- Sort the comments into valid (fix), partly valid (fix the valid part), stale or wrong, and needs-the-student. Report that sort before editing, and wait if the user said not to edit yet.
- Apply valid APA and formatting corrections everywhere they occur, not only where the reviewer pointed.

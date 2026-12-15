# One-Page Research Proposal Scope

## Goal

Settle **what the study will investigate, how it will be evaluated, and what it will contribute** before drafting chapters. The output is a one-page decision brief, not chapter prose.

Use a grilling/design-tree approach when the scope is unclear: identify open decisions, ask the current frontier of questions in rounds with a recommended answer for each, look up environment facts yourself, and wait for the user's decisions before acting.

## Required one-page sections

1. **Working title** - specific enough to name the problem, context, and approach; avoid vague topic labels.
2. **Problem and gap** - who is affected, what currently fails, where it happens, why it matters; include evidence or mark `[needs evidence]`.
3. **Central research question** - one answerable question. Add 2-4 sub-questions if needed.
4. **Proposed methods and evaluation** - for each research question: design/approach, data or materials, baseline/comparison, evaluation metric or analysis, expected output.
5. **Feasibility evidence** - existing pilot results, implemented artifacts, accessible datasets, skills, permissions. State limits of any pilot evidence.
6. **Expected contributions and deliverables** - what new knowledge/evidence the study adds and what artifact/document will be produced.
7. **Scope boundaries** - what is explicitly out of scope or left to future work.
8. **Milestones** - a lightweight schedule of main activities, review points, and final submission.

## Research question and objective test

A strong research question is:

- **Answerable** with available time, data, and methods
- **Focused** on a specific problem or comparison, not "does the system work?"
- **Measurable/analysable**: names outcome variables or qualitative evidence
- **Relevant** to the stated problem and literature gap
- **Feasible** under course constraints, permissions, and CPU/budget limits

Good shapes: "How accurately/efficiently does X recover/classify/detect Y under condition Z?", "To what extent does method A improve metric M over baseline B on dataset D?", "What trade-offs arise when X is used for Y in context Z?"

Weak shapes to rewrite: "To implement modules A and B", "To build an app for students", "To study the system", "To improve performance" (no metric or baseline).

Objectives should map one-to-one to questions. Use verbs such as determine, establish, evaluate, compare, design-and-evaluate. If an objective names "implement", add the evaluation criterion and the question it serves.

Keep the forms distinct: a research question is a **question** ("How accurately does X recover Y under condition Z?"); an objective is a **statement of action** ("To evaluate X against baseline B on dataset D using metric M."). Do not label a "To compare..." sentence as RQ1.

## Alignment table

Fill this before drafting:

| RQ | Objective | Method / Activity | Data / Materials | Evaluation Metric / Analysis | Expected Output |
| --- | --- | --- | --- | --- | --- |
| RQ1 | ... | ... | ... | ... | ... |

No row may be empty. No orphan method, metric, or resource.

## One-page brief template

```markdown
# <Working title>

**Problem and gap:** ...

**Central research question:** ...

**Sub-questions / objectives:**
- RQ1: ... -> To ... 
- RQ2: ... -> To ...

**Methods and evaluation:**
- RQ1: <design> using <data/materials>; evaluate with <metric/analysis>.
- RQ2: ...

**Feasibility evidence:** ... (cite evidence; note sample limits)

**Expected contributions and deliverables:** ...

**Scope boundaries:** ...

**Milestones:** ...

**Open decisions:** ...
```

## Checklist

- Fits on one page.
- Problem is stated before the solution.
- Every research question has method, data, evaluation, and output.
- Objectives are research/evaluation actions, not feature promises.
- Existing pilot evidence is labeled as preliminary with its conditions.
- Scope boundaries are explicit.
- No invented citations, costs, dates, or results.
- Open decisions are listed rather than silently assumed.

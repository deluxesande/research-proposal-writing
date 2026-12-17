---
name: research-proposal-writing
description: Use when planning, outlining, drafting, reviewing or building PDFs for a university project proposal (build a system, product or service) or a research proposal, especially Chuka University ACSC 483 / COSC 482 chapters 1 to 7, objectives, literature review, methodology, budget, time plan, APA, supervisor or panel review, or when assessing an external reviewer's comments on a chapter. NOT FOR final results-only sections.
---

# Research Proposal Writing

## Mode first

Decide the genre before writing anything.

- **Project mode (default for Chuka ACSC 483 / COSC 482).** The aim is a working system, product or service with a built-in evaluation. Examiners judge mainly whether the student can design and build it. Read `references/project-mode.md`.
- **Research mode** only when the student or supervisor says the work is a research proposal. Read `references/research-mode.md`.

The Chuka guideline is the template: same headings and numbering, additions only on top (`references/chuka-guideline.md`). A supervisor or department template overrides everything here.

## Workflow routing

Load only what the task needs.

| Task | Read |
| --- | --- |
| One-page scope, objectives, workload check | `references/scoping.md` |
| Chapter 1 Introduction | `references/chapter-1-introduction.md` |
| Chapter 2 Literature Review, source verification | `references/chapter-2-literature-review.md` |
| Chapter 3 Methodology | `references/chapter-3-methodology.md` |
| Chapter 4 Budget and Chapter 5 Time Plan | `references/chapters-4-5-budget-time.md` |
| Chapter 6 Investigation and Chapter 7 Design | `references/chapters-6-7.md` |
| What belongs in which chapter, carryover notes | `references/chapter-boundaries.md` |
| Review of any chapter, or of an external reviewer's comments | `references/critique-checklist.md` and `references/review.md` |
| Plain prose, ASCII, PDF-safe layout | `references/prose-style.md` |
| Word or PDF output, cover page, merging chapters | `references/pdf-output.md` |

## Core rules

1. **One problem.** The proposal justifies and makes executable one problem. Every objective, method, data source, measure, resource and timeline item traces back to it. No orphan objectives, methods or measures.
2. **Chapter map.** Chapter 1 Introduction; 2 Literature Review; 3 Methodology; 4 Resources Required / Budget; 5 Time Plan; References; Appendices. Chapter 6 covers investigation and requirements. Chapter 7 covers system design. Both belong to Phase 1. For a standalone chapter, an explicitly extended submission, or a review of supplied chapters, cover the requested chapters using `references/chapters-6-7.md`. Respect a deferred chapter.
3. **Scope before prose.** Settle the one-page scope first. Label any provisional draft.
4. **Objectives are actions with acceptance criteria.** Project mode: design, develop, integrate, evaluate, each "judged by" something observable. No objective presupposes a result ("improves", "solves"). The Aim's "build" verb needs an objective that owns the whole build, including app, backend and integration.
5. **Evidence over assertion.** Every problem, gap or feasibility claim needs a citation or project evidence, or a hedge ("may"). Never invent citations, results, costs, dates, datasets or approvals. Mark gaps `[needs citation]`, `[needs evidence]` or `[verify]`.
6. **A repo is background, not content.** Read its stack to check claims (what is hosted, what is local, which tools are used), but do not report its pilots, benchmark numbers, failures or work in progress. Propose the solution and the study that will test it; state targets as plans.
7. **Plain prose.** Follow `references/prose-style.md` for every section and every file you build.
8. **Verify before citing.** Follow the routine in `references/chapter-2-literature-review.md`. Report any citation you could not verify.
9. **Respect the stop instruction.** If the user says "do not edit yet", review and report only. Answer questions about validity before changing files. When a decision is theirs (supervisor name, local versus hosted, scale of the evaluation), ask and do not guess.

## Output contract

**Scope request:** a one-page brief from `references/scoping.md`, ending with open decisions.

**Draft or revise a chapter:** return (1) a compact outline, (2) the prose, with paragraph roles in a separate working note and never inside the prose, (3) a claim-evidence map (`Claim | Evidence | Status | Fix`), (4) a short self-review against `references/critique-checklist.md`.

**Review:** verdict; issues ranked critical, major, minor, each with location, why it fails, and a concrete fix; then the evidence and decisions still needed. Separate valid findings from findings that are stale, wrong or conflict with the mode (see `references/review.md`, external reviewers).

## Gotchas

- Do not turn every repo feature into an objective.
- Do not write the literature review as an annotated list of sources.
- Do not promise inaccessible data, unavailable participants or unowned software.
- The Time Plan says "Gantt chart and plan for each day". Confirm the supervisor's granularity.
- "Presentation" can mean the document, a slide deck, or both. Ask.
- Do not leak drafting notes, role labels, bold lead-ins, dashes or a generic closing paragraph into a file you build.
- Run `references/critique-checklist.md` before handing back any chapter, not only when asked to review.

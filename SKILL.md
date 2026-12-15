---
name: research-proposal-writing
description: Use when planning, outlining, drafting, or revising a university research proposal or final-year project proposal, especially Chuka University ACSC 483/COSC 482 proposals, research questions, chapter structure, literature review, methodology, budget/time plan, APA, or supervisor/panel review. NOT FOR software-project report chapters 6-7 or final results-only sections.
---

# Research Proposal Writing

## Overview

Guide a research proposal from a one-page scope to defendable chapters. The core principle: the proposal justifies and makes executable **one researchable problem**; every question, objective, method, data source, metric, resource, and timeline item must trace back to it.

Built from the Chuka University ACSC 483 / COSC 482 project documentation guideline and writing methods adapted from `research-paper-writing` by Master-cai (MIT) and Prof. Peng Sida's open notes. Follow the student's supervisor or department template first when it differs.

## Workflow Routing

Load only the reference needed for the current task:

- One-page scope, research questions, objectives, project focus: `references/scoping.md`
- Course structure, formatting, APA, delivery rules: `references/chuka-guideline.md`
- Chapter 1 Introduction: `references/introduction.md`
- Chapter 2 Literature Review: `references/literature-review.md`
- Chapter 3 Methodology: `references/methodology.md`
- Chapter 4 Resources/Budget and Chapter 5 Time Plan: `references/budget-timeline.md`
- Flow, reverse outlining, claim-evidence mapping, adversarial review: `references/review.md`
- Plain prose, ASCII punctuation, PDF-safe layout: `references/prose-style.md`
- What belongs in which chapter, and what to cut when told something is over-scoped: `references/chapter-boundaries.md`
- Cover page, PDF/Word build, hyphens and page numbers: `references/pdf-output.md`

## Core Rules

1. **Research genre, not product documentation.** A system, app, or repo is the vehicle/context. Define the problem, gap, research questions, method, evaluation, and expected contribution. Do not let a feature list become the proposal.
2. **Chapter map.** Unless a supervisor template supplies another outline, use the guideline's proposal-facing chapters: Chapter 1 Introduction; Chapter 2 Literature Review; Chapter 3 Methodology; Chapter 4 Resources Required/Budget; Chapter 5 Time Plan; References; Appendices. Omit software-phase report Chapters 6-7 (system investigation/analysis/requirements and system design) unless the supervisor requires them.
3. **Scope before prose.** Produce the one-page scope first: title, problem and gap, central research question with sub-questions/objectives, proposed methods with data and evaluation, feasibility evidence, expected contributions/deliverables, scope boundaries, milestones. Do not draft chapters until the scope is settled; label any provisional draft as such.
4. **Alignment table.** For every research question, map: RQ -> objective -> method/activity -> data/materials -> evaluation metric/analysis -> expected output. No orphan questions, objectives, methods, or metrics.
5. **Objectives are research actions, not feature promises.** Use verbs such as determine, compare, evaluate, establish, design-and-evaluate. "Implement X" is only acceptable when linked to an evaluation question and measurable criterion.
6. **Evidence over assertion.** Every problem, gap, or feasibility claim needs a citation, project evidence, or pilot result. Never invent citations, results, costs, dates, datasets, or approvals. Mark gaps `[needs citation]`, `[needs evidence]`, or `[verify]`.
7. **Paragraph clarity.** One message per paragraph; topic sentence first; define new terms before reuse; keep terminology stable; connect sentences by cause, contrast, consequence, refinement, or example. Run a reverse outline on each drafted section.
8. **Review honestly.** Treat claims as unsupported until evidence is named. Distinguish preliminary pilot evidence from general proof; state sample size and conditions.
9. **Formatting defaults.** Times New Roman 12, black, 1.15 line spacing, main headings centered, remaining text justified, chapters start on new pages, centered page numbers at the bottom, bold colour, labelled/cited tables and figures, APA in-text citations and reference list. Follow any stricter supervisor template.
10. **Plain prose.** Follow `references/prose-style.md` for every proposal section and for any Word or PDF output. Use ASCII punctuation only, with no em dashes, en dashes, curly quotes, or decorative symbols (one exception: real en dashes in APA reference page ranges). Vary sentence length, use concrete verbs, and cut AI filler and contrast cliches. Favor cohesive paragraphs and reserve bold for headings and critical terms.

## Output Contract

When asked to scope, return a **one-page** Markdown brief using the sections in `references/scoping.md`, ending with any open decisions. Follow `references/prose-style.md`.

When asked to draft or revise a chapter, follow `references/prose-style.md` in the proposal prose. Return:

1. A compact section outline (3-7 bullets).
2. Revised prose, followed by a separate working note that lists each paragraph's role (context, gap, approach, method, evidence, advantage, limitation). Keep role labels and drafting notes out of the prose itself.
3. A claim-evidence map: `Claim | Evidence | Status (supported / needs citation / needs evidence / overclaim) | Fix`.
4. A short self-review checklist: clarity, flow, plain prose style, terminology consistency, RQ alignment, unsupported claims, missing evidence.

When asked to review a proposal, return: verdict, issues ranked `critical / major / minor` with location, why the issue fails the proposal criteria, and a concrete fix. End with the required-evidence list.

## Gotchas

- The course guideline is a software-project report format; its Chapters 6-7 and demo rules are report expectations, not automatic research-proposal chapters. Include them only when the supervisor/template requires them.
- Do not turn every repo feature into an objective. Objectives must answer research questions and have metrics.
- Do not write the Literature Review as an annotated list of sources. Organize by themes and end each theme with the gap it exposes.
- Do not promise inaccessible data, unavailable participants, or unowned software. Name public, permitted, or institutional sources and required approvals.
- The guideline's Time Plan says to use a Gantt chart and plan for each day. Check the supervisor's actual granularity before committing to daily versus weekly rows.
- When the user asks for one page, keep it to one page; move rationale to questions instead of expanding the brief.
- If the user says "presentation", clarify whether they mean the written proposal document, a slide deck derived from it, or both before changing the structure.
- Do not let drafting notes leak into proposal prose. Before producing a Word or PDF file, remove paragraph role labels, bold lead-ins, em dashes, curly quotes, and any generic closing paragraph.
- A repo given as context is background, not content. Do not report its pilots, experiments, benchmark numbers, failures, or work-in-progress in the proposal. Propose the working solution and the study that will test it, and state targets as plans.
- Objectives must not presuppose results ("improves", "solve"). Use develop and evaluate. Write hypotheses as one pair per outcome (time, accuracy), stated neutrally ("differs"). Every promise in the background ("this study will check") needs a matching objective or research question.
- Keep each chapter to its job (`references/chapter-boundaries.md`). Chapter 1 states the problem, objectives, questions, hypotheses and expected outputs; test sizes, target rationale, test choice, tails, controlled variables, scoring rubrics, and consent mechanics belong in Chapter 3; extra literature belongs in Chapter 2. When the user says something is over-scoped, cut it, and save the cut text in a carryover note for the right chapter.
- Targets in objectives may carry numbers, but their basis and test-set size go in Chapter 3. Do not defend targets with literature in Chapter 1 unless the user asks for a one-line rationale.
- Do not add sources the user did not ask for. Fill a citation gap by hedging the claim ("may") when the original sources cannot support it, and verify author, year, volume, pages and every quoted figure against the source before citing.
- Word and PDF output (cover page, section breaks, hyphens, en dash page ranges) follows `references/pdf-output.md`.

# Project mode (default)

## What it is

A project proposal aims to build or deliver a system, product or service. It emphasises the problem, the proposed solution, objectives and deliverables, requirements, design, work plan, timeline and budget. The output is a working product. An evaluation is welcome because it shows the system works and helps its users, but it supports the build and does not replace it.

## How the rules change from research mode

- The system is the subject. Describe what will be built, for whom, and what it will do.
- Say "project", not "study". Keep the template heading "Background to the Study".
- Objectives use design, develop, integrate, test, evaluate. Every build objective has a "judged by" acceptance criterion.
- Research questions are optional and acceptable only if they map one to one to objectives.
- Hypotheses are conditional. Unless the supervisor wants them, replace them with an Evaluation Criteria paragraph (targets and the with-versus-without comparison, in plain words). Neither belongs in Chapter 1 unless asked.
- Chapter 2 reviews related systems and technologies as well as the problem literature, and ends by positioning the system, not by stating a research gap.
- Chapter 3 states the development approach (prototyping or Agile) and why, the tools, and the evaluation method.

## The template wins

Phase 1 documentation joins three documents: the proposal (Chapters 1 to 5), the investigation and requirements (Chapter 6) and the design (Chapter 7). Use Chapters 1 to 5 as the default proposal scope. Follow an explicit submission scope, including a requested Chapter 6 with Chapter 7 deferred. Use the guideline's headings and numbering exactly. Add sections only when the student or supervisor asks, and park displaced material in a carryover note (`references/chapter-boundaries.md`).

## Workload check

Count the components before agreeing the scope. A build with an app, a hosted backend, several processing components and a user evaluation is a lot. Prioritise the components and one working end-to-end flow, and word the evaluation objective so it still holds at a smaller scale, for example "among a small group of volunteers, reporting the results descriptively". Do not leave a significance test implied.

## Ask the supervisor

- Are hypotheses wanted in Chapter 1?
- Is a user evaluation expected or optional, and at what scale?
- Which granularity does the Time Plan need (daily or weekly)?
- May one objective bundle app, backend and integration, or does each need its own?

## Honest framing

Read the stack before writing significance or review text. Say plainly which parts run locally and which call hosted services. Do not criticise other tools for needing a connection if the system needs one too, and do not claim the whole system runs on modest hardware if only one component does. Name connectivity as a constraint that the method and design must allow for.

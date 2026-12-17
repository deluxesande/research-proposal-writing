# Chapter 6: System Investigation, Analysis and Requirements Definition

Use the headings below for the chapters in scope. Keep the project stage clear. Describe completed investigation in the past tense, identify open questions, and present the intended system and design as proposals until implemented.

## 6.1 Introduction

Identify the process being investigated, whose task it is, and the decision the investigation informs. Name the evidence available under the method in Chapter 3. A desk investigation can use cited studies, public materials and documented workflows. Include interview or survey findings only when that work took place.

## 6.2 The Current Existing System / Environment

Walk through one task as it works today. Identify the actors, materials, steps, and where a difficulty arises. Give each consequential gap a source and state what that source establishes. Distinguish a local observation from an inference drawn from another setting. For example, a survey showing that students consult friends supports that practice. Whether friends can recover a particular lecturer's explanation remains an assumption unless separately evidenced.

## 6.3 The Intended System

Describe how the proposed workflow addresses those gaps and where its scope ends. Group the requirements under **Functional Requirements** and **Non-functional Requirements**. Use 6.3.1 and 6.3.2 if numbered subheadings are wanted. For each requirement, give an ID, one observable behaviour or measurable constraint, its basis (a supported gap or an explicit design decision), its Chapter 1 objective, and the check that would establish acceptance. Reuse Chapter 3's targets and scoring rules.

For example, if shared questions and private recordings are a design decision, give each an observable check. A second account in the same unit should see the shared question. The private recording should remain accessible only to its owner. Place proposed screens and storage relationships in Chapter 7.

# Chapter 7: System Design

## 7.1 Introduction

State the scope of the proposed design and identify the Chapter 6 requirements it will realise. Introduce the components and their responsibilities only as needed to understand the design.

## 7.2 Process Flow Design

Show the main task from its trigger to its observable outcome in a labelled flowchart or activity diagram. Identify who performs each step, the decisions that change the path, and any handoff between device and hosted service. Include an alternate or failure path when a requirement promises one. Refer to the figure and the relevant requirement IDs in the text.

## 7.3 Interface Design

Show labelled sketches or wireframes for the screens needed by that flow. Explain what the user sees, what they can do, and which state follows. Show an empty, pending, failure or retry state where the requirements call for it. For example, a promised upload retry should appear on both the failure branch of the flow and the corresponding screen.

## 7.4 Database Design

Provide an entity-relationship diagram with entities, primary and foreign keys, relationships and cardinalities. Explain the tables and normalisation decisions needed for the proposed workflow. Where ownership or sharing matters, show the relationship that makes the rule enforceable. Use the same names for records in the flow, screens and data model.

Add a subsequently numbered design section only when the supervisor calls for another model. Number and caption every figure or table and refer to it in the prose. To review the design, follow one Chapter 6 requirement across the relevant diagrams and acceptance check. Flag a missing link or a contradiction, and respect chapters explicitly scheduled for later.

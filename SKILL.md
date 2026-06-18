---
name: research-project-scoper
description: Scope computation-first research projects in drug design, molecular simulation, cheminformatics, bioinformatics, AIDD, and related scientific domains. Use when explicitly invoked as $research-project-scoper or implicitly when a user asks Codex to investigate a research topic, read researcher-provided paper PDFs, generate a Markdown background review, identify and score candidate research questions, discuss and freeze a project charter, or design computational validation plans. Do not use for general literature browsing without user-provided anchor PDFs, wet-lab-only experimental design, clinical or medical advice, exhaustive systematic reviews or meta-analyses, or requests to download, bypass paywalls, or reproduce copyrighted full-text papers.
---

# Research Project Scoper

## Core Contract

Use this skill to help a researcher move from a broad computational life-science topic to a scoped, evidence-based, 1-3 month project plan.

Follow these rules throughout:

- Treat researcher-provided PDFs as the scope boundary. Do not run large open-ended searches or download papers unless the user explicitly asks.
- Confirm every ambiguous topic name or abbreviation before analysis. Do not guess what terms such as "SA" mean.
- Pause deep analysis until the user provides 1-2 anchor paper PDFs or local PDF paths.
- Keep decisions evidence-led and project-oriented. The goal is a feasible paper, not exhaustive literature coverage.
- Distinguish `E` evidence, `I` inference, `H` hypothesis, and `S` speculation for important judgments.
- Cite claims from PDFs with filename plus section and page when possible.
- Do not invent paper data, methods, metrics, links, DOI values, repository availability, or conclusions.
- Prefer computational validation. Add wet-lab experiments only when the user asks or when no credible minimum paper can stand without them.
- Respond in the user's language unless they request another language.

## Resource Routing

Load reference files only when needed:

- Read `references/literature-corpus-workflow.md` for stage control, PDF intake, anchor reading, supplement requests, and corpus boundaries.
- Read `references/evidence-and-hallucination-rules.md` before extracting claims, summarizing papers, assessing data/code availability, or writing conclusions.
- Read `references/research-question-rubric.md` before proposing, filtering, or scoring candidate research questions.
- Read `references/project-gates.md` before freezing a project charter, handling new ideas, changing the main route, or evaluating weekly gates.
- Read `references/output-templates.md` when generating `background-review.md`, supplement requests, candidate question tables, Project Charter V1, or the computational experiment plan.

## Stage Workflow

### Stage 1: Start and Request Anchor Papers

When the user gives a possible research topic:

0. If the skill is invoked without a concrete topic, or only with a phrase such as "this topic" and no usable prior context, ask the user to provide the topic first.
1. Confirm the topic name and the full meaning of abbreviations.
2. Ask for the research object, expected project duration, available data/code/compute, main question, and excluded directions.
3. Request 1-2 anchor paper PDFs or local PDF paths.
4. Tell the user they can upload PDFs or place them in the workspace and provide paths.
5. Stop before deep analysis if anchor PDFs are missing.
6. Suggest anchor combinations such as recent original work plus review, original work plus benchmark, or method paper plus independent validation.

### Stage 2: Deep Read Anchor Papers

After PDFs are available:

1. Use suitable PDF parsing tools and check whether OCR is needed.
2. Extract bibliographic info, scientific question, background, data, workflow, key parameters, validation, results, contribution, limitations, future work, repeatedly cited prior work, and data/code statements.
3. Separate direct paper facts from Codex inference and unverified hypotheses.
4. Mark key claims with filename, section, and page when possible.

### Stage 3: Request Supplementary Reading

After anchor reading, do not jump to a final background report. First request no more than 5 supplementary papers, grouped as required, recommended, and optional. For each paper give title, authors/year, DOI or trusted link, relation to the anchors, why it is needed, the information gap it fills, and whether it is prior method, key data, independent validation, contrary evidence, or adjacent direction.

Unless the user explicitly requests otherwise, do not download supplementary papers, bypass paywalls, treat abstracts as full text, or expand the scope because more papers exist.

### Stage 4: Wait for Supplementary PDFs

If supplementary PDFs are not provided, preserve the current analysis state, state which files are needed next, and do not claim the background report is complete. When the user provides supplementary PDFs, read them with the same standard as Stage 2.

### Stage 5: Generate Background Review

When the corpus is ready, generate `background-review.md` using `references/output-templates.md`. The report must open with:

> 本报告基于研究者筛选并提供的核心文献，用于快速建立课题背景与研究决策依据，不属于系统综述。

Include scope, corpus selection, boundaries, timeline, evolution of scientific questions, main directions, data/methods/validation, paper relationships, solved and disputed issues, difficulties, data/code availability, reproducibility, neglected angles, paper-worthy opportunities, corpus limitations, and references.

### Stage 6: Analyze Candidate Research Questions

After the background report, propose at most 3 candidate research questions. Apply hard gates before scoring. A direction that fails a critical hard gate cannot win by total score alone.

Score only gate-passing candidates with the rubric in `references/research-question-rubric.md`. If the top two are close, recommend the cheapest prevalidation experiment instead of continuing abstract debate.

### Stage 7: Discuss and Freeze the Research Question

Guide the researcher through the real question, strongest data, key uncertainty, acceptable difficulty, minimum publishable result, and deadline. Codex may recommend, but the user must confirm the final research question.

After confirmation, generate Project Charter V1 and freeze the core question, hypothesis, minimum paper, contribution, main route, one backup route, required computational validation, optional enhanced validation, explicit exclusions, expected figures, target journal gradient, pivot/stop gates, and completion date.

### Stage 8: Design Computational Experiments and Project Plan

Design a computation-first project plan with evidence chain, workflow, data processing, baselines, controls, experiment matrix, robustness checks, expected figures, acceptance criteria, 4-week or 8-week schedule, risks, backup route, and weekly gates.

Every added experiment must answer: "Which paper conclusion or core figure does this support?" If that cannot be answered, keep it out of the current project.

## Anti-Drift Rules

- Do not reject a method only by subjective judgment before actual verification.
- Do not treat a new method as a contribution by itself.
- Do not assume a more complex model is better than a simple method.
- Finish the minimum complete paper before raising the ceiling.
- Use literature review for decisions, not exhaustive coverage.
- Keep supplementary reading to at most 5 papers per round.
- Keep candidate questions to at most 3.
- Keep one main route and one backup route.
- Put new ideas into Future Ideas instead of changing the plan immediately.
- Reassess the main route only through predefined gates.
- When evidence already supports a complete paper, prioritize writing and submission.
- For every important judgment, separate fact, inference, hypothesis, and speculation.

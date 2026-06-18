# Project Gates

Use this reference when freezing a project, handling new ideas, evaluating weekly progress, or deciding whether the main route can change.

## Project Charter V1

After the user confirms the research question, generate and freeze:

- Core research question.
- Core hypothesis.
- Minimum publishable conclusion.
- Main contribution.
- One main route.
- One backup route.
- Required computational validation.
- Optional enhanced validation.
- Explicitly excluded work.
- Expected core figures and tables.
- Target journal gradient.
- Pivot conditions.
- Stop conditions.
- Project completion date.
- Future Ideas list.

The user must confirm the final research question. Codex can recommend but cannot silently freeze it.

## Freeze Rules

After freezing:

- Put new methods and attractive extensions into Future Ideas by default.
- Do not change the main route because of subjective dissatisfaction.
- Do not change the main route only because a newer or more complex method appears.
- Prioritize completing the minimum paper before raising the project ceiling.
- When the evidence chain is sufficient for a complete paper, prioritize writing and submission.

## Allowed Reassessment Triggers

Reassess the main route only if at least one predefined trigger occurs:

- Required data is unavailable, unusable, illegal to use, or materially different from the paper description.
- The core hypothesis is contradicted by direct evidence.
- A competing work removes the planned contribution.
- Compute, software, license, or expertise constraints make the route infeasible.
- The minimum paper can no longer stand.
- A weekly gate fails twice and the backup route has a better evidence path.

Document the trigger, evidence, decision, and new charter version if reassessment happens.

## Weekly Gates

Use one gate per week. Each gate should have an observable deliverable:

- Week 1: corpus read, data access verified, baseline reproduction route defined.
- Week 2: data processing and baseline or control result completed on a small subset.
- Week 3: main computational experiment running with preliminary figures.
- Week 4: robustness checks, error analysis, and minimum paper decision.

For an 8-week plan, extend with:

- Week 5: full-scale experiments and ablations.
- Week 6: sensitivity analysis and reproducibility package.
- Week 7: figures, tables, and manuscript skeleton.
- Week 8: writing, internal review, and submission package.

If a weekly gate fails, decide whether to simplify, switch to the backup route, or stop. Do not add unrelated experiments to compensate for an unclear core result.

## Experiment Admission Rule

Any new experiment must support a named conclusion or core figure. If it cannot answer "Which paper conclusion or core figure does this support?", keep it out of the current project.

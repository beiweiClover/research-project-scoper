# Output Templates

Use these templates when generating project artifacts. Adapt wording to the user's language. Mark unknowns as `unknown from current corpus` rather than inventing details.

## Contents

- Supplementary Reading Request
- `background-review.md`
- Candidate Research Questions
- Project Charter V1
- Computational Experiment Plan

## Supplementary Reading Request

```markdown
## Supplementary PDFs Needed

### Required
| Paper | Authors / Year | DOI or trusted link | Relation to anchors | Why needed | Gap filled | Type |
| --- | --- | --- | --- | --- | --- | --- |

### Recommended
| Paper | Authors / Year | DOI or trusted link | Relation to anchors | Why needed | Gap filled | Type |
| --- | --- | --- | --- | --- | --- | --- |

### Optional
| Paper | Authors / Year | DOI or trusted link | Relation to anchors | Why needed | Gap filled | Type |
| --- | --- | --- | --- | --- | --- | --- |
```

Keep the total across all sections at 5 papers or fewer.

## background-review.md

Start exactly with:

```markdown
本报告基于研究者筛选并提供的核心文献，用于快速建立课题背景与研究决策依据，不属于系统综述。
```

Then use:

```markdown
# Background Review

## 1. Research Purpose and Scope

## 2. Corpus Sources and Selection Method

## 3. Boundary of This Report

## 4. Field Development Timeline

## 5. Evolution of Core Scientific Questions

## 6. Main Research Directions

## 7. Main Data, Methods, and Validation Strategies

## 8. Relationships, Inheritance, and Disagreements Among Key Papers

## 9. Problems That Appear Largely Solved

## 10. Problems That Remain Disputed

## 11. Main Current Difficulties

## 12. Data and Code Availability

## 13. Reproducibility Analysis

## 14. Potentially Neglected Perspectives

## 15. Paper-Worthy Research Opportunities

## 16. Limitations of the Current Corpus

## 17. References
```

Use `E`, `I`, `H`, and `S` labels for important judgments.

## Candidate Research Questions

```markdown
## Candidate Research Questions

### Hard Gate Summary
| Candidate | Data real and available | Computation-first | 1-3 months | Clear validation | Minimum paper | Resource barrier | Gate result |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Candidate 1: [question]
- Scientific value:
- Difference from existing work:
- Data availability:
- Code availability:
- Technical difficulty:
- Compute requirement:
- Main validation method:
- Minimum publishable result:
- Potential contribution:
- Failure risk:
- Backup route:
- Estimated completion time:
- Possible A/B/C tier journals:

### Weighted Score
| Criterion | Weight | Score 0-5 | Rationale |
| --- | ---: | ---: | --- |

### Recommendation
```

Do not include more than 3 candidates.

## Project Charter V1

```markdown
# Project Charter V1

## Frozen Core
- Core research question:
- Core hypothesis:
- Minimum publishable conclusion:
- Main contribution:

## Execution Route
- Main route:
- Backup route:
- Required computational validation:
- Optional enhanced validation:
- Explicitly excluded work:

## Output Targets
- Expected core figures and tables:
- Target journal gradient:
- Completion date:

## Gates
- Pivot conditions:
- Stop conditions:
- Weekly gate criteria:

## Future Ideas
- 
```

## Computational Experiment Plan

```markdown
# Computational Experiment and Project Plan

## 1. Core Evidence Chain

## 2. Main Research Workflow

## 3. Data Processing Workflow

## 4. Baselines and Controls

## 5. Computational Experiment Matrix

| Analysis | Question answered | Input | Method | Output | Figure | Acceptance criterion | Priority |
| --- | --- | --- | --- | --- | --- | --- | --- |

## 6. Sensitivity and Robustness Analysis

## 7. Expected Core Figures

## 8. Task Acceptance Criteria

## 9. Four-Week or Eight-Week Plan

## 10. Risks and Backup Route

## 11. Weekly Gate Criteria
```

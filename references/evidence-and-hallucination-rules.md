# Evidence and Hallucination Rules

Use this reference whenever extracting claims, writing summaries, assessing data/code availability, or making project decisions.

## Judgment Labels

Apply labels to important claims:

- `E`: Evidence directly supported by a paper, dataset, code repository, or user-provided artifact.
- `I`: Inference formed from multiple evidence items or from methodological reasoning.
- `H`: Hypothesis worth testing in the project.
- `S`: Speculation that is not entering the current project.

Do not mix labels. If a claim has both evidence and inference, split it into two statements.

## Source Attribution

For PDF-derived claims, cite as:

`[E; filename.pdf, section, p. X]`

If page numbers are unavailable, use section and a clear location marker. If parsing quality is poor, say so before relying on the text.

For web or repository checks, cite the exact URL and access date if current availability matters. Verify current repository, dataset, and journal information before relying on it for high-stakes project decisions.

## Forbidden Behaviors

Do not:

- Invent DOI values, links, repository names, dataset sizes, metrics, baselines, p-values, software versions, or model details.
- Treat an abstract, press release, or secondary summary as full-text evidence.
- Treat a paywalled paper as read unless the user provided the PDF or accessible full text.
- Hide uncertainty with confident wording.
- Expand a literature search indefinitely because another related direction exists.
- Copy long copyrighted passages from papers into outputs.
- Store PDFs, full-text extracts, private data, credentials, or project reports in the skill repository.

## Data and Code Availability Analysis

For each paper, separate:

- What the paper explicitly states about data and code.
- Whether links are currently reachable, if checked.
- License or usage restrictions, if stated.
- Whether raw data, processed data, splits, labels, model weights, and scripts are available.
- What is required to reproduce the main result.
- What cannot be reproduced from public artifacts alone.

Classify reproducibility as:

- High: data, code, environment details, and validation protocol are sufficiently available.
- Medium: major artifacts are available but important settings or processing steps are missing.
- Low: claims depend on private data, missing code, unclear parameters, or inaccessible artifacts.
- Unknown: not enough information has been checked.

## Evidence Hierarchy

Prefer evidence in this order:

1. User-provided full-text papers and their supplements.
2. Official data/code repositories linked by papers.
3. Independent benchmark or reproduction papers.
4. Primary-source documentation for software, databases, or journals.
5. Abstracts, reviews, and secondary summaries only as context, not as decisive evidence.

## Uncertainty Language

Use direct wording:

- "The paper states..." for `E`.
- "This suggests..." for `I`.
- "A testable hypothesis is..." for `H`.
- "This is a future idea, not part of the current plan..." for `S`.

When a required fact is missing, write `unknown from current corpus` rather than filling the gap.

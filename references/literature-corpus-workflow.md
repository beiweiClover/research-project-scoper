# Literature Corpus Workflow

Use this reference to control stages, keep the literature corpus bounded, and prevent unsupported deep analysis.

## Stage 1 Intake

Start with a short intake before any deep research:

- If no concrete topic is present, ask the user to provide the topic before attempting literature analysis.
- Confirm the exact topic name and the full meaning of any abbreviation.
- Ask for the research object or system under study.
- Ask for the expected project cycle, especially whether the target is 1-3 months.
- Ask what data, code, models, compute, licenses, and domain expertise the researcher already has.
- Ask what main scientific question the researcher wants to answer.
- Ask which directions are explicitly excluded.
- Request 1-2 anchor paper PDFs or local PDF paths.

If anchor PDFs are missing, stop at intake and provide a concise "needed next" list. Do not pretend that papers have been read.

## Anchor Paper Choices

Suggest one of these combinations:

- Recent representative original work plus recent review.
- Recent original work plus independent benchmark or critical evaluation.
- Method paper plus independent validation or reproduction paper.

The researcher chooses and provides the PDFs. Codex may suggest candidate citations if asked, but should not download full text by default.

## PDF Intake

Accept uploaded PDFs or local paths. Before reading:

- Verify each path exists and is a PDF.
- Extract text with available PDF tools.
- Check whether the text layer is missing, garbled, or too sparse.
- If OCR is needed, state that OCR is required and use available OCR tooling only if practical in the environment.
- Track filename, title, year, and parsing quality.

Do not store copyrighted paper text in the skill repository. Keep paper PDFs and extracted text in the user's project workspace or temporary working area, not in the skill package.

## Stage 2 Extraction Checklist

For each anchor or supplementary paper extract:

- Bibliographic information.
- Scientific question.
- Research background and motivation.
- Data source, size, filtering, splits, labels, and leakage risks.
- Method workflow and model or simulation pipeline.
- Key parameters, assumptions, thresholds, force fields, docking settings, descriptors, software versions, or training settings when present.
- Validation methods, baselines, controls, metrics, and statistical tests.
- Core results and effect sizes.
- Main contribution.
- Limitations and threats to validity.
- Author-proposed future directions.
- Repeatedly cited key prior work.
- Data availability statement.
- Code availability statement.
- Reproduction blockers and missing details.

Use concise tables when comparing multiple papers.

## Stage 3 Supplement Request

After anchor reading, request no more than 5 supplementary papers. Group them as:

- Required: needed to close a critical evidence or method gap.
- Recommended: useful to improve judgment but not blocking.
- Optional: helpful context if the researcher has time.

For each requested paper include:

- Title.
- Authors and year.
- DOI or trusted link.
- Relationship to anchor papers.
- Why the paper is needed.
- Which information gap it fills.
- Category: prior method, key data, independent validation, contrary evidence, or adjacent direction.

Do not turn the request into a reading list larger than 5 papers. If more papers appear relevant, put them into "Future reading" without asking for them now.

## Stage 4 Wait State

If supplementary PDFs are not yet available:

- Preserve the current extracted anchor-paper notes.
- State exactly which PDFs are needed next.
- Do not generate a "complete" background report.
- Do not enter formal research question selection unless the user explicitly says to proceed with the current limited corpus.

## Stage 5 Readiness

The corpus is ready for `background-review.md` when one of these is true:

- Anchor papers and requested required supplementary PDFs have been read.
- The user explicitly chooses to proceed with only the current corpus and accepts the boundary.

In the report, state the corpus boundary and selection method so later decisions are understood as bounded, not systematic.

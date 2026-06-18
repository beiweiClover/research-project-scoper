# research-project-scoper

Codex Skill for scoping computation-first research projects in drug design, molecular simulation, cheminformatics, bioinformatics, AIDD, and related fields.

## What It Does

This Skill helps Codex guide a researcher from a broad topic to a focused, evidence-based project plan. It supports:

- anchor paper PDF intake and deep reading;
- bounded background literature synthesis;
- supplementary reading requests;
- data and code availability analysis;
- `background-review.md` generation;
- candidate research question identification and scoring;
- Project Charter V1 creation after the researcher confirms the final question;
- computation-first experiment matrices and 4-week or 8-week project plans.

The Skill is designed to avoid open-ended literature drift. It uses researcher-provided PDFs as the scope boundary and does not automatically download papers, bypass paywalls, or treat abstracts as full-text evidence.

## Install Location

Place the `research-project-scoper` folder inside your Codex skills directory.

Typical locations:

```text
%USERPROFILE%\.codex\skills\research-project-scoper
```

or, if `CODEX_HOME` is set:

```text
%CODEX_HOME%\skills\research-project-scoper
```

On macOS or Linux, the usual location is:

```text
~/.codex/skills/research-project-scoper
```

## Install From GitHub

Clone the repository into your Codex skills directory:

```bash
git clone https://github.com/beiweiClover/research-project-scoper.git ~/.codex/skills/research-project-scoper
```

On Windows PowerShell:

```powershell
git clone https://github.com/beiweiClover/research-project-scoper.git "$env:USERPROFILE\.codex\skills\research-project-scoper"
```

## How To Invoke

Explicit invocation:

```text
使用 $research-project-scoper 调研这个课题。
```

Example first prompt:

```text
我想研究一个新的SA相关计算课题，请帮我调研背景并制定研究计划。
```

For ambiguous abbreviations such as `SA`, the Skill should first ask what the abbreviation means. It should then request the research object, expected project cycle, available data/code/compute, main question, excluded directions, and 1-2 anchor paper PDFs or local PDF paths.

## Expected Workflow

1. Confirm the topic and abbreviation meanings.
2. Request 1-2 anchor paper PDFs.
3. Read anchor papers and extract evidence, assumptions, data/code statements, validation, results, limitations, and future directions.
4. Request no more than 5 supplementary PDFs.
5. Generate `background-review.md` after the corpus is ready.
6. Propose at most 3 candidate research questions and apply hard gates before scoring.
7. Freeze Project Charter V1 only after the researcher confirms the final question.
8. Design a computation-first experiment plan and weekly project gates.

## Repository Contents

```text
research-project-scoper/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── literature-corpus-workflow.md
│   ├── evidence-and-hallucination-rules.md
│   ├── research-question-rubric.md
│   ├── project-gates.md
│   └── output-templates.md
├── .gitignore
├── LICENSE
└── README.md
```

## Privacy and Scope

Do not commit user-provided PDFs, copyrighted full text, private research data, generated project reports, authentication material, or cloned third-party repositories to this Skill repository.

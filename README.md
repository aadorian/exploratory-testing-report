# Exploratory Testing Report

A [Cursor Agent Skill](https://cursor.com/docs/agent/skills) and documentation kit for generating **Exploratory Testing (ET) Session Reports** from session notes, live testing observations, or AI-assisted test charters.

Use this repository to:

- Install the skill in your project or personal Cursor setup
- Copy the blank report template for manual sessions
- Browse a real filled example from a production ET session

## What is an Exploratory Testing Session Report?

An ET session report captures what was explored during an unscripted testing session: what you did, what you expected, what actually happened, defects found, and follow-up ideas. Unlike a test case execution log, it documents **discovery** — surprises, usability concerns, and areas worth revisiting.

This project standardizes that output into a single, readable markdown document your team can share, archive, or link to from a bug tracker.

## Report template

Every report follows the same structure. Fill every section; do not omit headings or reorder sections.

### Session metadata

| Field | Description |
|-------|-------------|
| **Session Title** | Feature, user story, or area under test |
| **Date** | Session date in `DD/MM/YYYY` format |
| **Tester(s)** | Names of people who tested |
| **Test Environment** | Browser, OS, device, build/version |
| **Testing Scope** | What was tested and what was explicitly out of scope |
| **Test Objectives** | Goals, charters, or questions the session aimed to answer |

### Observations & Findings

A table with one row per meaningful interaction:

| Column | Purpose |
|--------|---------|
| **Step** | Sequential number starting at 1 |
| **Action Taken** | What the tester did (click, input, navigate, run command, etc.) |
| **Expected Result** | What should happen per requirements, design, or reasonable assumption |
| **Actual Result** | What actually happened |
| **Notes/Issues** | Anomalies, questions, usability concerns, or follow-up items |

When **Actual Result** differs from **Expected Result**, call it out clearly in **Notes/Issues**. Group trivial repeated actions into a single row when appropriate.

### Defects Found

List each confirmed or suspected defect:

```text
Issue #1: [Short description] (Link to bug tracker)
Issue #2: [Short description] (Link to bug tracker)
```

Use sequential numbering. Keep descriptions specific (what broke, where, under what conditions). If no defects were found, write: `No defects found during this session.`

### Additional Notes & Suggestions

General feedback on functionality, usability, performance, accessibility, and areas worth exploring in future sessions.

### Blank template

Copy [`templates/exploratory-testing-report-template.md`](templates/exploratory-testing-report-template.md) to start a new report.

```markdown
Session Title: [Feature/Functionality Name]
Date: [DD/MM/YYYY]
Tester(s): [Name(s)]
Test Environment: [Browser, OS, Device]
Testing Scope: [What are you testing?]
Test Objectives: [What do you aim to achieve?]

Observations & Findings:

| Step | Action Taken | Expected Result | Actual Result | Notes/Issues |
|------|--------------|-----------------|---------------|--------------|
| 1 | ... | ... | ... | ... |

Defects Found:

Issue #1: [Short description] (Link to bug tracker)
Issue #2: [Short description] (Link to bug tracker)

Additional Notes & Suggestions: [General feedback on the functionality, usability, and further areas to explore]
```

## Example report

See [`exploratory-testing-report-miranda-turner-2026-06-16.md`](exploratory-testing-report-miranda-turner-2026-06-16.md) for a complete session report from testing the [Miranda (David Turner)](https://github.com/aadorian/mirandaTurner) VS Code extension.

## Cursor skill

The skill lives at [`.cursor/skills/exploratory-testing-report/`](.cursor/skills/exploratory-testing-report/).

### Install in a project

```bash
git clone https://github.com/aadorian/exploratory-testing-report.git
cp -r exploratory-testing-report/.cursor/skills/exploratory-testing-report .cursor/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/aadorian/exploratory-testing-report.git
Copy-Item -Recurse exploratory-testing-report\.cursor\skills\exploratory-testing-report .cursor\skills\
```

### Install for all projects (personal skill)

Copy `.cursor/skills/exploratory-testing-report/` to `~/.cursor/skills/exploratory-testing-report/`.

### Usage

Ask Cursor to generate a report, for example:

- *"Generate an exploratory testing session report for the login page"*
- *"Create an ET report from these notes: …"*
- *"Document my testing session using the exploratory testing template"*

The agent applies the skill, fills the template, and can save the file as `exploratory-testing-report-[feature-slug]-[YYYY-MM-DD].md`.

## Repository structure

```text
.cursor/skills/exploratory-testing-report/   # Cursor Agent Skill
templates/                                  # Blank report template
exploratory-testing-report-*.md             # Sample filled reports
.github/                                    # Issue and PR templates
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). We use [Conventional Commits](https://www.conventionalcommits.org/).

## License

[MIT](LICENSE) — Copyright (c) 2026 Alejandro Adorjan Olivera

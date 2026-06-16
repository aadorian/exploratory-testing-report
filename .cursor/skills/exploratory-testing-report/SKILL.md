---
name: exploratory-testing-report
description: Generates Exploratory Testing Session Reports using a standardized template with session metadata, observations table, defects, and suggestions. Use when the user asks for exploratory testing reports, ET session notes, test session documentation, session summaries, or wants to document findings from an exploratory testing session.
---

# Exploratory Testing Session Report

Generate structured Exploratory Testing Session Reports from session notes, chat context, screenshots, bug descriptions, or live testing observations.

## When to Apply

Apply this skill when the user:

- Asks to create, generate, or format an exploratory testing session report
- Shares raw testing notes and wants them structured into a report
- Completes a testing session and needs documentation
- Mentions ET report, session notes, test findings, or exploratory testing documentation

## Workflow

### 1. Gather session metadata

Collect or infer these fields. Ask only for fields that are missing and cannot be reasonably inferred:

| Field | Source |
|-------|--------|
| Session Title | Feature, user story, or area under test |
| Date | Session date in DD/MM/YYYY format |
| Tester(s) | Names of people who tested |
| Test Environment | Browser, OS, device, build/version |
| Testing Scope | Boundaries of what was and was not tested |
| Test Objectives | Goals, charters, or questions the session aimed to answer |

### 2. Build the observations table

For each meaningful interaction during the session, add one row:

| Step | Action Taken | Expected Result | Actual Result | Notes/Issues |
|------|--------------|-----------------|---------------|--------------|
| 1 | ... | ... | ... | ... |

Rules:

- Number steps sequentially starting at 1
- **Action Taken**: What the tester did (click, input, navigate, etc.)
- **Expected Result**: What should happen per requirements, design, or reasonable assumption
- **Actual Result**: What actually happened
- **Notes/Issues**: Anomalies, questions, usability concerns, or follow-up items
- When Actual Result differs from Expected Result, call it out clearly in Notes/Issues
- Group trivial repeated actions into a single row when appropriate
- Include at least one row; if no testing occurred, note that in Additional Notes

### 3. Document defects

List each confirmed or suspected defect:

```
Issue #1: [Short description] (Link to bug tracker)
Issue #2: [Short description] (Link to bug tracker)
```

Rules:

- Use sequential numbering (`Issue #1`, `Issue #2`, ...)
- Keep descriptions concise but specific (what broke, where, under what conditions)
- Include a bug tracker link when provided; use `(Link to bug tracker)` as placeholder when unknown
- If no defects were found, write: `No defects found during this session.`

### 4. Write additional notes

Capture general feedback on functionality, usability, performance, accessibility, and areas worth exploring in future sessions.

### 5. Output the report

Produce the report using the template below. Fill every section. Do not omit headings or reorder sections.

## Report Template

Use this template verbatim:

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

## Quality Checklist

Before delivering the report, verify:

- [ ] All six metadata fields are filled (no bracket placeholders remain)
- [ ] Date uses DD/MM/YYYY format
- [ ] Observations table has at least one row with all five columns populated
- [ ] Each defect has a number, short description, and link or placeholder
- [ ] Additional Notes covers usability and follow-up exploration areas
- [ ] Language matches the user's preference (default: English)

## Saving the Report

When the user wants a file:

- Save as `exploratory-testing-report-[feature-slug]-[YYYY-MM-DD].md`
- Use the project docs or reports folder if one exists; otherwise save to the workspace root or path the user specifies

## Additional Resources

- For a filled example, see [examples.md](examples.md)

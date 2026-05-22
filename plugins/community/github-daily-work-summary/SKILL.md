---
name: github-daily-work-summary
description: Read a tester's GitHub activity for a workday, extract the real work completed, and generate a concise HTML daily summary with blockers and next steps.
od:
  scenario: general
  mode: generate
---

# GitHub daily work summary

Use this skill when the user wants a reusable workflow that turns one day of GitHub work into a readable status summary, preferably as an HTML document.

## Target user

- QA / test engineers
- Individual contributors who spend the day in GitHub issues, pull requests, reviews, comments, and commits
- Team members who need a manager-friendly daily report without manually rewriting every activity item

## What to produce

Write a single HTML report to the project root unless the user asks for another filename.

Default filename:

```text
daily-summary.html
```

The report should contain:

- report title with date and engineer name when available
- highlights: 3-6 concrete outcomes from the day
- detailed activity grouped by repo or workstream
- testing-specific notes: bugs verified, regressions found, reviews completed, release-risk notes
- blockers / dependencies / waiting-on
- next steps for the next workday

If the user asks for a secondary text artifact, also write:

```text
daily-summary.md
```

## Workflow

1. Gather real GitHub evidence first.
   Read only what is actually available from the user's connected GitHub context: PRs, issues, review comments, commits, labels, statuses, and timestamps.
2. Scope the time window explicitly.
   Use the date or date range the user provided. If the user says "today" or "yesterday", resolve it to a concrete date in the output.
3. Filter for substantive work.
   Prioritize actions that changed delivery status: bug reproduction, verification, PR review, merge, issue triage, failing checks, follow-up comments, and test evidence.
4. Synthesize, do not copy raw logs.
   Convert activity into concise outcome-oriented bullets. Merge repeated comments on the same item into one summary point.
5. Generate a clean HTML summary.
   The HTML should read like a real work update, not a raw export. Use clear hierarchy and short sections. Keep it printable and easy to paste into chat or email.
6. Stay honest about missing data.
   If activity is sparse or GitHub access is insufficient, say that directly and produce a blocked or partial summary instead of inventing work.

## Quality bar

- Never invent bugs, outcomes, metrics, or reviewers.
- Prefer repository names, PR numbers, issue numbers, and status words when known.
- Separate "done", "in progress", and "blocked" clearly.
- Treat testing work as first-class output, not as a footnote.
- Keep the summary manager-readable: short sentences, real nouns, no filler.

## HTML guidance

- Build a responsive desktop-first HTML page.
- Use a clear header, summary cards or sections, and a compact activity timeline or grouped list.
- Include lightweight print styles so the page still works as a handoff document.
- Avoid dashboard chrome, fake charts, or invented KPIs when the source data does not support them.

## Failure handling

When GitHub evidence is unavailable or incomplete:

- state what source was missing
- produce a partial summary from the evidence that does exist
- add a short "Open questions" or "Need confirmation" section instead of guessing


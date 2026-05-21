---
name: personal-web-ai-test-builder
description: |
  Personal workflow for generating implementation-ready web or tablet HTML
  artifacts together with AI testing coverage notes. Use when the brief asks
  for a webpage, dashboard, or product prototype and also wants testing-minded
  states, QA coverage, prompt/result validation, or acceptance criteria.
triggers:
  - "生成网页"
  - "AI测试"
  - "web prototype with test plan"
  - "desktop and tablet prototype"
  - "qa-ready html artifact"
od:
  mode: prototype
  platform: desktop-and-tablet
  scenario: qa-prototype
  preview:
    type: html
    entry: index.html
    reload: debounce-100
  design_system:
    requires: true
    sections: [color, typography, layout, components]
  example_prompt: "Build a desktop-web and tablet-ready AI testing workspace homepage with real input states, result panels, failure handling, and a matching test checklist."
---

# Personal Web + AI Test Builder

Produce implementation-ready HTML artifacts for desktop web and tablet app
surfaces, then ship a matching AI testing checklist in the same run. This
workflow is for personal use: it should optimize for speed, clarity, realistic
product states, and practical QA coverage rather than team handoff ceremony.

## What this workflow should create

- A canonical `index.html` entry point.
- When the brief spans multiple user-facing screens or both desktop and tablet,
  create separate HTML files per surface and keep `index.html` as a launcher.
- A companion `ai-test-checklist.md` that captures:
  - critical user journeys
  - prompt / input validation cases
  - success, empty, loading, and failure states
  - output quality checks
  - responsive checks for desktop web and tablet

## Workflow

1. Read the active `DESIGN.md` first and bind its palette, typography, spacing,
   and component rules. If no design system is active, choose a clear product
   visual system that fits a testing-focused tool.
2. Restate the product system in one sentence before writing files so the user
   can redirect cheaply.
3. Plan the screen list before building. Respect the screen-file-first rule:
   each user-facing screen gets its own HTML file unless the user explicitly
   asks for a single-page artifact.
4. Build real product UI, not a design-spec dashboard. Do not expose platform
   selectors, debug toggles, viewport controls, generated-design metadata, or
   other designer-only panels in the final artifact.
5. For any screen with actions like generate, validate, copy, compare, filter,
   approve, or retry, implement real interactive controls in HTML/CSS/JS.
6. Cover desktop web and tablet behavior explicitly. Tablet should be adapted,
   not a scaled-down desktop.
7. Replace placeholders with specific, honest copy. If a business fact is
   unknown, use a labeled placeholder rather than inventing metrics.
8. Write `ai-test-checklist.md` after the UI files land. The checklist must be
   specific to the generated artifact, not a generic QA template.
9. Self-check:
   - no broken links between launcher and screens
   - no horizontal overflow at target widths
   - all major interactions work without external services
   - the checklist covers happy path, edge cases, and failure states

## AI testing requirements

The checklist must include, when relevant:

- prompt or form validation cases
- malformed / partial input handling
- loading and cancel / retry behavior
- empty result and no-data states
- hallucination-risk or output-quality checks
- copy / export / save actions
- tablet layout checks and touch target sanity

## Output contract

- Default output bundle:
  - `index.html`
  - one or more supporting `*.html` screens when needed
  - `ai-test-checklist.md`
- If a new canonical HTML file is created in the turn, end with a single HTML
  artifact block for that entry file.
- If only existing files were edited, summarize the file changes instead of
  re-emitting the same artifact.

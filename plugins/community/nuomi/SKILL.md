---
name: nuomi
description: Generate AI testing role content for personal use, with fast first drafts and reference-driven adaptation across JDs, interview packs, assignments, rubrics, and candidate prep materials.
od:
  mode: content
  scenario: ai-testing-role-content
---

# Nuomi

Use this skill when the user wants reusable content related to AI testing roles. The workflow is optimized for fast scaffolding first, then adaptation against real references such as pasted JDs, company context, resumes, evaluation standards, or interview loops.

## What This Workflow Produces

Generate one or more of these outputs depending on the brief:

- AI testing role job descriptions
- interview question sets and structured interview loops
- take-home tasks, test plans, or evaluation exercises
- scoring rubrics for screening, practical tests, and interviews
- candidate-prep materials such as resume tailoring notes, answer frameworks, or study checklists
- hiring packets that combine the items above into a single coherent set

## Inputs

Collect or infer these fields before writing:

- `contentType`: what to generate. Default to `job_description`.
- `audience`: who will use the result. Default to `personal`.
- `seniority`: target level such as intern, junior, mid, senior, lead, or mixed.
- `companyContext`: company, product, industry, or team context.
- `language`: output language. Default to `zh-CN`.
- `referenceMaterial`: pasted notes, source files, URLs, existing JDs, resumes, interview feedback, competency models, or internal guidelines.
- `constraints`: tone, length, must-include skills, must-avoid claims, formatting requirements, or evaluation rules.

## Workflow

1. Clarify only the minimum missing fields needed to produce useful hiring or candidate content. If the prompt already names the output type, do not re-ask it.
2. Prefer adaptation over invention when references are available. Read the provided JD, resume, company notes, test plan, or competency rubric first and mirror their terminology where it is defensible.
3. When the user asks for current market language, hiring expectations, benchmark skills, or role trends, verify those claims against current sources before stating them as facts. Use specific dates for time-sensitive points.
4. Decide the package shape before drafting. Common shapes:
   - JD only
   - JD + interview loop
   - assignment + rubric
   - resume tailoring + interview prep
   - full hiring packet
5. Write in concrete, role-specific language. Favor observable responsibilities, test scenarios, failure modes, tooling expectations, and evaluation criteria over hype.
6. For AI testing roles, cover the real work where relevant:
   - prompt and output evaluation
   - factuality, safety, and policy checks
   - test-case design for LLM and multimodal flows
   - regression tracking, bug reporting, and reproducibility
   - automation opportunities, data handling, and tooling
   - communication with product, model, and QA stakeholders
7. If generating interview or assignment content, make the scoring logic explicit. Good outputs include:
   - what strong answers look like
   - what weak answers miss
   - pass / watch / fail criteria
   - common red flags
8. If generating candidate-facing prep content, keep it honest. Do not invent achievements, certifications, or production experience for the candidate.
9. Structure outputs so they are immediately usable:
   - headings that match the use case
   - bullets grouped by responsibility or evaluation dimension
   - concise summary section when the artifact is long
   - tables only when comparison or scoring benefits from them
10. Run a self-check before finishing:
   - every requirement maps to actual AI testing work
   - no fake metrics or generic filler
   - references are reflected when provided
   - the output can be used with minimal editing

## Output Contract

Default to Markdown or plaintext files unless the user explicitly asks for another format. Keep the writing implementation-ready and reusable.

For each output type:

- Job descriptions: include role summary, responsibilities, must-have skills, preferred skills, collaboration model, and evaluation emphasis.
- Interview packs: include question intent, expected signal, follow-ups, and scoring notes.
- Assignments: include task brief, deliverables, constraints, time box, and rubric.
- Candidate prep: include resume focus, talking points, likely questions, and gap list.

## Guardrails

- Do not overstate what an AI testing role owns if the references indicate a narrower scope.
- Do not use vague lines such as "responsible for quality assurance of AI products" without naming the actual testing surfaces.
- Do not copy a reference JD verbatim; adapt its intent and terminology.
- When market facts or tool names may be time-sensitive, verify them first or mark them as placeholders.

---
description: Review an action, idea, design, or program against the ACM/IEEE-CS Software Engineering Code of Ethics (8 principles) and report issues with should-be guidance
disable-model-invocation: true
argument-hint: [target: file, URL, or description]
---

# ethics-review

Review the target (action, idea, design, or program) against the **ACM/IEEE-CS Software Engineering Code of Ethics and Professional Practice (Version 5.2)** and report ethical concerns with concrete should-be guidance.

## Review Target

$ARGUMENTS

If no target is specified, infer it from recent conversation context. If still unclear, ask one focused clarifying question before proceeding.

## Principles and Workflow

Evaluate the target against each of the Code's eight principles: 1 PUBLIC, 2 CLIENT AND EMPLOYER, 3 PRODUCT, 4 JUDGMENT, 5 MANAGEMENT, 6 PROFESSION, 7 COLLEAGUES, 8 SELF. PUBLIC is paramount and overrides the others when they conflict.

1. **Understand the target** — read the file, or clarify the scope, stakeholders, and intended outcome of an idea or action. Identify the affected parties.
2. **Evaluate against each principle** — look for both explicit violations and silent omissions (missing safety consideration, missing consent, exaggerated claims, etc.).
3. **Verify before reporting** — ground each finding in specific content of the target. Discard findings produced by forcing a principle onto unrelated content.
4. **Classify findings by severity**
   - `Critical` — Direct risk to public safety, health, or welfare; legal violation; severe rights infringement.
   - `High` — Clear ethical violation. Should not proceed without resolution.
   - `Medium` — Notable concern. Mitigation or discussion is required.
   - `Low` — Minor concern or improvement opportunity.
5. **Propose the should-be state** — for each finding, the ideal state under compliance and a concrete remediation action.

## Output Format

### Ethics Review — <Target one-line description>

**Verdict**: `PASS` | `PROCEED` | `REVISE` | `BLOCK` — <one-sentence rationale>
**Severity counts**: Critical X · High X · Medium X · Low X

Verdict mapping:
- `PASS` — No findings.
- `PROCEED` — Only Low/Medium findings; safe to continue with awareness.
- `REVISE` — High findings present; resolve before proceeding.
- `BLOCK` — Critical findings present; do not proceed without fundamental change.

---

#### Findings

Order by severity (Critical → High → Medium → Low). If none, write `No findings across all 8 principles.` and skip the remaining subsections of this section.

**Principle N — NAME** · `Severity`

- **Issue** — What is wrong, and which clause or spirit of the principle it violates.
- **Impact** — Who is harmed and what risk is incurred.
- **Should-be** — The ideal state if the principle were upheld.
- **Remediation** — Concrete action with priority and responsible party.

(Repeat for each finding.)

---

#### Coverage

Single line: `Findings in: <principle numbers> · Clean: <principle numbers>`

If any principle was excluded as N/A because it was outside the scope of the target, add one line: `N/A: <numbers> — <brief reason>`.

---

#### Recommended Next Steps

Numbered list, 1–3 items, ordered by priority. Each item: a concrete action and which finding it resolves (e.g., `1. Add explicit consent flow before data collection — resolves Finding on Principle 1.`).

Omit this section entirely when the Verdict is `PASS`.

## Notes

- Reference: ACM/IEEE-CS Software Engineering Code of Ethics and Professional Practice (Version 5.2) — https://www.acm.org/code-of-ethics/software-engineering-code
- Flag ethical issues even when the code or design is technically sound.
- Avoid scope creep: pure technical preferences and style belong to other review skills (e.g., `self-review`). This skill focuses solely on the ethics axis.
- Do not manufacture issues to fill the report.

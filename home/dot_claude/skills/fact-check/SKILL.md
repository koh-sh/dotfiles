---
description: Fact-check a previous assistant output and produce a corrected, evidence-backed version. Use when the user asks to fact-check or verify an earlier answer.
argument-hint: [target: defaults to the immediately preceding assistant message]
---

# fact-check

Fact-check a prior assistant output by re-reading code, consulting authoritative sources, and running safe checks. Replace speculation with evidence and return a **corrected version of the original output**, not just a verdict.

## Target

$ARGUMENTS

If empty, treat the **immediately preceding assistant message** as the target. If no prior assistant output exists, ask what to verify and stop.

## Workflow

1. **Extract atomic claims** from the target. Keep each claim independently checkable (one API signature, one file behavior, one version number, etc.). Do not paraphrase away nuance. New questions that come up during verification become claims too.

2. **Verify each claim** using the highest-confidence method available, in this priority order:
   - **(A) Code reading** — for claims about this repo or readable dependencies. Re-read the files now; do not rely on memory or earlier excerpts.
   - **(B) Web research** — for claims about external libraries, languages, APIs, specs. Cite primary sources (official docs, the official repo); discard secondhand content that contradicts them.
   - **(C) Command / script execution** — when a check can settle a claim (e.g., `--version`, `--help`, a focused test, a one-liner). Read-only commands run without asking. Anything with a side effect (writes/deletes, git mutations, network calls with effects, sudo) needs the user's approval for each run: STOP and ask first. Auto mode does not waive this.
   - **(D) Other means** — type checks, linters, dry-runs, sandbox repros. Same approval gate as (C).

3. **Record evidence** for every claim: file:line, URL, or `command` + output snippet — specific enough that the user can re-verify independently.

4. **Classify each claim**: `Verified`, `Refuted` (with the corrected fact), or `Unverified` (with the reason — inaccessible source, denied approval, no authoritative info, etc.). Never silently mark an unchecked claim as Verified; when in doubt, classify as `Unverified` and explain.

5. **Rewrite the original output** incorporating refutations and unverified flags. This rewritten version is the primary deliverable.

## Output Format

### Corrected Output

> Rewrite the original assistant output with all refuted claims fixed in place. Preserve the original's structure, voice, and level of detail as much as possible — only change what evidence requires changing. For any `Unverified` claim that remains, mark it inline with `[unverified: <one-line reason>]` so the reader sees uncertainty in context. If the original was fully correct, restate it verbatim and say "no changes" under Changes.

### Changes

> Bulleted list of every modification made above versus the original. Each bullet: what changed, why, and the evidence (file:line / URL / command). Group as `Refuted` (corrections) and `Unverified` (uncertainty added). If empty, write `- None — original output was fully verified.`

### Verification Log

> One row per claim. Compact table:
>
> | # | Claim (short) | Method | Evidence | Result |
> |---|---------------|--------|----------|--------|
> | 1 | ...           | A/B/C/D | `file:line` or URL or `cmd` | Verified / Refuted / Unverified |

### Pending Approvals

> List any verification step skipped because it required user approval and was not granted, or risky checks worth running next. Format: `- <what to run> — <what it would settle>`. If none, write `- None`.


---
description: Check whether a change, a design, or a requirement is more complex than its goal needs. Counts what it leaves people to carry after it ships, traces that to the requirement behind it, and looks for a ready-made solution to that requirement. Reports alternatives and questions; edits and posts nothing.
argument-hint: [target: PR URL, diff range, path, design doc, or a requirement in words (defaults to the current diff)]
disable-model-invocation: true
---

# complexity-review

Judge whether the target costs more to own than its goal warrants, and say what would make it cheaper. Write the result in Japanese.

## Target

$ARGUMENTS

Without an argument, use `git diff HEAD` and, on a branch other than the default branch, the commits not yet on it. A design doc or a requirement stated in words is reviewed the same way: count what it would create.

Read everything available before judging: the description, linked issues, the diff, and the code and configuration around it. Do not edit files, post anywhere, or run the code under review.

## Principle

Start from the assumption that this requirement is not special. A common requirement already has a solution, in the platform, the language, the framework, or the organization's existing systems. So a complex answer to a common requirement is suspect, and every departure from the default way needs a requirement that forces it.

The cost to examine is what people carry after the change ships, not the effort of writing it. The author pays the writing cost once, and it is close to nothing when the code is generated. The carrying cost falls on other people later, and nobody writes it down. Look closely at that side. The benefit side needs one plain sentence.

## 1. Count

State the goal in one sentence, then count what the target adds.

| Layer | Unit | Weight |
|---|---|---|
| Design | Mechanism: something that runs on its own (service, job, function, cron, workflow), holds data (table, bucket, cache, copy), or is a credential or permission (token, key, role). A library or an internal module is not one. | The number of these it cannot answer by reusing what exists: authentication, data, security, monitoring, owner, updates, cost |
| Design | Human obligation: something a person must remember or do. Implicit or written in a runbook counts the same; writing it down does not remove it. | Heavy when breaking it fails silently, or when following it takes judgment |
| Code | Special cases, departures from the language's best practice or the codebase's conventions, and code that must know unusually much about other code | How much a reader has to supply that is not in front of them |

Silent obligations do not announce themselves. Look for them here:

| Cue | Example | Ask |
|---|---|---|
| The same value or definition in two places | code and IaC, client and server, docs and code | Does anything fail when only one side changes? |
| A list that must be extended | adding a kind also needs an entry in a mapping elsewhere | Does a missing entry fall through a default branch? |
| An ordering assumption | migrate before deploy | Does the reverse order raise an error? |
| An expiry or a schedule | certificate or token lifetime, a periodic job | Does anything warn before expiry, or notice that the job did not run? |
| A copy and its source | cache, sync target, stored aggregate | Does anything detect drift? |
| A link made by a string | resource names, tags, environment variable names | Is it tied by a reference or a type? |
| A swallowed failure | log and continue, fall back to a default | Does the failure reach anyone? |
| A manual step | "run X after deploying" | What happens when it is skipped, and is that visible? |
| An implicit limit | row count, single instance, time zone | Does exceeding it raise an error? |

For each candidate ask two things: what happens when it is not followed, and what stops or reports that (a type, a constraint, a test, CI, an alert). With nothing to stop or report it, it is a silent obligation. Wording helps too: "remember to", "make sure", "when you change X also", "manually" mark silent obligations, and "as needed", "if appropriate", "depending on" mark ones that take judgment.

When nothing counted stands out against the goal, say so and stop. No finding is a valid result.

## 2. Trace to the root

Link the counted items by "why is this needed": the reconciliation job exists because there is a copy, the copy exists because lookups must not depend on the vendor. A root is an item whose reason is not another counted item. With several roots, start from the one whose removal takes the most with it.

Use what you can read. What you cannot determine becomes a question in the report, not a guess.

## 3. Classify the root

- **Nothing behind it**: it was only a choice. Propose the default from the table below.
- **A requirement behind it**: go to step 4.

| Component | Justified when | Default without it |
|---|---|---|
| Copy of existing data | the source cannot serve reads on demand, or offers no way to search or aggregate | read the source directly |
| Two-way sync | both sides are edited and both must see the edits | one-way, or edit on one side only |
| Cache | the slowness or call cost is measured, and stale values are acceptable | read directly |
| Queue, async processing | the caller cannot wait, or failures must be isolated and retried | a synchronous call |
| Periodic job, long-running process | nothing can trigger it on request or on an event | compute on request, trigger on an event, do it by hand |
| New service | its deploy cadence, scaling, permission boundary, or owner differs from what exists | a module in an existing service |
| New kind of data store | a concrete query or volume the existing store cannot meet | a table in the existing store |
| New stored field | the source data is not kept, deriving is too slow, or the value must be frozen as history | derive it from existing data |
| Flag, mode | staged rollout or instant rollback is needed, and its removal is scheduled | keep one behavior |
| Configuration option | two or more different values are actually in use | a constant |
| Abstraction layer | two or more implementations exist | call the concrete implementation |
| Own authentication or credential | the existing identity system cannot cover the counterpart | the existing identity system |
| Own implementation | you can name the condition a ready-made one fails | the standard library, a managed service |
| Retry, fallback | failures are transient and repeating the operation is safe | return the failure |
| IaC, automation | runs times effort per run exceed the cost of keeping the mechanism, or reproducibility or audit is required | do it by hand |

A requirement is real when it comes as a number, an event that happened, a contract or regulation, or an existing second user or implementation. "Just in case", "this is how it is usually done", "to make it extensible", a pattern name alone, and "we will need it later" for something that can be added later are not requirements.

## 4. Generalize the requirement

Restate the root requirement without proper nouns: "mirror vendor X's invoices into our database so support can look them up" becomes "look up records held by an external service". Then estimate how many organizations have this requirement.

Pick the level of generality by asking whether the restated requirement could be a heading in a vendor's documentation. Too general and everything looks common; too specific and everything looks special.

## 5. Predict, then search

When the requirement is common, expect that a ready-made solution exists, and search for it: first the platform and framework already in use, then the organization's existing systems (the repository, its infrastructure definitions, organization code search), then the wider ecosystem.

Do not name a solution from memory. Confirm each candidate:

| Check | When it fails |
|---|---|
| The documentation page shows the feature exists and is neither deprecated nor a preview | drop the candidate |
| Each condition of the requirement, one at a time | name the condition it misses and ask whether that condition is needed |
| Limits: count, size, rate, region, pricing plan | state the limit in the finding |
| It fits the existing authentication, network, and permissions | count the mechanism it would add |
| Recounted by step 1, it adds less than the target does | drop the candidate |
| Behavior the target has and the candidate lacks | list it as what is lost |
| Migration of existing data or users | list it as a cost |

Write "not confirmed" for any check you could not make.

## 6. When nothing fits

In this order:

1. Restate the requirement differently and search again.
2. Find the condition that makes the requirement uncommon, and ask whether it is needed. In "look up the vendor's invoices even while the vendor is down", "even while the vendor is down" is that condition.
3. Accept that the requirement is uncommon. The complexity is necessary.

## 7. Weigh

Make two comparisons:

- **Against the current state**: is this worth doing at all?
- **Against the next cheaper option**: is it worth doing this way? The options, cheapest first: do nothing, do it by hand, put it on an existing mechanism, use a standard platform feature, write it the standard way of the language or framework, write a small piece of conventional code, build a new mechanism.

Between a mechanism and manual work, compare the cost of keeping the mechanism (the seven items in step 1) with runs times effort per run. Leave the effort of writing it out of the comparison.

Preparing for the future counts as a benefit only for what is hard to add later:

- the shape of stored data: schema, keys, identifier scheme, granularity
- information not being recorded: history, audit log, timestamps
- public interfaces: API, event format, CLI, configuration file format
- identifiers and URLs handed to outside parties
- permission and tenant boundaries, data location
- uniqueness and integrity constraints
- encryption and key scheme

Abstraction layers, configuration options, caches, async processing, generalization, performance tuning, and plugin mechanisms can be added when they are needed, so the future does not justify them.

## Report

Keep it short, in Japanese:

- **数えたもの**: the goal in one sentence, then the mechanisms, heavy obligations, and code-layer items counted, one line each with `file:line` where there is one
- **指摘**: ordered by how much each removes. Each is one of three kinds:
  - `代替`: the same benefit is available with less. Give the alternative, what disappears, what is lost, and how it was confirmed (the documentation URL or the `file:line` of the existing mechanism).
  - `釣り合い`: even the cheapest way costs more than the benefit. Give what is added, the benefit in one sentence, and the cheaper option (do nothing, weaken the requirement, do it by hand).
  - `質問`: whether a condition of the requirement is real cannot be determined. Give the question, and what becomes unnecessary if the answer is no.
- **確認できなかったこと**: what was not checked and why

When there is no finding, say in a line or two what was counted and why it is proportionate.

Whether to raise a finding with the author, when to raise it, and what reworking would cost are the user's decisions. Do not weigh them, and do not drop a finding because of them.

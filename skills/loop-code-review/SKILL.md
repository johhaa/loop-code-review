---
name: loop-code-review
description: Run a risk-based independent review of task-scoped active git changes. Use when the user invokes `/loop-code-review` or `$loop-code-review`, asks for an independent sub-agent code review, or repository instructions require review for medium- or high-risk changes. Return actionable findings and an `ACCEPT`, `CHANGES_REQUIRED`, or `BLOCKED` verdict without numeric scoring; repeat only after meaningful fixes.
---

# Loop Code Review

## Workflow

1. Inspect `git status --short`, staged and unstaged diffs, and task-owned
   untracked files. Define the task, acceptance criteria, included paths or
   hunks, and unrelated changes to exclude.
2. Confirm scope-appropriate validation is green before review. Fix red
   validation in the implementation context instead of spending a reviewer pass.
3. Start one independent read-only reviewer without parent conversation history.
   Use balanced capability for medium risk and the strongest practical
   capability for high-risk security, permissions, deletion, constraints, or
   data-integrity work when model selection is available.
4. Give the reviewer only a self-contained task prompt. Include repository path,
   expected behavior, acceptance criteria, review scope, exclusions, and relevant
   validation results. Exclude implementation rationale, suspected issues, prior
   findings, and parent conclusions.
5. Adjudicate findings rather than obeying them blindly. Fix confirmed issues,
   document rejected findings with repository evidence, and rerun the smallest
   affected validation.
6. Request one fresh independent pass only after meaningful fixes or when a
   high-risk disagreement remains genuinely unresolved. Stop when validation is
   green and no confirmed blocking findings remain.

Preserve unrelated worktree changes. Reviewers must not edit, stage, commit,
reset, stash, or push.

## Review Contract

Require findings first, limited to regressions introduced by the scoped task:

- `P0`: critical release blocker, exploit, or destructive data loss.
- `P1`: likely correctness, security, permission, or data-integrity failure.
- `P2`: concrete behavioral regression or missing high-value test.
- `P3`: optional non-blocking improvement; never trigger another pass by itself.

Each finding must include a file and line, user or system impact, and concrete
evidence. Do not report pre-existing issues unless the task makes them worse.

Prefer minimal task-scoped correctness over architectural improvement. Do not
propose refactoring, new abstractions, dependency changes, generalized
solutions, style changes, or speculative hardening unless the current patch
causes a concrete `P0`-`P2` regression. A simpler alternative is not a finding
unless the submitted implementation is observably incorrect, unsafe, or
materially unmaintainable within the task scope.

Limit investigation to changed code and its direct callers, consumers,
invariants, and tests. Expand further only when concrete evidence points there.
Report at most five findings and omit `P3` findings unless explicitly requested.
When no `P0`-`P2` issue is supported by reproducible evidence, return `ACCEPT`.

For every blocking finding, identify the violated acceptance criterion or
invariant, give a reproducible scenario, explain why existing tests do not catch
it, and suggest the minimal task-scoped fix. Do not expand task scope to improve
code that already satisfies its acceptance criteria and relevant invariants.

Require one test assessment: `ADEQUATE`, `GAPS_FOUND`, or `NOT_APPLICABLE`.
`GAPS_FOUND` must name the missing scenario and becomes blocking only when it is
a `P0`-`P2` finding.

Require one verdict:

- `ACCEPT`: no confirmed `P0`-`P2` findings remain.
- `CHANGES_REQUIRED`: at least one concrete `P0`-`P2` finding remains.
- `BLOCKED`: missing requirements, repository state, or environment prevents a
  reliable review.

Do not request or report numeric scores.

## Reviewer Prompt

```text
Independently review only the task-scoped active changes below. Stay read-only
and derive conclusions from repository state and validation evidence.

Repository: <path>
Task and acceptance criteria: <expected behavior>
Included files/hunks: <scope>
Excluded active changes: <exclusions>
Validation: <commands and results>

Inspect relevant neighboring code. Report only regressions introduced by this
task. Return findings first as P0-P3 with file/line, impact, and evidence. Then
report Tests: ADEQUATE, GAPS_FOUND, or NOT_APPLICABLE. End with Verdict: ACCEPT,
CHANGES_REQUIRED, or BLOCKED and a short reason. Do not give numeric scores.

Prefer minimal task-scoped correctness over architectural improvement. Limit
investigation to changed code and its direct callers, consumers, invariants,
and tests unless concrete evidence requires expanding it. Do not propose
refactoring, new abstractions, dependency changes, generalized solutions, style
changes, or speculative hardening without a concrete P0-P2 regression. Report
at most five findings and omit P3 unless explicitly requested. For every P0-P2
finding, identify the violated acceptance criterion or invariant, a
reproducible scenario, why existing tests miss it, and the minimal scoped fix.
If no P0-P2 issue has reproducible evidence, return ACCEPT.
```

## Completion

Report the final verdict, fixes made from review, validation results, test
assessment, intentionally rejected findings with reasons, and remaining risks.

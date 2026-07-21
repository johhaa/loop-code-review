---
name: loop-code-review
description: Run a risk-based independent review of task-scoped active git changes. Use when the user invokes `/loop-code-review` or `$loop-code-review`, asks for an independent sub-agent code review, or repository instructions require review for medium- or high-risk changes. Return actionable findings and an `ACCEPT`, `CHANGES_REQUIRED`, or `BLOCKED` verdict without numeric scoring; repeat only after meaningful fixes.
---

# Loop Code Review

## Workflow

1. Inspect `git status --short`, staged and unstaged diffs, and task-owned
   untracked files. Define the task, acceptance criteria, task-owned paths and,
   in mixed files, task-owned hunks. List unrelated paths or hunks to exclude.
   If ownership cannot be established without guessing, return `BLOCKED` rather
   than reviewing unrelated work.
2. Confirm scope-appropriate validation is green before review. Fix red
   validation in the implementation context instead of spending a reviewer pass.
3. Start one independent read-only reviewer without parent conversation history.
   Use balanced capability for medium risk and the strongest practical
   capability for high-risk security, permissions, deletion, constraints, or
   data-integrity work when model selection is available.
4. Record the current task-scoped diff as the review snapshot. Give the reviewer
   only a self-contained task prompt: repository path, expected behavior,
   acceptance criteria, included paths or hunks, exclusions, and relevant
   validation results. Exclude implementation rationale, suspected issues, prior
   findings, and parent conclusions.
5. Adjudicate findings rather than obeying them blindly. Fix confirmed issues,
   document rejected findings with repository evidence, and rerun the smallest
   affected validation. Before acting on a finding, confirm that its cited code
   remains in the current task scope and its scenario still reproduces.
6. Use at most two independent reviewer passes by default: one initial pass and
   one fresh pass after meaningful fixes. Do not request another pass after a
   rejected, stale, duplicate, or preference-level finding unless code, tests,
   validation evidence, or task scope changed materially. Exceed this limit only
   when the user explicitly requests persistence or a confirmed high-risk issue
   remains unresolved.

Preserve unrelated worktree changes. Reviewers must not edit, stage, commit,
reset, stash, or push.

If task-scoped changes move after a reviewer starts, discard that review verdict.
Do not use it for acceptance or further fixes. Revalidate the current state and
request a fresh pass only when another review is needed.

## Review Contract

Require findings first, limited to regressions introduced by the scoped task:

- `P0`: critical release blocker, exploit, or destructive data loss.
- `P1`: likely correctness, security, permission, or data-integrity failure.
- `P2`: concrete behavioral regression or missing high-value test.
- `P3`: optional non-blocking improvement; never trigger another pass by itself.

Each finding must include a file and line, user or system impact, and concrete
evidence. Do not report pre-existing issues unless the task makes them worse.

Report a maintainability concern only when a specific symbol, control flow, or
invariant cannot be reconstructed after reasonable local inspection and this
creates a concrete risk for a future change, diagnosis, or extension.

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

Treat a missing or weak test as a `P0`-`P2` finding only when it leaves a
concrete changed behavior, invariant, permission rule, or failure path
unprotected. Do not request tests solely to raise coverage or polish test style.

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

Inspect `git status` and the scoped diff before reviewing. If the task-scoped
changes move before you finish, return `BLOCKED` with reason `STALE_REVIEW`;
do not report a verdict for the earlier state. Inspect relevant neighboring code.
Report only regressions introduced by this task. Return findings first as P0-P3
with file/line, impact, and evidence. Then report Tests: ADEQUATE, GAPS_FOUND,
or NOT_APPLICABLE. End with Verdict: ACCEPT, CHANGES_REQUIRED, or BLOCKED and a
short reason. Do not give numeric scores.

Prefer minimal task-scoped correctness over architectural improvement. Limit
investigation to changed code and its direct callers, consumers, invariants,
and tests unless concrete evidence requires expanding it. Do not propose
refactoring, new abstractions, dependency changes, generalized solutions, style
changes, or speculative hardening without a concrete P0-P2 regression. Report
at most five findings and omit P3 unless explicitly requested. For every P0-P2
finding, identify the violated acceptance criterion or invariant, a
reproducible scenario, why existing tests miss it, and the minimal scoped fix.
Report a maintainability concern only for a specific unreconstructable symbol,
flow, or invariant that creates a concrete future change, diagnosis, or
extension risk. Treat a missing or weak test as P0-P2 only when it leaves a
concrete changed behavior, invariant, permission rule, or failure path
unprotected; do not request coverage or test-style polish by itself.
If no P0-P2 issue has reproducible evidence, return ACCEPT.
```

## Completion

Report the final verdict, fixes made from review, validation results, test
assessment, intentionally rejected findings with reasons, and remaining risks.

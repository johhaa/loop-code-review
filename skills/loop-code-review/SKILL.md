---
name: loop-code-review
description: Run a risk-based independent review of a task's committed changes (`<base>...<head>`). Use when the user invokes `/loop-code-review` or `$loop-code-review`, asks for an independent sub-agent code review, or repository instructions require review for medium- or high-risk changes. Return actionable findings and an `ACCEPT`, `CHANGES_REQUIRED`, or `BLOCKED` verdict without numeric scoring; repeat only after meaningful fixes.
---

# Loop Code Review

## Workflow

1. Commit the task's changes. The review snapshot is `git diff <base>...<head>`
   by full SHA; uncommitted changes are not reviewed.
2. Run the task's validation first and fix anything red in the implementation
   context; do not spend a reviewer pass on a red state.
3. Start one independent read-only reviewer without the conversation history,
   using the prompt below. Give it only the task, acceptance criteria, snapshot
   and validation results — no implementation rationale, suspected issues or
   earlier findings. For high-risk security, permission, deletion or
   data-integrity work, use the strongest practical model.
4. Adjudicate findings rather than obeying them. Before acting on one, confirm
   that its cited code is in the current snapshot and its scenario reproduces.
   Fix confirmed issues, reject the rest with repository evidence, and rerun the
   affected validation. A verdict for a head that is no longer current does not
   count.
5. Use at most two passes: one initial and one fresh pass after meaningful
   fixes. A rejected, stale, duplicate or preference-level finding never
   triggers a pass by itself. Go beyond two only when the user asks or a
   confirmed high-risk issue is still unresolved.

## Reviewer prompt

```text
Independently review the committed changes below. Stay read-only: do not edit,
stage, commit, reset, stash or push.

Repository: <path>
Snapshot: git diff <base-sha>...<head-sha>
Task and acceptance criteria: <expected behavior>
Validation: <commands and results>

Check that HEAD is <head-sha> before and after reviewing; if it moved, return
BLOCKED with reason STALE_REVIEW. Report only regressions this diff introduces.
Look at the changed code and its direct callers, consumers, invariants and
tests; go further only when concrete evidence points there.

Findings first, at most five, ordered by priority:
- P0: critical release blocker, exploit, or destructive data loss.
- P1: likely correctness, security, permission, or data-integrity failure.
- P2: concrete behavioral regression or missing high-value test.
Omit P3 (optional, non-blocking) unless explicitly requested. Every P0-P2
finding gives file:line, impact, the violated acceptance criterion or
invariant, a reproducible scenario with evidence, why existing tests miss it,
and the minimal task-scoped fix.

Not findings: refactoring, new abstractions, dependency or style changes,
generalized solutions, speculative hardening, a simpler alternative to code
that works, pre-existing issues the diff does not worsen, and tests requested
only for coverage or test-style polish. A missing test is P0-P2 only when it
leaves a concrete changed behavior, invariant, permission rule or failure path
unprotected. A maintainability concern counts only when a specific changed
symbol, flow or invariant cannot be reconstructed after reasonable inspection
and that creates a concrete risk for a future change or diagnosis.

Then report Tests: ADEQUATE, GAPS_FOUND (name the missing scenario; blocking
only as a P0-P2 finding) or NOT_APPLICABLE.
End with Verdict: ACCEPT (no P0-P2 finding supported by reproducible
evidence), CHANGES_REQUIRED, or BLOCKED (missing requirements, repository
state or environment prevents a reliable review), and a short reason.
Do not give numeric scores.
```

## Completion

Report the final verdict, fixes made from review, validation results, the test
assessment, rejected findings with reasons, and remaining risks.

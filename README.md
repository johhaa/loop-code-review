# Loop Code Review

An independent, evidence-based code review skill for Codex and Claude Code that
stays inside the task scope and rejects speculative refactoring.

It reviews a task's committed changes (`<base>...<head>` by SHA) with a fresh
read-only agent, requires concrete evidence for blocking findings, and returns
one of three verdicts: `ACCEPT`, `CHANGES_REQUIRED`, or `BLOCKED`.

## Why

Code-review agents can drift into architectural redesign, style preferences,
and unrelated neighboring code. This skill keeps review focused on regressions
introduced by the current task:

- validates the task before spending a reviewer pass;
- isolates the reviewer from implementation rationale and prior conclusions;
- pins the review to exact commits, so a stale verdict is easy to detect;
- limits investigation to changed code and its direct relationships;
- requires reproducible evidence for `P0`-`P2` findings;
- omits non-blocking `P3` suggestions unless explicitly requested;
- caps each pass at five findings;
- repeats review only after meaningful fixes or an unresolved high-risk issue.

## Install

```bash
git clone https://github.com/johhaa/loop-code-review.git
mkdir -p ~/.codex/skills
cp -R loop-code-review/skills/loop-code-review ~/.codex/skills/
```

For Claude Code, link the same folder:

```bash
mkdir -p ~/.claude/skills
ln -s ~/.codex/skills/loop-code-review ~/.claude/skills/loop-code-review
```

## Use

Invoke `$loop-code-review` in Codex or `/loop-code-review` in Claude Code, or
ask for an independent review of the task's commits. The skill is designed for
medium- and high-risk work that requires an independent pass.

## Review output

Each confirmed finding includes its priority, file and line, impact, evidence,
violated acceptance criterion or invariant, reproducible scenario, test gap,
and the smallest task-scoped fix.

The final result includes:

- findings ordered from `P0` to `P2`;
- test assessment: `ADEQUATE`, `GAPS_FOUND`, or `NOT_APPLICABLE`;
- verdict: `ACCEPT`, `CHANGES_REQUIRED`, or `BLOCKED`.

Numeric scores are intentionally excluded.

## Evaluation cases

[`evals/cases.json`](evals/cases.json) defines expected decisions for stale
reviews, uncommitted changes, insufficient evidence, test gaps, pass limits,
and high-risk exceptions.

## License

MIT

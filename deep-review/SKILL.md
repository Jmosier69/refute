---
name: deep-review
description: Multi-angle code review that adapts to what is being reviewed — a mid-flight worktree increment, a full PR before production, a merge-window integration sweep, or a security-only pass. Findings are scored, adversarially refuted, and reported to the native review UI. Use when the user asks to review changes, review a PR, sweep the codebase for integration drift, or run a security review.
argument-hint: "[--pr [N]] [--sweep [--since <ref|date>]] [--security] [--fix] [--min-impact critical|high|medium|medium-low|low]"
---

# Deep Review

One review command, four modes. Absorbs the strongest parts of six prior review skills; see
`DESIGN.md` for what came from where and why.

<HARD-RULES>

1. **Never spawn Fable.** Not at any tier, not under any flag. When a finding warrants a stronger
   independent read, STOP and print the escalation block (§9). The operator invokes Fable
   themselves, in a fresh context.
2. **Never block a merge.** This command is advisory. It may emit a verdict; it may not act on one.
3. **Never auto-fix without re-reviewing the fix.** A fix for a review finding is not pre-vetted.
4. **Agents are read-only.** Parallel agents share one worktree — a writing agent corrupts the
   others' view.

</HARD-RULES>

## 1. Resolve mode and base ref

| Invocation | Mode | Base |
|---|---|---|
| `/deep-review` | **A** — increment | `git merge-base origin/main HEAD`, includes uncommitted |
| `/deep-review --pr [N]` | **B** — pre-prod gate | `origin/main` (three-dot) |
| `/deep-review --sweep [--since X]` | **C** — integration sweep | union diff of merges since marker |
| `/deep-review --security` | **D** — security-only | any of the above scopes |

**Always resolve `origin/main`, never local `main`** — a stale local main silently corrupts the
diff base. Run `git fetch origin` first. For Mode B, cross-check the computed base against
`gh pr view <N> --json baseRefName,baseRefOid`; if they disagree, trust `gh` and say so.

For Mode C, read the marker from `<REVIEWS>/state.json` (see §10). If absent, default `--since`
to the last merge commit on `origin/main` and say which ref you chose.

**Fail fast, before spawning anything:** confirm the ref resolves (`git rev-parse`), confirm the
diff is non-empty, confirm the working tree state matches the mode. A bad ref must fail here, not
inside fourteen sub-agents.

**Commit or stash first.** If Mode A has uncommitted changes, note that agents will read the
working tree and must not write to it. If the tree is dirty in Modes B/C, stop and ask.

## 2. Gather context

Read, and pass to every angle agent:

- `CLAUDE.md`, `docs/CLAUDE.md`, `CONTEXT.md`, `docs/adr/`, any `CODING_STANDARDS.md` / `CONTRIBUTING.md`
- The project memory dir, if one exists for this project — as **suppressors** and **detectors** (§8)
- `<REVIEWS>/dismissals.json` — findings already rejected (§10)
- The spec (§3)

**Context isolation:** each agent receives crafted context only — the diff, the standards, its own
brief. Never your session history. You are the coordinator; do not review the diff inline, or you
burn the context needed to drive the pipeline.

## 3. Find the spec — three-way, and ASK if not found

Discovery order:

1. **Issue tracker** — check every connected issue-tracker MCP server (Jira, Linear, ClickUp,
   Asana, GitHub Issues, etc.) for a ticket referenced in the branch name or commit messages. If
   exactly one produces a match, use it silently. If more than one matches, or none clearly does,
   ask which to use. If a repo-specific tracker doc exists (e.g. `docs/agents/issue-tracker.md`),
   follow it.
2. **`docs/specs/`** — match the branch or ticket series
3. **PR body** (`gh pr view --json body`)

**If none is found, STOP and ask the operator where the spec is.** Do not silently skip the axis
and do not infer requirements from a stale document.

The spec drives three distinct questions. Keep them distinct:

| Question | Angle |
|---|---|
| Does the code do what the ticket asked? | `spec-conformance` |
| Did the ticket ask for **enough to be usable**? | `slice-completeness` |
| Does every hunk trace to the task at all? | `collateral` |

## 4. Select angles (applicability gating)

Run every applicable angle. Skip what cannot apply — do not run the contracts angle when no types
changed.

| Angle | Model | Runs when |
|---|---|---|
| `correctness` — logic errors, silent failures | Opus | any code change |
| `concurrency` — races, TOCTOU, check-then-act, missing locks | Opus | shared state, async, transactions, caches |
| `security` — OWASP Top 10 | Opus | any code or config change |
| `contracts` — types, invariants, API shape, data modeling | Opus | types/API/schema touched |
| `test-coverage` + **hollow-test detector** | Opus | code or test files touched |
| `spec-conformance` | Opus | always |
| `slice-completeness` | Opus | always |
| `collateral` | Opus | always |
| `quality` — maintainability + Fowler smell baseline | Sonnet | any code change |
| `error-handling` — swallowed exceptions, async errors, broad catch | Sonnet | any code change |
| `boundaries` — null/empty, off-by-one, numeric limits | Sonnet | any code change |
| `performance` — N+1, hot paths, unbounded memory | Sonnet | queries, loops, hot paths |
| `removal` — dead code, stale flags, feature-flagged-off branches | Sonnet | any change |
| `historical-context` — `git blame` on changed lines | Sonnet | high complexity, or churn-heavy files |

**Mode C swaps:** drop `historical-context` (everything is recent, so blame is noise). Add
`cross-pr-drift` (Opus), `duplicate-arrival` (Opus), `seam-consistency` (Opus),
`flag-accumulation` (Sonnet). See `references/mode-c-angles.md`.

**Mode D:** run only `security`, `concurrency`, and `contracts`, at maximum depth. See
`references/security-owasp.md`.

Angle briefs, including the Fowler baseline and the hollow-test procedure, are in
`references/angles.md`. Every angle brief ends with the same requirement:

> Every finding MUST include a concrete failure scenario: specific inputs or state → the wrong
> output, crash, or corruption that results. A finding you cannot make concrete is not a finding.

## 5. Fan out

Spawn all applicable angle agents **in parallel, in a single message**, using the models in the
table above. Each gets: the diff command, the commit list, the standards sources, the suppressor
and detector lists, the spec, and its own brief. Each returns a structured finding list.

Agents are **read-only**. State this in every brief.

## 6. Score — confidence × impact

For each raw finding, spawn a **Sonnet** scorer. It returns two integers.

**Confidence (0–100)** — is this real, or a false positive?
`0` refuted on light scrutiny or pre-existing · `25` unverified, might be real · `50` verified real
but possibly a nitpick · `75` double-checked, will be hit in practice · `100` certain and frequent.

**Impact (0–100)** — what happens if it ships?
`0–20` style · `21–40` maintainability, no functional effect · `41–60` edge-case errors or
degradation · `61–80` breaks core features or corrupts data under normal use · `81–100` runtime
failure, data loss, crash, or security breach.

Apply two filters, in order:

**(a) Mode floor** — drop anything below the mode's minimum impact:

| Mode | Floor |
|---|---|
| A increment | medium (41) |
| B pre-prod | medium-low (21) |
| C sweep | high (61) |
| D security | low (0) |

`--min-impact` overrides the floor. Its five values map to the impact bands below:
`critical` 81 · `high` 61 · `medium` 41 · `medium-low` 21 · `low` 0.

**(b) Progressive confidence** — higher impact needs less confidence:

| Impact | Min confidence |
|---|---|
| 81–100 | 50 |
| 61–80 | 65 |
| 41–60 | 75 |
| 21–40 | 85 |
| 0–20 | 95 |

**Floor exemptions** — these bypass filter (a) entirely, though not (b):
- `collateral` findings that are **deletions or value-reverts**
- `slice-completeness` findings — a missing layer

Both are findings whose real cost is invisible in the diff.

**Never report** (the false-positive catalogue):
- pre-existing issues in unchanged code
- anything a linter, type checker, or compiler catches — assume CI runs
- pedantry a senior engineer would not raise
- issues explicitly silenced in code (lint-ignore comments)
- changes that are plainly intentional and part of the broader task
- anything in `dismissals.json` (§10)

## 7. Refute

For each survivor, spawn an **Opus** refuter. Give it the **claim only** — never the finder's
reasoning — plus the diff hunk and the repo standards. Brief:

> Try to refute this finding. Default to refuted if uncertain. Report `refuted: true|false` with
> reasoning, and whether the stated failure scenario actually reproduces.

`refuted: false` → **CONFIRMED**. Uncertain or split → **PLAUSIBLE**. `refuted: true` → dropped.

Finder and refuter share a model, so their errors correlate; independence here comes from
isolation, not diversity. Treat PLAUSIBLE as genuinely uncertain.

## 8. Suppressors and detectors

From the project memory dir:

**Suppressors** — known non-issues. Do not report. Known cases: the 3 argv-dependent test failures
in any worktree whose path contains a space (environmental, never a regression), and any
pre-existing test failure already on `main` before the change under review.

> **Verify before silencing.** Memory records what was true when written. Confirm the observed
> failure is actually the known one — same test, same cause — before suppressing. A new failure in
> a known-flaky file must not be waved through.

**Detectors** — repo-specific checks derived from past failures: hollow tests, Blade `@if` needing
a non-word boundary, Blade comments inside `@php`, `x-data` comment double-quotes, Alpine duplicate
`:key`, phrase-inside-phrase matching, per-column seed fingerprints, `queue_jobs` vs Laravel's
`jobs` table.

## 9. Report

Emit findings with `ReportFindings` to the native review UI.

**Preserve axis separation.** Spec-side categories (`spec-conformance`, `slice-completeness`,
`collateral`) are never merged or re-ranked against the standards-side categories. Rank within
each axis. Report counts per axis in the summary, so a clean standards pass cannot visually bury
a wrong-feature fail.

Alongside the findings, state:

- **Areas not covered** — angles skipped by gating, files too large to review, anything you could
  not verify. A clean review that does not say what it skipped is not a clean review.
- **Mode B only:** an advisory verdict. `NOT RECOMMENDED FOR MERGE` if any CONFIRMED finding scores
  impact ≥ 81. Advisory — take no action on it.

### Escalation — never auto-invoked

If any of these hold, append the escalation block and **stop**:

- a contested finding (PLAUSIBLE) with impact ≥ 61
- any impact ≥ 81 CONFIRMED finding at the Mode B gate
- a Mode C `cross-pr-drift` or `seam-consistency` finding

```
## Escalate — recommend a fresh Fable session

N findings warrant a deeper independent read. Nothing has been invoked.
To run it yourself:

  claude --model fable
  > Review this contested finding in a fresh context:
    [file:line · claim · both verdicts · diff hunk]
```

## 10. Persist

`<REVIEWS>` = `~/.claude/projects/<project-slug>/reviews/` — **outside the repo, never committed.**
A findings history inside the codebase travels to GitHub and is a roadmap for anyone with read
access.

```
<REVIEWS>/
  YYYY-MM-DD-<mode>-<ref>.md   full findings, scores, verdicts
  dismissals.json               finding fingerprint → decision + reason
  state.json                    last sweep ref + timestamp
```

Fingerprint a finding as `sha1(category + file + normalized-claim)` so it survives line drift.

- Check `dismissals.json` **before** scoring — a dismissed finding never reaches the refuter.
- After reporting, offer to record dismissals for anything the operator rejects.
- A finding dismissed 3+ times may be proposed as a standing suppressor — subject to §8's
  verify-before-silencing rule.
- Mode C writes `state.json` on completion.

## 11. Fix — Modes A and B only

`--fix` is rejected in Modes C and D. Mass-fixing without a bounded diff has too large a blast
radius, and a plausible-looking security fix can still be exploitable.

```
CONFIRMED findings only — PLAUSIBLE is never auto-fixed
   ↓ apply (Opus)
   ↓ re-review the FIX DIFF ONLY, through `correctness` + the angle that raised it (Opus)
   ↓ fix introduced a new CONFIRMED finding? → revert that fix, report why
```

Report an outcome per finding: `fixed` · `reverted` · `skipped` · `no_change_needed`. Re-report
through `ReportFindings` with the `outcome` field set.

This loop exists because a fix for a review finding has shipped a new defect before. The fix is
not pre-vetted merely because it fixes something real.

## Model table

Change models here and nowhere else.

| Stage | Model |
|---|---|
| Reasoning angles | `opus` |
| Mechanical angles | `sonnet` |
| Scorer | `sonnet` — flip to `haiku` to cut cost at volume |
| Refuter | `opus` |
| Fix applier / fix re-reviewer | `opus` |
| **Fable** | **never** |

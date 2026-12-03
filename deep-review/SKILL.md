---
name: deep-review
description: Multi-angle code review that adapts to what is being reviewed — a mid-flight worktree increment, a full PR before production, a merge-window integration sweep, or a security-only pass. Findings are scored, adversarially refuted, widened to the same defect elsewhere in the codebase, and reported. Use when the user asks to review changes, review a PR, sweep the codebase for integration drift, or run a security review.
argument-hint: "[--pr [N]] [--sweep [--since <ref|date>]] [--security] [--fix] [--amplify|--no-amplify] [--min-impact critical|high|medium|medium-low|low]"
---

# Deep Review

One review command, four modes. This file is the procedure; the reason behind each rule is in
`DESIGN.md`.

<HARD-RULES>

1. **Never escalate on your own.** When a finding warrants a stronger independent read, STOP and
   print the escalation block (§10). The operator runs it themselves, in a fresh session.
2. **Never block a merge.** This command is advisory. It may emit a verdict; it may not act on one.
3. **Never auto-fix without re-reviewing the fix.** A fix for a review finding is not pre-vetted.
4. **Agents are read-only.** Parallel agents share one worktree — a writing agent corrupts the
   others' view. State this in every brief.

</HARD-RULES>

## Sub-agents

Every stage runs in sub-agents, started with whatever mechanism the host provides. **Never name or
choose a model** — a sub-agent runs on the host's default. Start the agents of one stage together,
in parallel where the host allows it.

You are the coordinator. Do not review the diff inline; that burns the context needed to drive the
pipeline. Each agent gets crafted context only, never your session history.

## 1. Resolve mode and base ref

| Invocation | Mode | Base |
|---|---|---|
| `/deep-review` | **A** — increment | `git merge-base origin/main HEAD`, includes uncommitted |
| `/deep-review --pr [N]` | **B** — pre-prod gate | `origin/main` (three-dot) |
| `/deep-review --sweep [--since X]` | **C** — integration sweep | union diff of merges since marker |
| `/deep-review --security` | **D** — security-only | any of the above scopes |

**Always resolve `origin/main`, never local `main`.** Run `git fetch origin` first. For Mode B,
cross-check the base against `gh pr view <N> --json baseRefName,baseRefOid`; if they disagree,
trust `gh` and say so.

For Mode C, read the marker from `<REVIEWS>/state.json` (§11). If absent, default `--since` to the
last merge commit on `origin/main` and say which ref you chose.

**Amplification (§8)** runs by default in Mode B only. `--amplify` enables it in Modes A, C, and D.
`--no-amplify` disables it in every mode, including the Mode A `--fix` path (§12), and beats
`--amplify` if both are passed.

**Fail fast, before spawning anything:** confirm the ref resolves (`git rev-parse`), the diff is
non-empty, and the working tree matches the mode. In Mode A, uncommitted changes are part of the
review. If the tree is dirty in Modes B/C, stop and ask.

## 2. Gather context — once

Collect:

- the diff command and the commit list
- paths of the repo's standards docs: `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `docs/adr/`, any
  `CODING_STANDARDS.md` / `CONTRIBUTING.md`
- suppressors and detectors from the host's project memory, if any (§9)
- the claims in `<REVIEWS>/dismissals.json` (§11)
- the spec (§3)

Write them **once** to a temp file outside the repo (`$TMPDIR/deep-review-<project-slug>/context.md`)
and give every agent that path. Never paste this context into each brief: it is the same text for
every agent, and repeating it is the largest avoidable cost in the run.

## 3. Find the spec — three-way, and ASK if not found

Discovery order:

1. **Issue tracker** — check every connected issue tracker (Jira, Linear, ClickUp, Asana, GitHub
   Issues, etc.) for a ticket referenced in the branch name or commit messages. Exactly one match:
   use it silently. More than one, or none clear: ask. If a repo-specific tracker doc exists (e.g.
   `docs/agents/issue-tracker.md`), follow it.
2. **`docs/specs/`** — match the branch or ticket series
3. **PR body** (`gh pr view --json body`)

**If none is found, STOP and ask the operator where the spec is.** Do not skip the axis and do not
infer requirements from a stale document.

The spec drives three distinct questions. Keep them distinct:

| Question | Angle |
|---|---|
| Does the code do what the ticket asked? | `spec-conformance` |
| Did the ticket ask for **enough to be usable**? | `slice-completeness` |
| Does every hunk trace to the task at all? | `collateral` |

## 4. Select angles (applicability gating)

Run every applicable angle, one sub-agent per angle. Skip what cannot apply.

| Angle | Runs when |
|---|---|
| `correctness` — logic errors, silent failures | any code change |
| `concurrency` — races, TOCTOU, check-then-act, missing locks | shared state, async, transactions, caches |
| `security` — OWASP Top 10 | any code or config change |
| `contracts` — types, invariants, API shape, data modeling | types/API/schema touched |
| `test-coverage` + **hollow-test detector** | code or test files touched |
| `spec-conformance` | always |
| `slice-completeness` | always |
| `collateral` | always |
| `quality` — maintainability + Fowler smell baseline | any code change |
| `error-handling` — swallowed exceptions, async errors, broad catch | any code change |
| `boundaries` — null/empty, off-by-one, numeric limits | any code change |
| `performance` — N+1, hot paths, unbounded memory | queries, loops, hot paths |
| `removal` — dead code, stale flags, feature-flagged-off branches | any change |
| `historical-context` — `git blame` on changed lines | high complexity, or churn-heavy files |

**Mode C swaps:** drop `historical-context`. Add `cross-pr-drift`, `duplicate-arrival`,
`seam-consistency`, `flag-accumulation` — see `references/mode-c-angles.md`.

**Mode D:** run only `security`, `concurrency`, and `contracts`, at maximum depth — see
`references/security-owasp.md`.

Angle briefs are in `references/angles.md`.

## 5. Fan out

Spawn all applicable angle agents together. Each brief is: the context file path (§2), the angle's
own brief from `references/angles.md`, and the output format at the top of that file. Each returns
a finding list.

Then, before scoring:

1. **Drop dismissed findings** — anything matching `dismissals.json` (§11), dismissed either way.
2. **Merge duplicates** — findings from different angles that name the same location and the same
   defect become one finding. Keep one category: a spec-side one (§10) if any angle raised it
   there, otherwise the first in §4 order.
3. **Number what remains.** Later stages refer to findings by number.

## 6. Score — confidence × impact

Spawn **one scorer** for the whole numbered list (split into batches of about 25 if longer). Give
it the context file path, the list, and the two scales below. It scores each finding independently
and returns one line per finding: `number confidence impact`. Nothing else.

**Confidence (0–100)** — is this real, or a false positive?
`0` refuted on light scrutiny, or pre-existing and unrelated to this change · `25` unverified,
might be real · `50` verified real but possibly a nitpick · `75` double-checked, will be hit in
practice · `100` certain and frequent.

**Never score a `sibling:` finding down for being pre-existing.** Out-of-diff is what a `sibling:`
finding (§8) *is*. Score it on whether the rule holds at the location it names.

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

`--min-impact` overrides the floor: `critical` 81 · `high` 61 · `medium` 41 · `medium-low` 21 ·
`low` 0.

**(b) Progressive confidence** — higher impact needs less confidence:

| Impact | Min confidence |
|---|---|
| 81–100 | 50 |
| 61–80 | 65 |
| 41–60 | 75 |
| 21–40 | 85 |
| 0–20 | 95 |

**Floor exemptions** — these bypass filter (a), though not (b):
- `collateral` findings that are **deletions or value-reverts**
- `slice-completeness` findings — a missing layer
- findings whose category is prefixed `sibling:` (§8)

The exemption is against the mode's **default** floor only. An explicit `--min-impact` binds on
every category, exemptions included.

**Never report** (the false-positive catalogue):
- pre-existing issues in unchanged code — **except** a sibling of a CONFIRMED finding, under the
  same restated rule (§8)
- anything a linter, type checker, or compiler catches — assume CI runs
- pedantry a senior engineer would not raise
- issues explicitly silenced in code (lint-ignore comments)
- changes that are plainly intentional and part of the broader task

## 7. Refute

Group the survivors **by file**, and spawn **one refuter per file** (at most 6 claims each; split a
longer group). Give it the **claims only** — each finding's number, location, claim, and stated
failure scenario — plus the standards paths. Never the finder's reasoning, the scores, or the
angle that raised it. The refuter reads the code itself: the diff hunk for a finding inside the
diff, the cited file and lines for a `sibling:` finding. Brief:

> Try to refute each finding below. Judge each on its own: one being true is not evidence for
> another. Default to refuted if uncertain. For each, return one line: its number,
> `refuted: true|false`, whether the stated failure scenario actually reproduces, and the reason
> in one or two sentences. You are read-only.

`refuted: false` → **CONFIRMED**. Uncertain → **PLAUSIBLE**. `refuted: true` → dropped.

Finder and refuter may run on the same model, so their errors can correlate; independence here
comes from isolation. Treat PLAUSIBLE as genuinely uncertain.

## 8. Amplify — widen the blast radius

On per §1. It also runs, narrowly, after an accepted fix in a run with no earlier amplification
pass (§12).

A CONFIRMED finding is **one instance of a rule**. For each CONFIRMED finding, spawn one
amplifier. It restates the defect as an abstract rule, then searches for other instances along six
axes — peer **fields**, **branches**, **callers**, **layers**, **claims**, **exclusions** — plus
precedent from repo history. The brief is `references/amplification.md`; give the agent that file,
the one finding, and the context file path. The brief enforces:

- **It never searches the literal text of the parent finding.**
- **It inspects every candidate before proposing it.**
- **Depth 1, cap 5.** A sibling never spawns its own amplifier, not even after being fixed.
  Disclose any truncation under "Areas not covered" (§10).
- **It stops on a dismissed rule.** If its restated rule strictly matches the stored `rule` of a
  `not-real` dismissal, it returns the rule and no siblings. List every such stop under "Areas not
  covered" with the rule it matched. `wont-fix` entries never invalidate a rule.

Siblings are **not** trusted for being siblings. Collect the siblings from every amplifier, **merge
any location two parents both surfaced** (report it once, naming both parents), then run the whole
set through §6 and §7 once — one scorer, refuters per file.

**Classify each sibling by location.** The coordinator holds the diff, so the coordinator makes
this call, not the amplifier:

| Location | Category | Treatment |
|---|---|---|
| **inside the diff** | its plain category, no prefix | an ordinary finding in every respect — counts toward the verdict, can escalate, is eligible for `--fix` |
| **outside the diff** | `sibling:<original-category>` | exempt from the mode floor (§6); the containment rules in §10 and §12 apply |

**"Inside the diff" means changed lines, not changed files.** A result is inside when its cited
location touches at least one line the diff **adds, modifies, or deletes** — for a deletion, the
position the removed lines occupied. A result in an untouched hunk of an edited file is
**outside**. "The diff" is whatever §1 resolved, which in Mode A includes uncommitted changes.

The `sibling:` prefix always means *out-of-diff*. §6's floor exemption and never-score-down rule,
§10's axis assignment, and §12's fix exclusion all key on it.

## 9. Suppressors and detectors

From the host's project memory, if any:

**Suppressors** — known non-issues. Do not report. The one that generalises to any repo: a test
failure that was already failing on `main` before the change under review.

> **Verify before silencing.** Memory records what was true when written. Confirm the observed
> failure is actually the known one — same test, same cause — before suppressing.

**Detectors** — repo-specific checks derived from past failures. Generic:

- **hollow tests** — green tests that prove nothing; procedure in `references/angles.md`

**Examples from my stack — replace these with your own.** Real quirks from Laravel/Blade/Alpine
work; they will not fire on your codebase: Blade `@if` needing a non-word boundary, Blade comments
inside `@php`, `x-data` comment double-quotes, Alpine duplicate `:key`.

## 10. Report

Report through the host's native review UI if it has one (in Claude Code, the `ReportFindings`
tool). Otherwise print a markdown report with the same content.

**Preserve axis separation.** Three axes, never merged or re-ranked against one another:

| Axis | Categories |
|---|---|
| spec-side | `spec-conformance`, `slice-completeness`, `collateral` |
| standards-side | every other angle in §4 |
| sibling | any category prefixed `sibling:` (§8) |

Rank within each axis and give counts per axis in the summary.

Every `sibling:` finding states its parent finding, the restated rule, the search axis that
surfaced it, and — explicitly — that it lies **outside the diff**. An amplifier result inside the
diff states its parent and rule too, but is otherwise reported as the ordinary finding it is.

Where the review UI has no field for these, encode them: the report axis rides in `category` as
the `sibling:` prefix, and parent, rule, and search axis open the finding's summary. Keep any
short label to the defect claim alone.

Alongside the findings, state:

- **Areas not covered** — angles skipped by gating, files too large to review, sibling candidates
  truncated at the cap, amplifiers that stopped on a dismissed rule (name the rule), anything you
  could not verify.
- **Mode B only:** an advisory verdict. `NOT RECOMMENDED FOR MERGE` if any CONFIRMED finding
  **inside the diff** scores impact ≥ 81, including an amplifier result that landed inside the
  diff. Take no action on it. A `sibling:` finding never drives the verdict: report one at impact
  ≥ 81 at the top of its own axis, and say plainly that it is not a reason to hold the merge.

### Escalation — never automatic

If any of these hold, append the escalation block and **stop**:

- a contested finding (PLAUSIBLE) with impact ≥ 61
- any impact ≥ 81 CONFIRMED finding **inside the diff** at the Mode B gate
- a Mode C `cross-pr-drift` or `seam-consistency` finding

A `sibling:` finding never triggers escalation.

```
## Escalate — recommend a fresh independent review

N findings warrant a deeper independent read. Nothing has been invoked.
To run it yourself, open a fresh session on the strongest model you have and paste:

  Review this contested finding in a fresh context:
  [file:line · claim · both verdicts · diff hunk]
```

## 11. Persist

`<REVIEWS>` = `~/.agents/reviews/<project-slug>/` — **outside the repo, never committed.** If a
reviews folder already exists at `~/.claude/projects/<project-slug>/reviews/`, keep using it.

```
<REVIEWS>/
  YYYY-MM-DD-<mode>-<ref>.md   full findings, scores, verdicts
  dismissals.json               fingerprint → { decision, reason, rule }
  state.json                    last sweep ref + timestamp
```

Fingerprint a finding as `sha1(category + file + normalized-claim)`, and **strip any `sibling:`
prefix from the category first**, so the same defect at the same location hashes the same however
it surfaced.

Each `dismissals.json` entry carries three fields:

| Field | Value |
|---|---|
| `decision` | `not-real` or `wont-fix` — never omit it |
| `reason` | free text |
| `rule` | the restated rule (§8) when this finding is a **parent** that went through amplification; `null` otherwise — including for every sibling |

- After reporting, offer to record dismissals for anything the operator rejects.
- **Type every dismissal.** `not-real` means the claim was wrong: its `rule` is thereafter invalid,
  and §8 refuses to amplify any restated rule matching it. `wont-fix` means the claim was right and
  the operator chose not to act: it suppresses that fingerprint only and leaves the rule available.
- **Do not invent a `rule`.** If no amplifier ran on the finding, write `rule: null`.
- **Only a parent's dismissal can invalidate a rule.** A dismissed sibling always stores
  `rule: null`.
- Dismissing a parent does **not** dismiss its siblings, and the reverse.
- A finding dismissed 3+ times may be proposed as a standing suppressor — subject to §9's
  verify-before-silencing rule.
- Mode C writes `state.json` on completion.

## 12. Fix — Modes A and B only

`--fix` is rejected in Modes C and D.

```
CONFIRMED findings INSIDE THE DIFF only
   — PLAUSIBLE is never auto-fixed, and neither is a sibling
   ↓ apply — one sub-agent, one fix at a time, never in parallel
   ↓ re-review the FIX DIFF ONLY, through `correctness` + the angle that raised each finding
     — one agent per angle, each result attributed to the fix it came from
   ↓ fix introduced a new CONFIRMED finding? → revert that fix, report why
   ↓ if §8 did not already run this pass: amplify the fixed finding (§8) — depth 1
```

**`sibling:` findings are never auto-fixed.** They sit outside the diff, and this section's whole
bound is the diff. Report them; the operator decides whether they become their own change. An
amplifier result that landed **inside** the diff carries no prefix and is fixed like any other
finding.

**Amplify each finding at most once per run.** Where §8 ran before reporting, the fix loop must
not repeat it. The fix-path amplification covers the one remaining case: a `--fix` run in which
nothing was amplified pre-report — in practice Mode A without `--amplify`. `--no-amplify`
suppresses it. Its results come after §10 and §11 have run: append them to the re-report and
persist them with the fix outcomes.

Report an outcome per finding: `fixed` · `reverted` · `skipped` · `no_change_needed`, through the
same surface as §10.

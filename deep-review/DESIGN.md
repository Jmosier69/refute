# /deep-review: design record

**Date:** 2026-08-02
**Status:** stable, in daily use
**Supersedes:** `code-review` (mattpocock), `code-review-and-quality` (addyosmani), and the ad-hoc use of `/code-review max`

## Why this exists

Six overlapping code-review skills were installed. Each carried one or two solid ideas
and a lot of redundancy. Worse, the disk skill named `code-review` was **shadowing the built-in
`/code-review max`** (the effort-tiered, ~10-angle binary review), silently downgrading every
review to a 2-agent run.

This command absorbs the best of all six into one adaptive review, and frees the `code-review`
name so the built-in works again. `/deep-review` and `/code-review max` now coexist.

## What was absorbed, and from where

| Idea | Source |
|---|---|
| Confidence × impact progressive gate | `review-local-changes` |
| Applicability gating (skip angles that don't apply) | `review-local-changes` |
| False-positive catalogue | `review-local-changes` |
| `historical-context` reviewer (git blame) | `review-local-changes` |
| Adversarial refutation → CONFIRMED / PLAUSIBLE | built-in `/code-review` |
| Mandatory concrete failure scenario | built-in `/code-review` |
| `ReportFindings` native UI | built-in `/code-review` |
| Spec-conformance axis | `code-review` (mattpocock) |
| Anti-reranking (never merge axes) | `code-review` (mattpocock) |
| Fowler smell baseline | `code-review` (mattpocock) |
| P0–P3 severity semantics | `code-review-expert` |
| Removal candidates / dead code | `code-review-expert` |
| "Areas not covered" disclosure | `code-review-expert` |
| Context isolation (reviewers never get session history) | `superpowers:requesting-code-review` |

## Net-new (not in any source skill)

These came out of the design conversation and address failures I'd actually hit.

**Vertical-slice completeness.** A ticket says "add design reset" and the agent ships routes,
controller, and tests, but no UI. The spec axis can't catch this, because the ticket never
asked for the UI either. This angle checks whether the change delivers a *usable* capability,
inferring the expected layers from how comparable features were built in this repo.

**Collateral / untraceable hunks.** Every hunk must trace back to the task. Deletions and
value-reverts outside the task's blast radius are flagged loudly even at low computed impact;
unrelated additions get a quiet mention. Asymmetric on purpose: a silent deletion is the one
that reaches production.

**Three-way spec checking.** Not code-vs-spec, but:
1. Does the code do what the ticket asked? (wrong feature, missing requirement)
2. Did the ticket ask for *enough to be usable*? (routes with no UI)
3. Does every hunk trace to the task at all? (the silently reverted field)

**Dismissal persistence.** A finding you reject stays rejected. Without it, every mid-flight
increment re-litigates findings already triaged, attacking the noise problem from the opposite
side to the confidence gate.

## Decisions and their reasons

**Report-only, never blocking.** Mode B emits an advisory verdict. A false positive must never
be able to block a good merge.

**Mode A's floor is stricter than Mode B's, on purpose.** Counter-intuitive at first glance: the
final pre-merge gate is the *looser* one. Mode A runs often, mid-flight, so it has to stay quiet or
it gets ignored; Mode B runs once, right before merge, so it can afford to surface more and let the
operator triage it in one sitting.

**Reports live outside the repo.** `~/.claude/projects/<project>/reviews/`. A committed findings
history travels to GitHub and is a roadmap for anyone with read access. Durability is worth
having; putting it in the codebase is not. Local-only does not defend against a compromised
laptop; it defends against repo read access, which is the actual threat described.

**Fable is never spawned.** Not as a sub-agent, not at any tier, not under any flag. When a
finding warrants a stronger independent read, the review **stops and prints a ready-to-paste
prompt** so you run Fable in a fresh context you control.

**Refuter is Opus, with independence by construction.** With Fable excluded, finder and refuter
share a model, so their errors correlate. Mitigated structurally: the refuter receives only the
*claim*, never the finder's reasoning, runs in a fresh context, and is instructed to default to
refuted when uncertain. Weaker than model diversity. Documented rather than hidden.

**Fixed model table, no runtime overrides.** One table at the top of the skill. Retuning happens
in one place when models change.

**Deletions and missing slice layers bypass the impact floor.** Both are findings whose true cost
is invisible in the diff.

## Encoded gotchas

Hard-won failures from prior work, built into the skill rather than left to be rediscovered:

| Gotcha | How it's encoded |
|---|---|
| A fix for a review finding shipped a new defect | `--fix` re-reviews the fix diff; a fix that introduces a CONFIRMED finding is reverted |
| Parallel review agents share one worktree | agents run read-only against a committed state |
| Stale local `main` corrupts the diff base | always resolves `origin/main`, cross-checked against `gh pr view` |
| 3 argv tests fail environmentally in any worktree whose path contains a space | named suppressor, never reported as regressions |
| Hollow tests: green but prove nothing | dedicated detector angle (delete an arrangement line, confirm RED) |
| Some tests fail on `main` before any change (not introduced by this diff) | named suppressor |

**Suppressors are verified before they silence anything.** Memory records what was true when
written; a genuinely new failure in a known-flaky file must not be waved through.

## Cost

A Mode B run is roughly 40–60 agent calls: 14 angle agents (8 Opus, 6 Sonnet), ~30 Sonnet
scorers, ~11 Opus refuters. Mode A is materially lighter: gated angles and a higher floor.
The scorer stage is the volume stage and the obvious place to drop to Haiku if cost matters.

## Deliberately not built

- **Blocking / hard verdicts**: advisory only, by decision.
- **PR write-back**: `review-pr` could post inline comments; declined in favour of advisory-only.
- **Per-stage model override flags**: too much surface for something rarely changed.
- **Terminal markdown report**: the native UI is the surface; files are memory behind it.
- **Interactive tracker setup command**: a `--setup` flow that asks once and persists a chosen
  issue tracker to a config file. Declined in favour of MCP-tool detection (§3): check every
  connected tracker for a match, ask only if ambiguous. Simpler, no state to keep in sync, no
  first-run step. Revisit if MCP-tool detection proves unreliable in practice.

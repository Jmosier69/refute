# Mode C — integration sweep angles

Mode C reviews the **union diff of every merge since a marker**, not a single PR. Its question is
different: not "is this change good?" but "**do these independently-merged changes still agree
with each other?**"

Each PR passed review on its own. What nobody reviewed is the seam between them.

Run these four in place of `historical-context`, alongside the standard roster.

---

## cross-pr-drift *(Opus)*

Two or more merges in the window that touched the same contract, independently, without knowing
about each other.

Look for:

- a shared constant, enum, or config key modified by more than one PR in the window
- a function whose signature changed in one PR and whose callers were updated in another —
  check whether **every** caller was found
- a schema column added by one PR that another PR's snapshot, fingerprint, or serializer does not
  know about
- two PRs that each added a branch to the same conditional, producing an unreachable or
  contradictory combination
- a value normalised one way in one merge and another way in another

For each: name **both** PRs and quote the two hunks side by side. The finding is the disagreement,
not either hunk alone.

## duplicate-arrival *(Opus)*

The same capability implemented twice, arriving via different PRs — neither author aware of the
other.

Look for two implementations of: the same normalisation or mapping, the same validation rule, the
same external API call, the same cache key derivation, the same date or money formatting. Compare
by **behaviour**, not by name — the whole failure mode is that they are named differently.

Report which one is authoritative and which should be collapsed into it, and flag any behavioural
divergence between them, because that divergence is a live bug wherever the two are used
interchangeably.

## seam-consistency *(Opus)*

The codebase declares architectural rules — in ADRs, `CONTEXT.md`, or a doc comment. Check the
window's merges against them.

Look for:

- a component documented as the **single seam** for something, bypassed by a merge that calls
  past it
- a documented read-only path that acquired a write
- a "frozen contract" (a constant declared as a cross-phase agreement) that was edited
- layering violations: a domain module reaching into HTTP, a view reaching into the database
- a resolver, registry, or factory that a new code path sidesteps

Quote the rule and the violating hunk. If a rule was deliberately superseded, the finding is that
**the doc was not updated** — say that instead.

## flag-accumulation *(Sonnet)*

Feature flags and config toggles added across the window and never resolved.

Look for: flags added in the window with only one branch implemented; flags whose removal plan
never happened; flags defaulting on in one environment and off in another with no reason;
config keys read in code but absent from the example env file; and **flags that were removed while
code still depends on them** — the reverse direction, and the one that silently disables a
feature in production.

For each: state whether the flag is live, dead, or half-removed, and what breaks if it flips.

---

## Scoping notes

- Mode C's floor is **high (61)** — a wide window will surface pre-existing issues, and without a
  high floor the report floods.
- The floor exemptions still apply against this default floor: collateral deletions, missing slice
  layers, and `sibling:` findings from amplification all surface anyway. An explicit `--min-impact`
  overrides all three — see `SKILL.md` §6.
- Amplification is off in Mode C unless `--amplify` is passed. At a 61 floor over a wide window it
  is the most expensive place to turn on; turn it on deliberately.
- Say how many merges and files are in the window. If it exceeds what can be reviewed honestly,
  **narrow the window and say so** rather than sampling silently. A sweep that quietly skipped
  half the diff is worse than one that reported a smaller window.
- Write `state.json` on completion so the next sweep starts here.

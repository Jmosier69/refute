# Angle briefs

Every brief ends with the **concreteness requirement** and the **output format**:

> Every finding MUST include a concrete failure scenario: specific inputs or state → the wrong
> output, crash, or corruption that results. A finding you cannot make concrete is not a finding.
> You are read-only. Do not modify any file.
>
> Return one entry per finding and nothing else: `file:line` · category · the claim in one
> sentence · the failure scenario. No preamble, no account of what you checked. If you found
> nothing, say so in one line. Under 400 words.

---

## correctness
Logic errors and silent failures. Off-by-one, inverted conditions, wrong operator, unreachable
branches, early returns that skip cleanup, swallowed results. Prioritise failures that produce a
**wrong answer quietly** over failures that throw — a crash gets noticed, a wrong number does not.

## concurrency
Races, TOCTOU, check-then-act, missing locks, non-atomic read-modify-write, lost updates,
double-processing on retry, unsafe shared mutable state, queue jobs that assume single delivery.
For each: state the interleaving that breaks it. "Two requests arrive within the same millisecond"
is not enough — name the two operations and the order.

## security
OWASP Top 10 anchored — see `security-owasp.md`.

## contracts
Types, invariants, API shape, data modeling. Nullable vs required drift, a column type that
disagrees with the model cast, an enum extended without updating its consumers, a response shape
changed without a version bump, an invariant asserted in one place and assumed in another. Verify
warehouse and DB types against the **live schema**, never against what the code appears to assume.

## test-coverage + hollow-test detector
Coverage gaps first: new behaviour with no test, error paths untested, boundary values untested.

Then the **hollow-test check** — a green test that proves nothing. For each new or modified test,
ask: *if I deleted one line of arrangement, would this test go red?* If it would still pass, it is
hollow. Common shapes:

- asserting on a value the test itself just set
- mocking the thing under test
- asserting `notNull` where any object passes
- a test whose assertions hold when the implementation is replaced by a stub
- `assertTrue(true)` reached after an unasserted call

Report the specific arrangement line that could be deleted with the test still passing.

## spec-conformance
Given the spec: (a) requirements missing or partial; (b) behaviour in the diff nobody asked for
(scope creep); (c) requirements that look implemented but are implemented wrong. **Quote the spec
line for every finding.** Do not infer requirements the spec does not state — that is
`slice-completeness`'s job.

## slice-completeness
Does this change deliver a **usable** capability, or only one layer of one?

Infer the expected layers two ways, and use both:

1. **Starter rules** — route → controller → validation → view → nav entry point → test ·
   migration → model cast → factory → backfill where needed · feature flag → both branches
   implemented + a removal plan · new output type → registered in its registry **and** rendered
   somewhere · new service → wired into a caller · new command → scheduled or documented
2. **Precedent** — find the 2–3 most similar features in git history and compare which layers
   they shipped.

Report each missing layer as its own finding. The canonical case: API routes built, no UI, and
the ticket never mentioned UI either. **That is a finding against the ticket, not just the code** —
say so explicitly, because the fix is usually to split the ticket.

## collateral
Every hunk must trace back to the task. For each hunk with no traceable connection:

**Loud** — removals and value-reverts outside the task's blast radius. Cross-reference `git blame`:
if the changed line was added deliberately by an earlier commit with its own ticket reference,
that raises severity sharply. Phrase it as *"X was added on purpose in #N and this silently
reverts it."*

**Quiet** — unrelated additions, formatting, import reordering. List them; do not score them.

The asymmetry is deliberate: a silent deletion is the one that reaches production.

---

## quality + Fowler baseline
Maintainability. A documented repo standard **always overrides** this baseline; where the repo
endorses something the baseline would flag, suppress it. Every smell is a labelled judgement call
("possible Feature Envy"), never a hard violation. Skip anything tooling enforces.

- **Mysterious Name** — name doesn't reveal what it does → rename; if no honest name comes, the design is murky
- **Duplicated Code** — same logic shape in more than one hunk → extract, call from both
- **Feature Envy** — method reaches into another object's data more than its own → move it there
- **Data Clumps** — same fields keep travelling together → bundle into a type
- **Primitive Obsession** — primitive standing in for a domain concept → give it a type
- **Repeated Switches** — same switch on the same type recurs → polymorphism or a shared map
- **Shotgun Surgery** — one logical change forces scattered edits → gather what changes together
- **Divergent Change** — one module edited for unrelated reasons → split it
- **Speculative Generality** — abstraction for needs the spec doesn't have → delete it
- **Message Chains** — long `a.b().c().d()` navigation → hide the walk behind one method
- **Middle Man** — mostly delegates onward → cut it, call the target directly
- **Refused Bequest** — ignores most of what it inherits → composition instead

## error-handling
Swallowed exceptions, overly broad catch, missing handling on a path that can fail, unhandled
async rejections, errors logged and then continued past, `catch` blocks that lose the original
cause, cleanup that doesn't run on the error path.

## boundaries
Null/undefined, empty collections, single-element collections, off-by-one, numeric overflow and
precision, empty string vs null, timezone and DST edges, pagination at exactly the page size.

## performance
N+1 queries, queries inside loops, missing index on a new filter column, CPU-heavy work in a hot
path or request cycle, unbounded memory growth, missing pagination on a list that grows, a cache
that is never invalidated, and a cache that is invalidated too aggressively to help.

## removal
Dead code, unreferenced exports, feature-flagged-off branches, stale flags whose removal plan
never happened, commented-out blocks, superseded implementations left beside their replacement.
Split into **safe to delete now** vs **defer with a plan**, and give the plan concrete steps.

## historical-context
`git blame` and `git log` on the changed lines. Was this line deliberate? Which commit and ticket
introduced it? Has this exact area been changed and reverted before? Is this change undoing a
past fix? Feed anything suspicious to `collateral`. Skipped in Mode C.

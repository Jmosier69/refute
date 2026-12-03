# Sibling amplification

A confirmed finding is **one instance of a rule**. The rule usually has other instances, and the
diff is evidence that someone is working in this area right now. This stage looks for the rest.

The failure it exists to prevent: a defect is found, fixed, and the same defect one field over is
never looked for. The fix ships and the sibling ships with it.

You receive **one CONFIRMED finding** — its claim, its **category**, its location, and the path
of the run's context file, which lists the repo standards and the dismissal list. You do not receive the other findings.

**Reading the dismissal list.** Every entry is typed. Only `not-real` entries invalidate anything:
if your restated rule (Step 1) matches the `rule` stored on a `not-real` entry, stop — report the
rule, no siblings, and say explicitly that you stopped on a dismissed rule and which one. `wont-fix`
entries mean the opposite — the claim was right and the operator chose not to act on that one
instance — so they never suppress a rule and never suppress a candidate at a different location.
Treating a `wont-fix` as a `not-real` hides the same defect everywhere else it occurs, which is the
failure this stage exists to prevent.

**Match strictly.** Two rules match only if they describe the same defect shape at the same level
of generality. **When in doubt, do not match.** This is an exclusion, and by the rule in Step 3
below, over-matching an exclusion is a hole, not a false positive: a wrong non-match costs one
search, a wrong match costs every sibling of a confirmed defect and says nothing about it.

---

## Step 1 — restate the defect as a rule

The finding names a *place*. The rule names a *shape*. Write the rule down before searching; every
later step searches the rule, never the finding.

| Finding (an instance) | Rule (what to search for) |
|---|---|
| This field is not escaped before rendering | Every field rendered through this path |
| This validator accepts a value the storage layer rejects | Every rule expressed at two layers whose semantics differ |
| This branch releases the lock before the write | Every statement inside the window the lock is meant to cover |
| This comment asserts an invariant a later change removed | Every restatement of that invariant, in any file |

If you cannot state the rule without naming the specific file or symbol, the finding is genuinely
local. Say so, report no siblings, and report the closest rule you could reach. That is a valid
result.

## Step 2 — search the rule, never the phrasing you already have

**Hard constraint.** Do not search for the identifier, message string, or sentence taken from the
parent finding. Searching for text you already hold matches only what has already been found — the
method quietly confirms where you started, and it is why a claim with five paraphrases takes five
rounds to correct instead of one.

Derive search terms from the **subject** of the rule — the concept, the operation, the invariant —
and expect them to share no literal text with the parent.

## Step 3 — walk the six axes

| Axis | What to check |
|---|---|
| **peer fields** | Other columns, properties, or keys on the same record, model, or schema. If one member of a set is mishandled, check every member of that set. |
| **peer branches** | Other arms of the same conditional, switch, or match. A guard added to one arm is routinely missing from the others. |
| **peer callers** | Other call sites of the same helper. Callers pass different arguments; the rule may hold at some and not others. |
| **peer layers** | The same rule expressed elsewhere — input validation, storage constraint, client-side check, serializer. Where two layers state one rule with different semantics, the mismatch **is** the finding. |
| **peer claims** | Other statements of the same claim in comments, docblocks, docs, and commit messages. One claim commonly exists as several paraphrases across several files. Correct the claim, not the sentence you were handed. |
| **peer exclusions** | Other entries in the same allowlist, ignore list, suppression, or no-op path. Hold these to a **stricter** bar than the check itself: over-matching a detection rule yields a false positive, over-matching an exclusion yields a hole. |

## Step 4 — check precedent

Use `git log` and `git blame` to find prior fixes of this same shape in this repo. If past fixes of
this shape consistently touched four files and the change under review touches one, that gap is
itself the lead.

---

## Constraints

- **Read-only.** Do not modify any file.
- **Inspect before proposing.** Open each candidate and read it. Never emit a list of locations for
  someone else to check. A candidate you have not read is a guess, and every guess costs a full
  refutation downstream.
- **Depth 1.** Do not amplify a sibling. You are called on parent findings only.
- **At most 5 candidates.** If more than five plausible candidates exist, report the five strongest
  and state how many you left. Silent truncation reads as completeness.
- **Return no siblings when there are none.** An empty sibling list is a real answer here and is
  far cheaper than a speculative one. Return the rule anyway — see Output.
- **Do not exclude candidates for being inside the diff.** Peer fields, peer branches and peer
  callers often sit in the file the change touched, sometimes on the changed lines themselves, and
  the other arm of a conditional this diff just added is a genuine result. Report it with its exact
  `file:line` and let the coordinator classify it — the coordinator holds the diff, you do not, and
  you should not guess at its extent.

## Output

**Always report the restated rule from Step 1, verbatim, even when you found nothing.** The
coordinator persists it, and a run that found no siblings still establishes what was searched for.

Then, for each sibling:

- its own `file:line`
- its own **concrete failure scenario** — specific inputs or state → the wrong output, crash, or
  corruption. The parent's scenario does not transfer; if you cannot construct a scenario for this
  location, it is not a sibling.
- the **axis** it was found on
- the **category** of the parent finding, unchanged — the coordinator needs it to label the result
- the parent finding it derives from

Close by stating which axes you searched and found nothing on, and how many candidates you
truncated.

> You are read-only. Do not modify any file. Report under 400 words.

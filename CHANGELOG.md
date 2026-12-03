# Changelog

Notable changes to `deep-review`, newest first.

Releases are identified by date and tagged in git. There is no `Unreleased` section: if you install
by symlink you track `main`, so merging **is** releasing.

---

## 2026-12-03

Two goals: run on any agent and any model, and cost about half as much without giving up
refutation. Call counts below are estimates from the shape of the pipeline, not measurements.

### Changed

- **No model is named anywhere.** The model table is gone, and so is every per-angle and per-stage
  model label. Each stage says "spawn a sub-agent" and runs on the host's default model.
- **The "never spawn" hard rule is now the escalation rule.** It no longer names a model: the
  review never escalates on its own, and the escalation block tells you to open a fresh session on
  the strongest model you have.
- **One scorer per run, not one per finding** (`SKILL.md` §6). It reads the diff once and returns
  `number confidence impact` per finding. About 30 calls become 1–2.
- **One refuter per file, not one per finding** (`SKILL.md` §7). Still claims only, still every
  surviving finding, each claim judged on its own, at most 6 claims per refuter. About 11 calls
  become about 5.
- **Siblings from all amplifiers are pooled** and go through one scorer and per-file refuters
  together, instead of a scorer and refuter each.
- **Shared context is written once** to a temp file outside the repo and passed to agents by path
  (`SKILL.md` §2), instead of being pasted into every brief.
- **Duplicate findings are merged before scoring** (`SKILL.md` §5), after the dismissal check.
- **Agents reply in a fixed short format** (`references/angles.md`): one entry per finding, no
  preamble.
- **`--fix` re-review is one agent per angle**, covering every fix that angle raised, instead of
  one per fix.
- **`SKILL.md` is about a quarter shorter** (25.0 KB to 19.1 KB). Rationale that was repeated from `DESIGN.md` now lives only
  there. No rule was dropped.
- **Reviews folder is `~/.agents/reviews/<project-slug>/`.** An existing
  `~/.claude/projects/<project-slug>/reviews/` folder keeps being used, so earlier dismissals
  still apply.
- **Reporting falls back to markdown** when the host has no native review UI.
- **`AGENTS.md`** is read as a standards doc alongside `CLAUDE.md`.
- Typical Mode B run: roughly 30–40 agent calls with amplification (was 65–95), 20–25 without (was
  40–60).

### Removed

- **The model table** and the per-stage model override it implied.

---

## 2026-08-10

### Added

- **Sibling amplification** (`SKILL.md` §8, brief in `references/amplification.md`). A new stage
  between refutation and reporting. Each CONFIRMED finding gets one Opus agent that restates the
  defect as an abstract rule and searches for other instances of it — peer fields, branches,
  callers, layers, claims, and exclusions, plus precedent from repo history. A defect fixed in one
  place is routinely still live one field over; this looks for it.
  - The amplifier is forbidden from searching the literal text of the finding it was given.
    Searching the phrasing you already hold matches only what you already found.
  - It must read each candidate before proposing it — no speculative "check these files" lists.
  - Depth 1, capped at 5 candidates per finding. Worst case is bounded: confirmed findings × 5.
  - Siblings are not trusted for being siblings: each is independently scored and refuted, and is
    never scored down merely for being pre-existing — being outside the diff is what a sibling
    *is*, not evidence against it.
  - Each sibling carries the category `sibling:<original-category>` (e.g. `sibling:concurrency`),
    which is what the floor exemption, the axis assignment, and `ReportFindings` key on.
  - A finding is amplified **at most once per run**, whichever stage reaches it first.
  - Results are classified by **location**, not by which agent found them. A result inside the
    diff is an ordinary finding with a plain category and full standing. Only a result outside the
    diff takes the `sibling:` prefix. "Inside the diff" means **changed lines, not changed files** —
    added, modified, or deleted — so a result in an untouched hunk of a file the change happens to
    edit is outside it, while one at a deletion the change made is inside.
  - A rule dismissed as `not-real` suppresses future amplification only on a **strict** match, and
    any such suppression is disclosed under "Areas not covered" with the rule it matched. Silently
    skipping a search is indistinguishable from searching and finding nothing.
  - The same location surfaced by two amplifiers is scored, refuted and reported once.
  - `sibling:` findings are **never auto-fixed** by `--fix`, whose bound is the diff, and they
    **never drive the Mode B verdict or trigger escalation**. A defect in code the change did not
    touch is not a reason to hold the merge or halt the review; it is reported at the top of its
    own axis and labelled as such.
- **`--amplify` / `--no-amplify`.** Amplification is on by default in Mode B (pre-prod gate).
  `--amplify` enables it in Modes A, C, and D; `--no-amplify` disables it in every mode, including
  the Mode A `--fix` path, and beats `--amplify` if both are passed.
- **Amplification after a fix.** In Mode A, `--fix` now amplifies the findings it fixed — and only
  those — without needing `--amplify`, unless `--no-amplify` was passed. The existing re-review
  step asks whether the fix broke something *here*; it never asked whether the thing it fixed
  exists somewhere else too. In Mode B this does not re-run: those findings were already amplified
  before reporting.
- **`Amplifier — opus`** row in the model table.
- **This changelog.**

### Changed

- **Sections 8–11 of `SKILL.md` renumbered to 9–12** to make room for the amplify stage. If you
  forked the skill or reference its sections elsewhere, re-check your links. Content is unchanged
  except as listed here.
- **False-positive catalogue** now carves out one exception: pre-existing issues in unchanged code
  remain unreportable *except* as a sibling of a CONFIRMED finding under the same restated rule.
- **Floor exemptions** extended to sibling findings, alongside `collateral` deletions and
  `slice-completeness` layers — all three have costs invisible in the diff.
- **Reports now separate three axes**, not two: spec-side, standards-side, and sibling. None is
  ever merged or re-ranked against another. Sibling findings state their parent, their rule, and
  that they lie outside the diff.
- **Dismissals are typed, and `dismissals.json` gains a field.** Entries are now
  `fingerprint → { decision, reason, rule }`. `not-real` marks the stored rule invalid, and later
  runs refuse to amplify any matching rule — including when a *different* finding raises it.
  `wont-fix` suppresses that fingerprint only and leaves the rule available. Recording a won't-fix
  as a not-real silently hides the same defect everywhere else it occurs. Existing dismissal files
  keep working: a missing `rule` reads as `null` and invalidates nothing.
- **`--min-impact` now overrides the floor exemptions too.** Previously the exemptions bypassed the
  impact floor unconditionally, so `--min-impact critical` could still return low-impact
  `collateral` deletions and `slice-completeness` layers. An explicit operator threshold now binds
  on every category, siblings included. The exemptions still apply against a mode's *default*
  floor, which is the case they were built for.
- **"Areas not covered"** now also reports sibling candidates truncated at the cap and amplifiers
  that stopped on a dismissed rule.
- **Finding fingerprints ignore the `sibling:` prefix.** The same defect at the same location hashes
  identically however it surfaced, so a finding dismissed when an angle raised it stays dismissed
  when an amplifier rediscovers it.
- **`DESIGN.md`** records the reasoning for the above, and no longer carries a fixed date — history
  lives here instead.

### Removed

- **Three detectors** and **one suppressor** that were only meaningful in the codebase they came
  from: two detectors written as internal shorthand no outside reader could act on, one keyed to a
  project-specific table-naming convention, and a suppressor keyed to a local environment quirk. A
  suppressor is an instruction to your reviewer to stay quiet about something, so one derived from
  someone else's machine is worse than useless in a shipped skill. Unaffected: the generalisable
  suppressor (a test already failing on `main` before the change under review), the `hollow tests`
  detector, and the Laravel/Blade/Alpine detectors, which remain as labelled, replaceable examples.

---

## 2026-08-08

### Added

- Initial public release of `deep-review`: a multi-angle code review skill with up to 14
  independent review angles, confidence × impact scoring with a progressive gate, adversarial
  refutation to CONFIRMED / PLAUSIBLE, and reporting to the native review UI.
- Four modes — **A** mid-flight increment, **B** pre-prod gate (`--pr`), **C** integration sweep
  (`--sweep`), **D** security-only (`--security`) — with applicability gating and per-mode impact
  floors.
- `--fix` (Modes A and B): applies CONFIRMED findings, then re-reviews the fix diff itself and
  reverts any fix that introduces a new CONFIRMED finding.
- `--min-impact` to override a mode's default floor.
- Spec discovery across connected issue-tracker MCP servers, `docs/specs/`, and the PR body.
- Dismissal persistence and sweep state, stored outside the repo.
- `DESIGN.md` design record; angle briefs, Mode C angles, and OWASP reference files.

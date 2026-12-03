# Observed-field belief updates — 2026-12-03

Decision: **reject mechanism; merge negative research record**.

## Hypothesis and protocol

Updating hypotheses using only fields present in the actual outcome, abstaining when
none overlap, should prevent unsupported falsification while retaining rejection of
effects that disappear. This tests learning semantics after December 1–2's failed
surrogate-update scores. Only similarity's field filter and zero-overlap update
behavior changed; weights, thresholds, generation, policy and planning stay fixed.

Frozen before implementation: each motion/colour family must achieve >=95% unchanged
belief and empty evidence under ambiguous aggregates, >=95% strengthening for matches,
and >=95% rejection after opposite or absent effects. Unknown retention must improve
>=50 percentage points; each control may lose <=5 points. All gates required, no retuning.
Conditional public: five games, F, seeds 0/1/2, 100 actions; >=1 extra total level,
no per-game regression and <=2x runtime. Stop on any synthetic failure.

## Evidence

200 paired seeds per family (`20261203+s`), random cardinal direction, colour 1–8,
action 1–5, initial belief [.2,.7]. A supplied motion-only or colour-only rule receives
two StateDiff updates. Ambiguous motion: two different deltas of one colour. Ambiguous
colour: two colours moving identically. Match/opposite: one motion. Absence: empty
diff. Eight families, 3,200 arm records, 6,400 updates. These supplied-rule semantic
stress tests are not independent ARC tasks or learned-population performance estimates.

| Field / condition | Baseline successes /200 | Candidate successes /200 |
|---|---:|---:|
| Motion / ambiguous | 0 | 200 |
| Motion / matching | 200 | 200 |
| Motion / opposite | 200 | 200 |
| Motion / absent | 200 | 0 |
| Colour / ambiguous | 0 | 200 |
| Colour / matching | 200 | 200 |
| Colour / opposite | 200 | 200 |
| Colour / absent | 200 | 0 |

Both absence gates fail. OutcomePattern.from_diff emits None both for heterogeneous
aggregate motion/colour and when no such effect occurred. Candidate abstains in both
cases. Baseline multiplies belief by .28 twice and rejects all these rules (maximum
final belief .7*.28*.28=.05488 < .08). Neither blanket interpretation is adequate.
Ambiguous retention deliberately withholds an aggregate assertion; it does not show
that a directional rule is true of every moving object. Future work needs distinct
known-absence and unresolved-aggregate representations before changing belief updates.

Public evaluation skipped under the synthetic stop rule. Official access untested;
no unavailability, completion, speedup, held-out performance or RHAE claim.

## Validation and provenance

Candidate: 20 tests pass (five new), formatting/lint and ten notebook module source
equality/compile checks pass. Independent arithmetic audit checks all records, RNG,
aggregate values, belief updates, evidence lists, rejections and summary. Replay is
byte-identical. Candidate implementation/tests archived and removed. Final: 15 tests,
formatting/lint and ten notebook checks pass; agent/tests/scripts match main and
archived patch passes application check.

Fresh main 24a5f4173ecb2fadf88360b38c0a77bad8175b65, remote daily/research branches,
history, main plan, automation history, December 2 and November 10 reports inspected.
Connected GitHub open-PR search returned none. Isolated clone preserves original
checkout. No unmerged implementation, game-source tuning or competition submission.
Initial dependency download failed in sandbox; permitted network retry succeeded.

Only this report and RESEARCH_PLAN.md committed. Raw evidence ignored under
experiments/results/2026-12-03-observed-field-updates/, mirrored and SHA-256 verified
to original workspace: protocol, baseline, candidate source/patch/tests, runner,
records, summary, audit, packaging check, dependencies and validation logs.
Reproduce on main: apply candidate.patch, copy candidate_tests.py into tests, run
benchmark.py with PYTHONPATH=. and audit.py; run package_check.py after notebook
build. Recommend merging the evidence only.

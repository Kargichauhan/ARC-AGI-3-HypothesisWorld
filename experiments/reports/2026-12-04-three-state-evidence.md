# Three-state aggregate evidence — 2026-12-04

Decision: **reject mechanism; merge negative research record**.

## Hypothesis and frozen gates

Separating uniform, absent and heterogeneous aggregate effects should preserve
uncertain hypotheses while still rejecting absent effects, including when effects
are omitted by perception. Unlike December 3's blanket missing-field abstention,
this candidate ignores motion only with multiple distinct deltas and affected colour
only with multiple affected colours. Empty aggregates retain baseline mismatch
semantics; zero considered fields abstain. Generation, thresholds and policy stay fixed.

Before implementation and measurement: 200 paired seeds per field/condition,
>=95% success in every family; heterogeneous retention improves >=50 percentage
points; other families lose <=5 points. Retention means exactly unchanged belief
and empty evidence after two updates; matches must strengthen and opposite/absent
effects must reject. Deformation requires abstention as a minimum protection against
false falsification when the summary omits the effect, not a claim about hidden motion.
All gates required. Conditional public cohort: five games, F, seeds 0/1/2, 100 actions,
>=1 extra total level, no per-game regression, <=2x runtime. Stop on synthetic failure.

## Evidence

RNG 20261204+s randomizes colour 1–8, cardinal motion, initial belief [.2,.7], action
1–5 and origin. Supplied motion-only or colour-only hypotheses receive two updates.
Heterogeneous, matching, opposite and empty diffs exercise aggregate semantics.
Deformation runs two 24x24 grids through actual perception: a single pixel grows to
a horizontal two-pixel component of the same colour. Greedy matching identifies a
transformation, but shape change suppresses motion and affected_colors omits transformed
objects. The summary cannot justify absence of colour or a directional effect.
These are ten controlled semantic families, not independent ARC tasks.

| Condition (each field independently) | Baseline /200 | Candidate /200 |
|---|---:|---:|
| Heterogeneous retention | 0 | 200 |
| Matching strengthening | 200 | 200 |
| Opposite rejection | 200 | 200 |
| Absent rejection | 200 | 200 |
| Deformation retention | 0 | 0 |

4,000 arm records, 8,000 updates. Both deformation gates fail. Each failed rule receives
two contradictions and belief becomes initial*.28*.28, always below .08, causing
rejection. Aggregate cardinality fixes December 3's absence regression but is not a
sufficient observation-validity mask. Do not infer that a deformation has a particular
physical displacement; the failure is treating an omitted summary as observed absence.
A future experiment should carry field validity from perception, including transformations,
appearances/disappearances and matching ambiguity, before changing learning semantics.
No repair or threshold tuning was attempted after measurement.

Public benchmarking skipped by the frozen stop rule. Official access was not tested;
no claim of unavailable access, public completion, speed, held-out performance or RHAE.

## Validation and provenance

Candidate: 20 tests pass (five added), format/lint pass, all ten notebook modules match
source and compile. Initial test import-order lint issue fixed before validation.
Audit checks all 4,000 records, RNG values, pairing, belief arithmetic, support and
contradiction lists, rejection, deformation summaries and aggregate counts. Full replay
is byte-identical. Candidate implementation/tests archived and removed. Final: 15 tests,
format/lint and ten notebook source/compile checks pass; agent/tests/scripts equal main;
archived patch applies cleanly. Python 3.12 with dependency snapshot preserved.

Fresh isolated clone from origin main 24a5f4173ecb2fadf88360b38c0a77bad8175b65.
Inspected main plan/history, remote daily/research refs, automation history and December
2/3 and November 10 reports. Connected GitHub open-PR search returned none. Initial
sandbox fetch DNS failed; permitted network clone succeeded. Original tracked checkout
preserved. No unmerged implementation reused, game-source tuning or submission.

Only this report and RESEARCH_PLAN.md committed. Ignored raw evidence in
experiments/results/2026-12-04-three-state-evidence/ is mirrored and hash-verified to
the original workspace: protocol, baseline, candidate source/patch/tests, benchmark,
records, summary, audit, dependencies and validation logs. Reproduce on main by applying
candidate.patch, copying candidate_tests.py into tests, then running benchmark.py with
PYTHONPATH=. and audit.py; package_check.py verifies the built notebook. Tests are archived
separately from the implementation patch. Recommend merging the record only.

# Object-scoped motion evidence — 2026-12-06

Decision: **reject candidate; merge negative research record**.

## Hypothesis and frozen gates

Source-object motion evidence should preserve identifiable rigid motion in mixed
scenes while preventing false contradictions caused by deformation and uncertain
identity. December 5's scene-wide validity discarded unrelated rigid motion. This
candidate instead records a delta for each greedily matched source object, including
explicit (0,0) for stationary objects and unknown for deformation or disappearance.
Supplied hypotheses optionally name their source object; only that motion field is
used, with unknown motion excluded from comparison and empty predictions abstaining.
Generic hypotheses, thresholds and perception matching remain unchanged.

This is a necessary-condition learning pilot, not an integrated object-hypothesis
generator or persistent identity tracker. Object IDs are frame-local. A successful
pilot would still require automatic generation and cross-frame scope handling before
public policy evaluation. No such integration is retained from this rejected pilot.

Frozen before implementation: six grid families, 200 paired seeds each, two updates
per hypothesis; every family >=95% correct, deformation retention gain >=50 percentage
points, controls lose <=5 points. Matching and mixed evidence must strengthen twice;
opposite and stationary evidence must reject; deformation and identity ambiguity
must preserve prior belief and empty evidence. All gates required. Stop on synthetic
failure; otherwise integrate and evaluate five public games, F, seeds 0/1/2, 100 actions,
requiring an extra level, no per-game regression and <=2x runtime.

## Results

2,400 arm records, 4,800 updates. Actual paired 24x24 grids run through perception.
RNG 20261206+seed varies colour, translated origin and prior in [.2,.7]. These are
six designed geometries with nuisance variation, not 1,200 independent games.

| Successful cases /200 | Baseline | Candidate |
|---|---:|---:|
| Matching rigid motion strengthens | 200 | 200 |
| Opposite motion rejected | 200 | 200 |
| Stationary target rejects movement | 200 | 200 |
| Target deformation preserves uncertainty | 0 | 200 |
| Rigid target plus unrelated deformation strengthens | 200 | 200 |
| Equal-cost identity ambiguity preserves uncertainty | 0 | 0 |

The candidate repairs deformation while preserving mixed-scene learning, but fails
the ambiguity gate. Same-colour singletons at (x,y) and (x+2,y+2) become singletons
at (x+2,y) and (x,y+2). Both bijections have identical matching scores. A target
hypothesis predicting (2,0) is compatible with one assignment. Greedy matching chooses
(0,2), causing two contradictions and rejection in all 200 cases. Object scoping
localizes evidence but does not establish its reliability. Consider propagating
correspondence uncertainty into scoped likelihoods; simply naming an object is
insufficient. No matcher repair was tuned after observing the failure.

An initial runner incorrectly predicted (1,0) in the ambiguity fixture, a displacement
compatible with neither assignment. This was corrected to (2,0) before the audited
run; gates and geometry were unchanged. Initial and corrected runs both failed that
family, but only the corrected fixture supports the ambiguity conclusion. Saved
records and replay are from the corrected runner.

Public evaluation skipped by the stopping rule. Official access was not tested;
there is no claim of unavailable access, public completion, runtime improvement,
held-out performance or RHAE. No competition submission.

## Validation and provenance

Main 24a5f4173ecb2fadf88360b38c0a77bad8175b65 remains unchanged. Inspected main plan,
history, fetched daily/research branches, automation memory, December 4/5 reports;
connected open-PR search returned none. Isolated clone at
/private/tmp/hw-research-20261206 preserved the original tracked checkout. Initial
sandbox DNS failed; authorized network fetch succeeded.

Candidate: 19 tests, including four new scope/stationary/abstention tests. Restored
baseline: 15 tests. Both pass formatting, lint, notebook generation and source
matching/compilation for all ten packaged modules. Python 3.14.8, pytest 9.2.0,
ruff 0.17.6; repository lint target remains Python 3.12, not execution validation
under Python 3.12. Independent arithmetic audit checks all records, pairings,
belief changes, evidence, scores and equal-cost ambiguity. Replay is byte-identical.

Candidate removed; agent/tests/scripts equal main. Archived patch includes tests and
applies cleanly. Only this report and RESEARCH_PLAN.md are committed. Raw evidence
is ignored under experiments/results/2026-12-06-scoped-motion/, mirrored and hash-verified
in the original workspace. Apply candidate.patch to main, then run benchmark.py and
audit.py with PYTHONPATH=.:experiments/results/2026-12-06-scoped-motion to reproduce.
Merge the research record; reject this implementation.

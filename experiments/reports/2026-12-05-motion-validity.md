# Perception-derived motion validity — 2026-12-05

Decision: **reject candidate; merge negative research record**.

## Hypothesis and preregistered criteria

A perception-derived motion-validity flag can prevent false contradiction of motion
hypotheses while preserving identifiable rigid-motion evidence. This extends December
4's aggregate-only experiment by carrying omission information from perception into
learning. The smallest candidate invalidates motion when any object transforms,
appears or disappears, or when the motion list contains multiple distinct deltas.
The learner excludes invalid motion from similarity and abstains if no fields remain.
Other fields and all learning thresholds, generation and selection remain unchanged.

Protocol frozen before implementation: six families, 200 paired seeds each; >=95%
success in every family; deformation and heterogeneous-motion retention improve
>=50 percentage points; controls lose <=5 points. Matching evidence must strengthen
on both updates; opposite and absent motion must reject after two updates; retention
requires exactly unchanged belief and no support or contradiction. Conditional public
gate: five games, F, seeds 0/1/2, 100 actions, an additional level, no per-game
regression and <=2x runtime. Stop before public evaluation on any synthetic failure.

## Evidence

2,400 arm records and 4,800 updates, generated from actual paired 24x24 grids through
perception. RNG 20261205+seed varies colour 1–7, origin 3–6 on each axis and initial
belief [.2,.7]. Motion is horizontal; these are six designed geometries with nuisance
variation, not independent games. Each supplied hypothesis predicts motion (1,0),
except the opposite control which predicts (-1,0). The mixed scene has one rigidly
translated singleton and a distant, differently coloured singleton that grows by a
pixel. Their correspondence is spatially and chromatically separated.

| Successful cases /200 | Baseline | Candidate |
|---|---:|---:|
| Rigid matching motion strengthens | 200 | 200 |
| Opposite motion rejected | 200 | 200 |
| No-op absence rejected | 200 | 200 |
| Deformation preserves uncertain motion | 0 | 200 |
| Heterogeneous motion preserves uncertainty | 0 | 200 |
| Rigid motion plus separate deformation strengthens | 200 | 0 |

The candidate repairs false contradiction but loses all identifiable motion learning
in the mixed control: a scene-wide flag cannot isolate an unrelated transformation.
The flag is false in all 200 mixed scenes despite the motion list correctly retaining
(1,0). Candidate belief stays at its prior; baseline increases by .44, capped at .99.
This fails the control gate, so the candidate was removed without retuning.

The next useful direction is object-scoped evidence validity and hypotheses that name
their affected object, rather than another scene-wide abstention heuristic. This
experiment does not evaluate hidden object identity: heterogeneous displacements are
not a sufficient test of ambiguous correspondence, despite that broader motivation.
Appearance/disappearance are implemented invalidation cases but were not benchmarked.

Public evaluation skipped by the stopping rule. Official access was not tested; no
claim of unavailable access, completed levels, runtime improvement, RHAE or held-out
performance. No competition submission.

## Validation and provenance

Main 24a5f4173ecb2fadf88360b38c0a77bad8175b65; inspected current main plan/history,
remote daily branches, automation history and December 4 and November 20 reports.
Connected open-PR search returned none. Sandbox DNS initially failed; permitted fetch
and fresh isolated clone succeeded. A local worktree checkout failed with an mmap
error; the experiment ran in /private/tmp/hw-motion-validity. Original tracked files
were not changed. No unmerged candidate implementation was reused.

Candidate: 20 tests pass, including five added tests for validity, abstention, absence
and retained progress evidence. Final baseline: 15 tests pass. Both pass formatting,
lint and notebook packaging; all ten packaged modules match source and compile.
A separate arithmetic audit checks every record's RNG, update arithmetic, evidence,
perception summaries, rejection and gate outcome. Full replay is byte-identical.
Candidate patch applies cleanly to restored main; agent/tests/scripts equal main.

Only this report and RESEARCH_PLAN.md are committed. Ignored evidence under
experiments/results/2026-12-05-motion-validity/ contains protocol, baseline package,
candidate patch and tests, runner, records, summary, audit and validation logs.
Reproduce from main: apply candidate.patch, copy candidate_tests.py into tests, run
benchmark.py with PYTHONPATH=.:experiments/results/2026-12-05-motion-validity, then
audit.py. Run package_check.py after scripts/build_notebook.py. Evidence is mirrored
and hash-verified in the original workspace. Merge the record only.

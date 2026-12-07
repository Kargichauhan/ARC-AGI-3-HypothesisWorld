# Reciprocal motion evidence — 2026-12-07

Decision: **reject candidate; merge negative research record**.

## Hypothesis and gates

A strict reciprocal unique-best match can certify source-scoped motion evidence,
preventing false contradictions while retaining reliable learning. This combines
December 6's explicitly unknown, source-scoped motion with a new validity test:
the selected edge must exceed every admissible competitor sharing either endpoint
by more than 1e-9. Shape changes and missing matches remain unknown. Unknown motion
is excluded from updates; an otherwise empty prediction abstains.

November 10 already rejected a 0.5-margin matcher filter. This pilot differs by
leaving matches and birth/death events unchanged, removing the fixed practical
margin, and propagating unknown evidence only into scoped learning. It adds a
necessary global-assignment ambiguity test absent from that experiment. December
6's archived scope implementation and tests were explicitly reused, not merged.
This remains a supplied-hypothesis learning pilot: no automatic scoped generator,
persistent identity tracker or policy benefit is claimed.

Frozen before implementation: seven grid families, 200 paired seeds each, two
updates per hypothesis; every family >=95% correct; deformation and ambiguity
retention improve >=50 percentage points; reliable controls lose <=5 points.
Correct matching/mixed evidence strengthens twice, opposite/stationary rejects,
and deformation/ambiguous evidence preserves prior and empty evidence. All gates
required. Stop on failure and remove the candidate without retuning. A successful
pilot would require automatic generation before five-game public evaluation (F,
seeds 0/1/2, 100 actions, extra level, no per-game regression, <=2x runtime).

## Results

2,800 arm records / 5,600 updates, actual paired 24x24 grids through perception.
RNG 20261207+seed varies colour, origin and prior [.2,.7]. These are seven designed
geometries with nuisance variation, not 1,400 independent environments.

| Successful cases /200 | Main baseline | Candidate |
|---|---:|---:|
| Matching rigid motion strengthens | 200 | 200 |
| Opposite motion rejected | 200 | 200 |
| Stationary target rejects movement | 200 | 200 |
| Deformation preserves uncertainty | 0 | 200 |
| Rigid target plus unrelated deformation strengthens | 200 | 200 |
| Symmetric local tie preserves uncertainty | 0 | 200 |
| Global assignment tie preserves uncertainty | 0 | 0 |

The last family falsifies the hypothesis. Identical singletons at (x,y),(x+2,y)
move to (x+4,y),(x+6,y). Pair scores are 3.5 minus 0.08 times distance: both
bijections total 6.36. The edge from x+2 to x+4 scores 3.34, uniquely best at
both endpoints (next best 3.18). The candidate therefore asserts target motion
(2,0), although an equally scored assignment gives (4,0). A supplied target
hypothesis predicting (4,0) receives two contradictions and is rejected in all
200 cases. Local uniqueness does not establish global correspondence uniqueness.
The audit independently verifies both total scores and every strict local margin.
Even unique global optimization would not establish physical identity; the score
is a heuristic, not a calibrated likelihood.

Public evaluation was skipped under the stopping rule. Official access was not
tested; no claim of unavailable access, completion, speedup, held-out performance
or RHAE. No competition submission. Next work should represent alternative joint
assignments in scoped evidence; do not merely tune a local margin again.

## Validation and provenance

Base/main 24a5f4173ecb2fadf88360b38c0a77bad8175b65. Inspected fresh remote refs,
main plan/history, automation memory, December 5/6, November 10 and October 20
reports. Connected GitHub open-PR query returned none. Isolated clone
/private/tmp/hw-research-20261207 preserved original checkout. Initial sandbox
DNS failed; permitted network clone succeeded. No subagents or game source reads.

Candidate: 21 tests (six added), formatting/lint, notebook generation and source
matching/compilation for all ten modules pass. Final restored baseline: 15 tests
and the same checks pass. Python 3.14.8, pytest 9.2.0, ruff 0.17.6; execution was
not validated under Python 3.12. Independent audit checks all records, RNG priors,
belief arithmetic, support/contradictions, rejection, summary and global-tie geometry.
Replay is byte-identical. Candidate patch includes tests and applies cleanly to
main; agent/tests/scripts now equal main. Only this report and plan entry are kept.

Ignored raw evidence: experiments/results/2026-12-07-reciprocal-motion/ (protocol,
baseline package, candidate patch, runner, records, summary, audit, validation and
dependency logs), mirrored with SHA256 verification to the original workspace.
Reproduce from main by applying candidate.patch and running benchmark.py with
PYTHONPATH=.:experiments/results/2026-12-07-reciprocal-motion, then audit.py.
Run package_check.py after scripts/build_notebook.py. Merge the record only.

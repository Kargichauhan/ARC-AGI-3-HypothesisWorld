# Joint-assignment motion consensus — 2026-12-08

Decision: **reject candidate; merge negative research record**.

## Hypothesis and method

Consensus among exact maximum-score joint correspondences prevents false scoped
motion contradictions while retaining reliable learning, including identical-object
crossings. Unlike October 20's single optimal matcher, this candidate considers all
optimal partial injective assignments and propagates their motion consensus to
supplied source-scoped hypotheses. It leaves greedy matches and events unchanged.
December 7's scoped plumbing is reused explicitly; its local certificate is replaced.

The existing pair score and >0.25 eligibility remain fixed, unmatched has score zero,
and totals within 1e-9 count as tied. A delta is emitted only when every optimum
agrees on same-shape motion; otherwise evidence is unknown. Exact enumeration is
limited to six objects per frame; larger scenes abstain. This is a necessary-condition
pilot, without automatic hypothesis generation or persistent object identity.

Frozen before implementation: eight families, 200 paired seeds each, two updates.
Every family must achieve >=95% correct behavior; deformation and both ambiguity
families improve >=50 percentage points; reliable controls lose <=5 points. Crossing
must not contradict its supplied true swap hypothesis (abstention or strengthening
allowed). All gates required; remove candidate on failure without retuning. Public
integration/evaluation is conditional on passing this pilot.

## Results

3,200 arm records / 6,400 updates using actual 24x24 grids through perception.
RNG 20261208+seed varies origin, colour and prior [.2,.7]. These are eight designed
geometries with nuisance variation, not 1,600 independent tasks.

| Successful cases /200 | Main baseline | Candidate |
|---|---:|---:|
| Matching rigid motion strengthens | 200 | 200 |
| Opposite motion rejected | 200 | 200 |
| Stationary target rejects movement | 200 | 200 |
| Deformation preserves uncertainty | 0 | 200 |
| Rigid target plus unrelated deformation strengthens | 200 | 200 |
| Local assignment tie preserves uncertainty | 0 | 200 |
| Global assignment tie preserves uncertainty | 0 | 200 |
| Identical-object swap avoids false contradiction | 0 | 0 |

Joint consensus fixes the specific global tie that defeated December 7. However,
two identical singletons swapping positions two cells apart produce an unchanged
image. The unique maximum-score assignment is stationary (total 15), while the true
swap scores 6.68. The candidate emits (0,0), contradicts the supplied (2,0) motion
twice, and rejects it in all 200 cases. This is objective misspecification, not a
solver tie-breaking bug. The stationary and swap scenes are observationally
indistinguishable: requiring rejection for one and retention for the other cannot
be satisfied using these frames alone. November's signature/velocity experiments
already exposed related identity ambiguity; today's new evidence is that consensus
across optimal joint assignments does not resolve it either. Do not extend this
score-based certificate without intervention evidence or explicit alternative causal
models. A unique optimizer is not a physical identity certificate.

Public evaluation was skipped under the stopping rule; official access was not
tested, not declared unavailable. No completion, speedup, held-out or RHAE claim.
No competition submission. Enumeration's larger-scene abstention and computational
cost remain unvalidated for deployment.

## Validation and provenance

Main/base 24a5f4173ecb2fadf88360b38c0a77bad8175b65. Inspected remote main,
daily/research branches, history, plan, memory, December 6/7 reports and prior
assignment/identity results. Connected GitHub query found no open PRs. Fresh isolated
clone /private/tmp/hw-research-20261208 preserved the original tracked checkout.

Candidate: 24 tests (nine added), formatting/lint and notebook source equality plus
compilation of all ten modules pass. Separate audit checks all 3,200 rows, prior RNG,
belief arithmetic, support, contradictions, rejection, summary and crossing geometry.
An independent Cartesian-product oracle verifies joint consensus on 100 random small
singleton scenes. Deterministic benchmark replay is byte-identical.

Candidate removed; production/tests/scripts equal main. Final baseline: 15 tests,
format/lint and identical ten-module packaging checks pass. Archived candidate patch
includes tests and passes application check. Python 3.14.8, pytest 9.2.0, ruff 0.17.6;
no Python 3.12 execution claim. Only report and research-plan entry are committed.

Ignored evidence: experiments/results/2026-12-08-joint-motion/ contains protocol,
runner, baseline package, raw records, summary, audit, candidate patch, dependency
inventory and both validation logs. Mirrored with SHA256 verification into the original
workspace. Reproduce from main by applying candidate.patch, running benchmark.py with
PYTHONPATH=.:experiments/results/2026-12-08-joint-motion, then audit.py with PYTHONPATH=.
Run validate.py candidate for tests, lint and packaging. Merge the record only.

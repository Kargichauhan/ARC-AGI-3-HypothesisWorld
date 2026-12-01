# Update-sensitive information — 2026-12-01

Decision: **reject the candidate; merge this negative research record**.

## Hypothesis and protocol

Expected one-step belief movement should favor diagnostic interventions over saturated
hypothesis disagreement. Unlike September 17's posterior likelihood rollouts and
November 2's compatibility score, this experiment uses the existing engine's own
non-Bayesian update operator. November 25 improved motion prediction but regressed
public completion; this experiment isolates information scoring rather than changing
prediction weights again.

Base/main: `24a5f4173ecb2fadf88360b38c0a77bad8175b65`. Inspected freshly cloned main,
remote daily/research branches, history, research plan, automation memory, and relevant
September 26, November 2 and November 25 reports. Connected PR search found none.
An isolated checkout preserved original tracked files. No unmerged code incorporated.

Protocol recorded before measurement: each of three supplied-rule diagnostic families
must achieve >=95% correct choices, pooled improvement >=20 percentage points;
known progress/hazard controls >=95% with <=5-point regression. A null family with
identical predictions and unequal beliefs must score zero within 1e-12 in >=95% of
200 seeds. Public testing was conditional: five games, F, seeds 0/1/2, 100 actions,
>=1 extra level, no per-game loss, <=2x runtime. No threshold retuning.

## Smallest implementation

Replace only `HypothesisEngine.disagreement`: normalize existing effective beliefs,
use each prediction as a surrogate outcome, apply existing similarity thresholds,
belief increments/caps, complexity penalties and rejection conditions without mutation,
then average total-variation distance from the original normalized weights.
Freeze the population; do not simulate new rule generation or pruning. Partial
predictions remain partial, so they are not guaranteed realizable observations.
This is an update-sensitivity heuristic, not Bayesian information gain. Score scaling
also changes; this experiment does not isolate scale from semantics.

## Synthetic evidence

200 paired seeds per family, seed 20261201+s, randomized action labels/order and
belief skew q in [.2,.8]. Diagnostics have two rules with beliefs .99q/.99(1-q).
The distractor has two saturated full-motion rules at .99 each. Full-motion patterns
agree on all fields except direction: similarity 10.5/13 exceeds the .72 support
threshold. Thus both saturated rules remain unchanged under either outcome.
Controls give the empirical model eight progress/hazard observations per action.
E selector with default weights; planning is disabled to isolate information scoring.

| Family | Baseline correct /200 | Candidate correct /200 |
|---|---:|---:|
| Changed diagnostic | 0 | 200 |
| Terminal diagnostic | 0 | 200 |
| Full-motion diagnostic | 0 | 200 |
| Known progress | 200 | 200 |
| Known hazard | 200 | 200 |
| Identical-prediction null (zero score) | 200 | 0 |

2,400 arm records; deterministic replay is byte-identical. The benchmark took about
0.19 seconds initially; this is fixture runtime, not an agent speedup estimate.
All choice/control gates pass; **the null gate fails completely**. Candidate null
scores range .001242–.096874 despite identical outcome predictions.

An independent analytic audit checks all 400 null scores, record identities, choices,
finite scores and summary counts. With b1=.99q, b2=.99(1-q), both identical rules
receive +.22 (capped at .99), so normalized belief movement is
`abs(q - min(.99,b1+.22)/(min(.99,b1+.22)+min(.99,b2+.22)))`.
It is outcome-independent drift, not an informative observation. The initial audit
omitted the cap; correcting that audit formula reproduces every measured null score.

These are supplied-rule decisions, not online learning or independent ARC tasks.
The synthetic failure stopped the conditional public benchmark. Official access was
not tested this run; no claim of unavailability, completion improvement, or RHAE.

## Validation and disposition

Candidate: 19 tests pass, including four new cases. An existing entropy-specific
lower-bound assertion was changed from .5 to zero for the new score scale; its initial
failure is retained. Formatting/lint and all ten notebook source/compile checks pass.
Candidate implementation and tests were archived then removed. Final baseline:
15 tests, formatting/lint and ten notebook checks pass; production matches main.
Archived patch application checks pass. Existing local test imports stalled; a fresh
isolated Python 3.12 environment with pytest 9.2.0 and ruff .17.6 completed validation.

Ignored evidence: `experiments/results/2026-12-01-update-sensitive-information/`
contains frozen protocol, source/patch/tests, runner, raw records, replay, independent
audit, validation and hash manifest. Reproduce by applying candidate.patch to main,
then running benchmark.py and audit.py from that directory with PYTHONPATH=.
Raw evidence is local and mirrored to the original workspace, not pushed.

Reject raw belief movement as an information proxy. A future experiment could center
updates around their expected drift, but must separately test partial-outcome semantics
and scale; no such repair was tuned or retained here.

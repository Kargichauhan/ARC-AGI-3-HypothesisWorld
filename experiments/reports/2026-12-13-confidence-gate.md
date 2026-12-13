# Evidence-qualified root planning — 2026-12-13

Decision: **reject candidate; merge negative research record**.

## Hypothesis and frozen criteria

Main assigns confidence 1 to a successor seen once. Replacing root admission with
a Wilson lower bound (z=1.96) might reduce unsupported planning while retaining rapid
deterministic learning. Only the root gate changes: empirical probabilities, selected
successor, value weights, recursive rollout and .68 threshold remain unchanged.
This differs from October 7's joint-outcome utility and recent identity experiments.

Frozen pilot: 1,000 paired seeds each for binary-successor probability .5, .6 and 1;
32 observations per stream. Both gates required: <=5% admissions at n=16 and n=32
for each unreliable family, and >=95% deterministic admission by observation five.
Public evaluation conditional on passing; no retuning. The five-observation budget
is a chosen practical constraint, not a statistical law. Its conflict with this bound
is analytically predictable: this pilot quantifies the tradeoff rather than claiming
a surprising statistical discovery.

## Results

192,000 arm-prefix records from 3,000 paired streams, using production models/planners.
Positive root value denotes admission; identical observations feed both arms.

| True modal probability | Baseline admissions n=16 / n=32 | Candidate n=16 / n=32 |
|---|---:|---:|
| .5 | 248 / 55 | 1 / 1 |
| .6 | 346 / 193 | 3 / 5 |
| 1 | 1,000 / 1,000 | 1,000 / 1,000 |

Denominators 1,000. False-admission gates pass. However, deterministic admission
first occurs at n=9 in every candidate stream versus n=1 on main. At n=5, main
admits 1,000/1,000, candidate 0/1,000: **budget gate fails**. For unanimous evidence,
the bound is n/(n+1.96²), first crossing .68 at nine. Eight extra observations are
required; this is not an end-to-end action-count measurement.

Ever admitted over 32 looks: baseline 1,000 in both unreliable families; candidate
9 at .5 and 20 at .6. These are descriptive repeated-monitoring results. Wilson
fixed-binomial coverage does not imply coverage after modal selection or repeated
looks. This heuristic is not a calibrated posterior or safety guarantee. Binary
streams are not independent ARC tasks; root-only conservatism leaves recursive
uncertainty untreated.

Candidate removed. Public evaluation skipped under the stopping rule; official
access untested, not declared unavailable. No completion, RHAE, held-out or runtime
improvement claim, no competition submission. Future work should value planning and
information jointly under an action budget rather than imposing this hard bound.

## Validation and provenance

Base main 24a5f4173ecb2fadf88360b38c0a77bad8175b65. Fetched remote daily branches,
reviewed main plan/history, memory and December 8 / October 7 reports. GitHub public
API returned no open PRs. Isolated network clone /private/tmp/hw-confidence-20261213
preserves original tracked checkout. Initial local clone stalled and was interrupted.

Candidate: 18 tests (three new); restored final baseline: 15 tests. Both pass format,
lint and notebook source equality/compilation of all ten modules. Audit checks all
192,000 rows, RNG, pairing, rates, planner values, primary gates and admission counts.
Independent bound verification uses numerical score-test inversion. Records and
summary replay byte-identically. Candidate patch applies; final production/tests/
scripts equal main. Python 3.14.8, pytest 9.2.0, ruff 0.17.7; no Python 3.12 claim.

Ignored evidence: experiments/results/2026-12-13-confidence-gate/ includes protocol,
baseline package, candidate patch including tests, runner, raw JSONL, summary, audit,
validation logs, dependencies and replay hashes. Mirrored with SHA256 verification to
the original workspace. From main, apply candidate.patch, run benchmark.py with
PYTHONPATH=.:<evidence-directory>, then audit.py and validate.py candidate. Only this
report and the research-plan entry are committed.

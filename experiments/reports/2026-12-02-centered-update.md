# Centered update dispersion — 2026-12-02

Decision: **reject candidate; merge negative research record**.

## Hypothesis and design

Center simulated belief updates around their expected vector, rather than the prior,
to remove outcome-independent drift while preserving diagnostic action selection.
This follows December 1's failed raw update movement experiment but adds a compatible
partial-description null gate. It is update sensitivity, not Bayesian information gain.
Only disagreement scoring changes; learning, proposals, planning and weights stay fixed.
For outcome weights p and normalized update vectors u, score is
`sum_j p_j * TV(u_j, sum_k p_k*u_k)`. Population is frozen; predictions themselves
serve as surrogate outcomes. A zero-mass update falls back to the prior.

Fresh origin clone: main `24a5f4173ecb2fadf88360b38c0a77bad8175b65`.
Inspected remote daily/research branches, git history, main research plan, automation
history and December 1/November 2 reports. Open PR search returned none. Isolated
checkout preserves original tracked files. No unmerged implementation retained.

Protocol saved before implementation/measurement: each diagnostic >=190/200 correct,
pooled gain >=20 percentage points; each control >=190/200 and <=5-point regression;
identical and compatible-refinement nulls each >=190/200 scores zero within 1e-12.
Public cohort conditional on all synthetic gates: five games, F, seeds 0/1/2,
100 actions, >=1 extra level, no per-game regression, <=2x runtime. No retuning.

## Evidence

200 paired seeds per family (`20261202+s`), randomized action IDs/order and belief
skew q in [.2,.8]. Reused December 1 supplied-rule fixtures with new seeds and added
compatible refinement: `changed=True` versus a fully specified motion outcome that
also has `changed=True`. Null rules have beliefs .99q and .99(1-q). Diagnostic
competitor has two saturated, full-motion rules. E selector isolates information;
progress/hazard controls supply eight empirical model observations per action.

| Family | Baseline correct /200 | Candidate correct /200 |
|---|---:|---:|
| Changed diagnostic | 0 | 200 |
| Terminal diagnostic | 0 | 200 |
| Full-motion diagnostic | 0 | 200 |
| Known progress | 200 | 200 |
| Known hazard | 200 | 200 |
| Identical-prediction null | 200 | 200 |
| Compatible-refinement null | 0 | 0 |

2,800 arm records. Candidate compatible-null scores .078031–.172533 fail the gate.
Centering removes the identical-prediction drift but cannot repair surrogate semantics:
the full rule matches the sparse surrogate on only 2/13 similarity weight, while the
sparse rule matches the full surrogate completely. Omitted values become mismatches.
For the compatible pair, with capped supported beliefs a and b, the two first-rule
posterior weights are u=a/(a+.28*b2) and v=a/(a+b). Independently computed score
`2*q*(1-q)*abs(u-v)` matches every compatible candidate score to 1e-12.

Independent audit verifies all 2,800 record identities, RNG draws, choices, finite
scores, summary counts, and 800 analytic null scores. Replay is byte-identical.
Initial fixture runtime ~0.249 seconds is not an agent speed result. These are
supplied-rule tests, not ARC task solves. Synthetic failure stops conditional public
testing; official access was not tested, and no unavailability, completion or RHAE
claim is made.

## Verification and disposition

Candidate: 21 tests (six new and one entropy-scale assertion adapted), format/lint,
and ten notebook module source/compile checks pass. Initial lint found an unused
loop variable; removing it changed no behavior and replay matched. Candidate patch
archived and removed. Final baseline: 15 tests, format/lint and ten notebook checks
pass; production matches main; archived patch passes application check.

Only this report and RESEARCH_PLAN.md are committed. Raw protocol, runner, baseline,
patch/tests, records/replay, audit, validation and SHA-256 manifest are ignored under
`experiments/results/2026-12-02-centered-update/`, mirrored to the original workspace.
Reproduce by applying candidate.patch to main, then running benchmark.py with
PYTHONPATH=. and audit.py in that result directory. Runtime reused isolated Python
3.12 environment from December 1. No competition submission or held-out evaluation.

Reject centered surrogate updates. Future work needs a defensible observation model
for partial predictions before another update-based information heuristic is justified.

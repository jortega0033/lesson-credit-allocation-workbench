# Lesson Credit Allocation Workbench

Independent music and tutoring school lesson credit planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8875/ in Chrome.

    python -m lesson_credit_allocation_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline assignment engine for exact credit coverage, expiry and checked reschedules. Extend it to family pools, partial credits, corrections and portable reconciliation.

**Score.** Count wrong covered-session totals, expiry costs and invalid assignments against independent exhaustive references. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove credit coverage and check a lesson moved across expiry. Match covered count and exact expiry score on 280 exhaustive cases. Moving the worked B lesson to expiry reduces coverage from two to one. | 85 | [#1](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/1) |
| 2 | Shared learner pools. Sixty small family allocations match exact reference coverage. | 88 | [#9](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/9) |
| 3 | Half and multi-credit sessions. Seventy constrained bundles reproduce the independent optimum. | 91 | [#10](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/10) |
| 4 | Cancellations and credits back. Eighty revisions reconcile every restored credit. | 89 | [#11](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/11) |
| 5 | Imported lesson histories. Fifty verified migrations retain attendance and pack provenance. | 87 | [#12](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/12) |
| 6 | Reconciliation report bundles. Thirty archived terms replay each assignment and uncovered lesson. | 92 | [#13](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/13) |

Phase 1 is estimated at 85 engineer hours. The full program is estimated at 532 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).

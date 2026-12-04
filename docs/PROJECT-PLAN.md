# Lesson Credit Allocation Workbench

Phase 1 of [the program](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Cover the right lessons | Match a whole credit to each eligible session | The original worked case covers both |
| See a reschedule's effect | Recompute when a lesson moves across expiry | The new revision covers one and keeps the original |
| Share credit decisions | Export assignments, counts and proof status | The saved report reproduces every pack key |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable inputs and exact results. Exports retain the source revision.

Phase 1 uses original fictional learner keys, up to 200 sessions and 40 credit packs. Sessions each use one whole credit. Input data is entered locally.

### Core method

1. Use a separate graph for each learner key. A pack contributes a bounded count and eligible subject keys over a half-open date interval. The graph connects source to packs with count capacities, eligible packs to sessions with capacity one, and sessions to sink with capacity one.
2. Use exact integer min-cost flow. Give pack-to-session edges the ordered expiry rank as cost and prefer stable keys on equal path costs. Find shortest residual augmenting paths until exhausted, including reverse edges. Primary score is covered sessions. Secondary score is total expiry rank.
3. Validate every assignment against date, subject and count. Verify maximum coverage with a residual cut and minimum expiry cost with a full residual reduced-cost check. Save the original inputs and exact witnesses. A moved or cancelled session creates a new revision and recomputes coverage.
4. Compare with an independent tiny assignment enumerator. Keep a pinned scale run of 200 sessions with a hand-derived perfect coverage score.

### Data contracts

- Pack has owner key, subjects, remaining whole units, effective and expiry dates. Session has owner, subject and day. Results have assignments, uncovered IDs, remaining units, exact rank cost and proof status.
- A plan revision retains both source states after a session change.

### Local workflow and failure boundaries

Open the two-lesson example, move B to the expiry day and export both checked plans. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. For one learner, pack P1 has one A or B credit on [0,5) and P2 has one A-only credit on [0,10). An A lesson at day two and B lesson at day four are both covered by P2 and P1 respectively.
2. Move the B lesson to day five. Only A remains covered and it uses P1 by earliest expiry. At the expiry day a credit is out of range.
3. LA-Large has 10 learner keys. Each has four five-unit packs eligible for their subject on [0,21) and 20 sessions at days one through twenty. All 200 sessions must be covered.

Match covered count and exact expiry score on 280 exhaustive cases. Moving the worked B lesson to expiry reduces coverage from two to one.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/lesson-credit-allocation-workbench/issues/1) lists the finish line. Estimated effort is 85 engineer hours.

1. Match covered count and exact expiry score on 280 exhaustive cases. Moving the worked B lesson to expiry reduces coverage from two to one.
2. Independently verify assignments, cut capacity and reduced costs on each exact result. A corrupt proof fails.
3. Complete the pinned 200-session case within 60 seconds on the recorded CPU. In offline Chrome, save, reopen and export both worked revisions.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 LA-01 Define lesson and credit pack inputs | The current scaffold | 13 |
| 2 | #3 LA-02 Build the exact credit matching network | #2 LA-01 | 14 |
| 3 | #4 LA-03 Prove coverage and earliest expiry score | #3 LA-02 | 18 |
| 4 | #5 LA-04 Compare every small eligible assignment | #2 LA-01 | 14 |
| 5 | #6 LA-05 Build lesson and pack review screens | #4 LA-03 | 13 |
| 6 | #7 LA-06 Connect offline credit replay and export | #5 LA-04, #6 LA-05 | 13 |

Freeze inputs in LA-01. The engine follows LA-02 and LA-03. Reference work in LA-04 can start after input format is fixed. The browser and verification tickets bring the results together.

# Chase Baker

I run a trading-card business (ChasingCards) and build the software that runs it: optimization for what to buy and how to price it, decision models for what to grade, agent workflows with human approval gates for store operations, and the measurement to know whether any of it works. USC Computer Science & Business, Dec 2026.

My rule for AI systems is that they are **measured before they are trusted** — tested scripts compute every number, models orchestrate and classify, humans hold the approval gates, and every claim ships with the experiment that backs it.

## Where to start, by what you're hiring for

| You care about | Start here | Try it (60 s) |
|---|---|---|
| AI agents (tool use, gates, exactly-once, evals) | cardshop-agents — in progress, link added when it's public | — |
| iPhone apps (Swift, on-device text recognition, offline sync) | [slab-watch-ios](https://github.com/chasebak/slab-watch-ios) | [47-second video](https://github.com/chasebak/slab-watch-ios#readme) |
| Computer vision in Python (live video, model choice, tests) | [doorbell-watcher](https://github.com/chasebak/doorbell-watcher) | — |
| ML (model selection, validation, calibration) | [cardsegments](https://github.com/chasebak/cardsegments) | [Buy List Explorer](https://chasebak.github.io/cardsegments/) |
| ML on public data (team project) | [aquala](https://github.com/chasebak/aquala) | [Water Check](https://chasebak.github.io/aquala/) |
| Optimization under uncertainty | [milo](https://github.com/chasebak/milo) | [Restock Explorer](https://chasebak.github.io/milo/) |
| Decisions under uncertainty / ROI | [grace-grading-roi](https://github.com/chasebak/grace-grading-roi) | [Grading Play Calculator](https://chasebak.github.io/grace-grading-roi/play/) · [Hand GRACE a Budget](https://chasebak.github.io/grace-grading-roi/) |
| Estimation from partial data / forecasting | [ordergaps](https://github.com/chasebak/ordergaps) | — |

Every number on the explorer and calculator pages comes from the repo's tested Python: the explorers only display precomputed results, and the calculator's browser formulas are tested against the Python engine.

## The repos

- **[milo](https://github.com/chasebak/milo)** — the production restock + pricing optimizer behind my business: a two-stage stochastic MILP (Pyomo GDP → HiGHS) with gamma-Poisson demand shrinkage, kinked elasticities, an out-of-sample scorecard, and a constraint ladder that prices each real business rule. On demand it never saw, the optimizer returns 0.786 per restock dollar vs 0.763 for a careful greedy list (synthetic).
- **cardshop-agents** (in progress) — the agent that runs my consignment operation, rebuilt clean-room on a synthetic storefront: a tool-use loop where code owns the step order, one approval gate per run, a vendor scope bound in code, exactly-once bookkeeping, and 30 incident-based eval tasks graded on the end state. It goes public once its real model runs are recorded.
- **[cardsegments](https://github.com/chasebak/cardsegments)** — segmentation and a pre-registered grouped k-fold model ladder for graded-card liquidity, with leakage checks, null controls and a parked-capital KPI at a cost-derived threshold. Synthetic data; real-data results stay private.
- **[grace-grading-roi](https://github.com/chasebak/grace-grading-roi)** — should you grade this card? NPV-per-dollar ranking with partial-pooled gem rates, data-quality gates tested as a classifier, and a budget backtest against an exact-knapsack oracle: GRACE captures 0.857 of the best batch's value vs 0.336 for a common heuristic (synthetic). Its Grading Play Calculator compares PSA and TAG service levels with every payment and payout valued from the day it actually happens.
- **[slab-watch-ios](https://github.com/chasebak/slab-watch-ios)** — the iPhone app behind my slab buying, as a small public edition with made-up cards: it reads a graded card's label on the phone, shows what price to take, and keeps working offline. Demo video on the page.
- **[box-order-solver](https://github.com/chasebak/box-order-solver)** — which 12 boxes to buy for one shipping bill: an exact integer program with bulk prices and stock limits, checked against a full search on 60 random problems. Made-up prices.
- **[doorbell-watcher](https://github.com/chasebak/doorbell-watcher)** — local AI person detection for a Ring doorbell: YOLO11 on live video, phone alerts, clip descriptions and plain-English clip search. Picked from 5 measured model setups; 55 of 55 visitor clips caught in cross-validation on one day of real video. Home footage stays private.
- **[aquala](https://github.com/chasebak/aquala)** — how much water should a large Los Angeles building use? USC CSCI 461 team project with Divyanshu Yadav, Vishal Kumar and Zeyu Lei: 7 public data sources, 8,146 buildings, median error 30.3% vs 41.7% for the property-type median on unseen buildings, with leak and bias audits.
- **[ordergaps](https://github.com/chasebak/ordergaps)** — how big is the whole store? Exact sequential order-number arithmetic, a temporal allocation model, and a leak-free rolling forecast backtest, all validated against a simulator with ground truth.
- **[Collectors (private) — case study](collectors-case-study.md)** — the FastAPI + SQLite app behind my card decisions: OpenCV centering, a local vision gate, GRACE and price movers, with 396 test files and CI. Private; walkthrough on request.

These are public re-implementations, clean copies and studies drawn from my private systems, built in October–December 2026 with the same Claude Code agent workflows my resume describes — the velocity is part of the point. Production data stays private; the card-business repos run end to end on synthetic data, and real-data results appear only as labeled aggregates.

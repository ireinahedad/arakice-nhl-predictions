# Track record

Generated 2026-12-22T19:23:12.619Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**275 settled games** · 11 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 275 | 0.6674 | 0.2373 | 59.6% |
| Home −1.5 | 275 | 0.5702 | 0.1921 | — |
| Away −1.5 | 275 | 0.5523 | 0.1850 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 4 | 27.3% | 25.0% |
| 0.3-0.4 | 24 | 35.7% | 29.2% |
| 0.4-0.5 | 69 | 44.8% | 36.2% |
| 0.5-0.6 | 83 | 54.6% | 45.8% |
| 0.6-0.7 | 63 | 64.3% | 63.5% |
| 0.7-0.8 | 29 | 73.6% | 69.0% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-21 | CAR @ VGK | 40.1% | 1–4 | [3cb8de4](https://github.com/ireinahedad/arakice-nhl-predictions/commit/3cb8de4ea3a90ba78a97a383aa6e84340e348f68) |
| 2026-12-21 | UTA @ VAN | 31.0% | 1–5 | [3cb8de4](https://github.com/ireinahedad/arakice-nhl-predictions/commit/3cb8de4ea3a90ba78a97a383aa6e84340e348f68) |
| 2026-12-21 | STL @ FLA | 58.1% | 7–5 | [3cb8de4](https://github.com/ireinahedad/arakice-nhl-predictions/commit/3cb8de4ea3a90ba78a97a383aa6e84340e348f68) |
| 2026-12-21 | CBJ @ PHI | 50.5% | 4–3 (OT) | [3cb8de4](https://github.com/ireinahedad/arakice-nhl-predictions/commit/3cb8de4ea3a90ba78a97a383aa6e84340e348f68) |
| 2026-12-21 | WSH @ TOR | 40.6% | 3–0 | [3cb8de4](https://github.com/ireinahedad/arakice-nhl-predictions/commit/3cb8de4ea3a90ba78a97a383aa6e84340e348f68) |
| 2026-12-20 | SEA @ COL | 77.1% | 4–5 (OT) | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | NSH @ NJD | 56.6% | 3–2 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | NYR @ NYI | 51.2% | 3–4 (OT) | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | ANA @ EDM | 61.0% | 2–3 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | LAK @ BUF | 62.4% | 2–5 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | TBL @ DET | 42.4% | 1–4 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | DAL @ WPG | 42.2% | 5–3 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-20 | PHI @ BOS | 47.2% | 4–1 | [84acd6b](https://github.com/ireinahedad/arakice-nhl-predictions/commit/84acd6b671c780e3140a22d972828a06bf764465) |
| 2026-12-19 | SJS @ VAN | 38.8% | 2–1 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | TBL @ TOR | 37.4% | 5–1 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | STL @ WSH | 61.4% | 5–2 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | LAK @ CBJ | 47.1% | 5–6 (SO) | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | MTL @ MIN | 60.6% | 4–3 (OT) | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | DAL @ WPG | 43.2% | 2–4 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | UTA @ EDM | 60.6% | 2–3 (OT) | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | CGY @ FLA | 71.9% | 1–4 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-19 | BOS @ NJD | 65.8% | 2–5 | [12ea4e0](https://github.com/ireinahedad/arakice-nhl-predictions/commit/12ea4e098cbbf604788f1fe24c75cb16c6017b01) |
| 2026-12-18 | NYI @ VGK | 62.8% | 3–2 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | CAR @ COL | 51.7% | 4–3 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | ANA @ MIN | 65.8% | 2–3 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | MTL @ BUF | 53.5% | 3–4 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | NSH @ NYR | 48.8% | 5–1 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | DET @ PHI | 64.4% | 2–5 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | SEA @ PIT | 66.0% | 4–5 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | CHI @ OTT | 75.1% | 5–1 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |

_Model estimates. Not financial, legal or betting advice._

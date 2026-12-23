# Track record

Generated 2026-12-23T19:02:54.664Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**286 settled games** · 0 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 286 | 0.6710 | 0.2390 | 59.4% |
| Home −1.5 | 286 | 0.5716 | 0.1928 | — |
| Away −1.5 | 286 | 0.5509 | 0.1843 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 4 | 27.3% | 25.0% |
| 0.3-0.4 | 25 | 35.8% | 32.0% |
| 0.4-0.5 | 72 | 44.7% | 36.1% |
| 0.5-0.6 | 87 | 54.7% | 47.1% |
| 0.6-0.7 | 65 | 64.4% | 61.5% |
| 0.7-0.8 | 30 | 73.7% | 70.0% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-22 | SJS @ SEA | 46.1% | 5–2 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | VGK @ ANA | 53.3% | 1–3 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | WPG @ NSH | 59.2% | 3–2 (SO) | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | CGY @ DAL | 74.1% | 2–5 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | LAK @ MIN | 64.1% | 9–3 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | STL @ TBL | 69.1% | 2–1 (SO) | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | BOS @ NYI | 51.1% | 2–5 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | NJD @ NYR | 40.4% | 2–3 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | BUF @ PIT | 45.9% | 4–3 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | MTL @ CBJ | 37.2% | 3–4 (OT) | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
| 2026-12-22 | TOR @ DET | 59.0% | 3–6 | [f60e845](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f60e845c7b0dfdee9eebf9f89ac14e2b806e7a4e) |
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

_Model estimates. Not financial, legal or betting advice._

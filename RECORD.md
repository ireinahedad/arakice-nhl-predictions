# Track record

Generated 2026-12-08T23:35:48.235Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**196 settled games** · 0 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 196 | 0.6654 | 0.2362 | 60.7% |
| Home −1.5 | 196 | 0.5540 | 0.1851 | — |
| Away −1.5 | 196 | 0.5631 | 0.1900 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 3 | 26.4% | 33.3% |
| 0.3-0.4 | 17 | 35.4% | 29.4% |
| 0.4-0.5 | 52 | 45.0% | 30.8% |
| 0.5-0.6 | 64 | 54.6% | 46.9% |
| 0.6-0.7 | 39 | 64.5% | 64.1% |
| 0.7-0.8 | 18 | 72.9% | 66.7% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-06 | WPG @ ANA | 58.1% | 3–4 | [a81a186](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a81a1865df28c71a7b8fa6527b6d3bbadc229223) |
| 2026-12-06 | BUF @ SEA | 39.5% | 3–5 | [a81a186](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a81a1865df28c71a7b8fa6527b6d3bbadc229223) |
| 2026-12-06 | OTT @ MTL | 47.9% | 2–1 | [a81a186](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a81a1865df28c71a7b8fa6527b6d3bbadc229223) |
| 2026-12-06 | EDM @ CHI | 33.5% | 4–2 | [a81a186](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a81a1865df28c71a7b8fa6527b6d3bbadc229223) |
| 2026-12-06 | NSH @ STL | 62.4% | 4–5 (OT) | [a81a186](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a81a1865df28c71a7b8fa6527b6d3bbadc229223) |
| 2026-12-05 | UTA @ LAK | 47.4% | 1–4 | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | DAL @ VAN | 22.7% | 5–2 | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | PHI @ MIN | 69.7% | 1–2 | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | TBL @ OTT | 46.2% | 0–4 | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | COL @ NYR | 48.2% | 4–3 (OT) | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | TOR @ CAR | 70.0% | 3–4 (OT) | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-05 | WPG @ VGK | 60.0% | 2–3 | [60655fc](https://github.com/ireinahedad/arakice-nhl-predictions/commit/60655fcd5923eea2376f8dd1b382b5ebfe353dd6) |
| 2026-12-04 | SEA @ ANA | 64.0% | 4–7 | [b896d4f](https://github.com/ireinahedad/arakice-nhl-predictions/commit/b896d4f58e4fce8db6e1cd3be2c32df4ec50d7c9) |
| 2026-12-04 | BUF @ VAN | 37.5% | 6–4 | [b896d4f](https://github.com/ireinahedad/arakice-nhl-predictions/commit/b896d4f58e4fce8db6e1cd3be2c32df4ec50d7c9) |
| 2026-12-04 | CHI @ STL | 77.9% | 0–3 | [b896d4f](https://github.com/ireinahedad/arakice-nhl-predictions/commit/b896d4f58e4fce8db6e1cd3be2c32df4ec50d7c9) |
| 2026-12-04 | SJS @ NYI | 65.5% | 3–2 | [b896d4f](https://github.com/ireinahedad/arakice-nhl-predictions/commit/b896d4f58e4fce8db6e1cd3be2c32df4ec50d7c9) |
| 2026-12-03 | DAL @ SEA | 36.9% | 3–4 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | UTA @ VGK | 59.8% | 1–6 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | MIN @ LAK | 43.0% | 5–3 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | CHI @ NSH | 71.4% | 0–6 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | BUF @ CGY | 42.3% | 4–0 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | WSH @ EDM | 55.3% | 2–4 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | NYI @ PHI | 44.1% | 3–2 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | FLA @ TOR | 44.5% | 2–1 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | NJD @ OTT | 55.4% | 5–1 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | COL @ DET | 43.5% | 4–0 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | SJS @ NYR | 66.6% | 3–10 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-03 | CBJ @ CAR | 70.3% | 3–2 | [34b5953](https://github.com/ireinahedad/arakice-nhl-predictions/commit/34b5953db2777ef9789c592429d9cc4c1d7b5549) |
| 2026-12-02 | WPG @ UTA | 62.1% | 5–6 (SO) | [cd57032](https://github.com/ireinahedad/arakice-nhl-predictions/commit/cd5703259f6ecad28ca0e663627cb637c20a399e) |
| 2026-12-02 | PIT @ STL | 59.7% | 3–2 | [cd57032](https://github.com/ireinahedad/arakice-nhl-predictions/commit/cd5703259f6ecad28ca0e663627cb637c20a399e) |

_Model estimates. Not financial, legal or betting advice._

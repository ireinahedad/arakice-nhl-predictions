# Track record

Generated 2026-12-13T04:32:35.270Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**205 settled games** · 13 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 205 | 0.6637 | 0.2356 | 61.0% |
| Home −1.5 | 205 | 0.5618 | 0.1887 | — |
| Away −1.5 | 205 | 0.5579 | 0.1877 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 3 | 26.4% | 33.3% |
| 0.3-0.4 | 17 | 35.4% | 29.4% |
| 0.4-0.5 | 55 | 44.9% | 32.7% |
| 0.5-0.6 | 66 | 54.6% | 48.5% |
| 0.6-0.7 | 41 | 64.4% | 63.4% |
| 0.7-0.8 | 20 | 73.1% | 70.0% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-11 | LAK @ SJS | 40.4% | 2–5 | [9312348](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9312348ad5d7eaf65464f74c7c3a86c56ae50049) |
| 2026-12-11 | NYR @ DET | 46.1% | 5–4 (OT) | [9312348](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9312348ad5d7eaf65464f74c7c3a86c56ae50049) |
| 2026-12-11 | CGY @ PHI | 65.7% | 0–4 | [9312348](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9312348ad5d7eaf65464f74c7c3a86c56ae50049) |
| 2026-12-11 | NYI @ CAR | 78.2% | 2–3 (OT) | [9312348](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9312348ad5d7eaf65464f74c7c3a86c56ae50049) |
| 2026-12-08 | SEA @ SJS | 54.4% | 4–5 (OT) | [bd1591c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bd1591cb693989911b458963ebeb0e0dc47c8022) |
| 2026-12-08 | COL @ STL | 50.1% | 2–5 | [bd1591c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bd1591cb693989911b458963ebeb0e0dc47c8022) |
| 2026-12-08 | NSH @ CGY | 42.2% | 5–6 | [bd1591c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bd1591cb693989911b458963ebeb0e0dc47c8022) |
| 2026-12-08 | EDM @ MIN | 61.9% | 5–1 | [bd1591c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bd1591cb693989911b458963ebeb0e0dc47c8022) |
| 2026-12-08 | CHI @ PIT | 71.1% | 3–5 | [bd1591c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bd1591cb693989911b458963ebeb0e0dc47c8022) |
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

_Model estimates. Not financial, legal or betting advice._

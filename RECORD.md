# Track record

Generated 2026-12-14T03:48:37.821Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**218 settled games** · 4 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 218 | 0.6674 | 0.2372 | 61.0% |
| Home −1.5 | 218 | 0.5572 | 0.1867 | — |
| Away −1.5 | 218 | 0.5581 | 0.1880 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 3 | 26.4% | 33.3% |
| 0.3-0.4 | 19 | 35.4% | 26.3% |
| 0.4-0.5 | 59 | 44.8% | 32.2% |
| 0.5-0.6 | 68 | 54.7% | 48.5% |
| 0.6-0.7 | 45 | 64.4% | 62.2% |
| 0.7-0.8 | 21 | 73.3% | 66.7% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-12 | VAN @ LAK | 76.8% | 3–2 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | NSH @ SEA | 40.5% | 3–2 (OT) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | WSH @ COL | 61.5% | 2–0 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | STL @ DAL | 60.4% | 4–8 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | ANA @ BUF | 58.7% | 2–3 (OT) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | VGK @ TOR | 42.1% | 3–4 (OT) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | EDM @ OTT | 57.9% | 1–0 (OT) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | FLA @ DET | 37.6% | 5–4 (SO) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | UTA @ CHI | 31.9% | 7–1 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | PIT @ TBL | 69.5% | 2–1 (SO) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | WPG @ MIN | 66.1% | 1–3 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | NJD @ BOS | 44.6% | 5–3 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | MTL @ CBJ | 49.4% | 5–2 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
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

_Model estimates. Not financial, legal or betting advice._

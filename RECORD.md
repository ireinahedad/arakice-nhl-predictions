# Track record

Generated 2026-12-18T17:43:55.670Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**245 settled games** · 8 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 245 | 0.6662 | 0.2367 | 60.0% |
| Home −1.5 | 245 | 0.5619 | 0.1887 | — |
| Away −1.5 | 245 | 0.5502 | 0.1844 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 4 | 27.3% | 25.0% |
| 0.3-0.4 | 21 | 35.7% | 28.6% |
| 0.4-0.5 | 61 | 44.9% | 34.4% |
| 0.5-0.6 | 77 | 54.7% | 46.8% |
| 0.6-0.7 | 53 | 64.5% | 62.3% |
| 0.7-0.8 | 26 | 73.5% | 69.2% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-17 | CAR @ UTA | 38.1% | 0–1 | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | DAL @ EDM | 55.4% | 1–5 | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | TOR @ NJD | 69.0% | 1–2 | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | STL @ BOS | 52.6% | 5–3 | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | CGY @ TBL | 75.1% | 3–4 (OT) | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | LAK @ PIT | 56.1% | 3–2 (OT) | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | DET @ WSH | 68.2% | 4–1 | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-17 | SEA @ CBJ | 60.5% | 3–4 (OT) | [06ded0e](https://github.com/ireinahedad/arakice-nhl-predictions/commit/06ded0ea837a617e5b65f94e5b0e1823bf5c900e) |
| 2026-12-16 | SJS @ VGK | 63.9% | 4–3 (SO) | [eb721ec](https://github.com/ireinahedad/arakice-nhl-predictions/commit/eb721ecd1c40c6517c66d1562dd8ff1a62caca35) |
| 2026-12-16 | NYI @ COL | 76.6% | 3–5 | [eb721ec](https://github.com/ireinahedad/arakice-nhl-predictions/commit/eb721ecd1c40c6517c66d1562dd8ff1a62caca35) |
| 2026-12-16 | VAN @ ANA | 70.4% | 2–4 | [eb721ec](https://github.com/ireinahedad/arakice-nhl-predictions/commit/eb721ecd1c40c6517c66d1562dd8ff1a62caca35) |
| 2026-12-16 | NYR @ PHI | 57.1% | 2–4 | [eb721ec](https://github.com/ireinahedad/arakice-nhl-predictions/commit/eb721ecd1c40c6517c66d1562dd8ff1a62caca35) |
| 2026-12-15 | WSH @ DAL | 51.5% | 3–1 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | NYI @ UTA | 56.8% | 3–2 (OT) | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | WPG @ STL | 58.7% | 2–1 (SO) | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | SEA @ NSH | 69.3% | 8–2 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | TOR @ MIN | 63.9% | 2–3 (OT) | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | LAK @ DET | 48.0% | 0–3 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | FLA @ BOS | 56.5% | 3–4 (OT) | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | CGY @ BUF | 66.0% | 3–4 (OT) | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | NYR @ NJD | 70.7% | 3–2 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | TBL @ PIT | 45.6% | 2–6 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-15 | CAR @ CBJ | 29.7% | 8–2 | [8b9f6ce](https://github.com/ireinahedad/arakice-nhl-predictions/commit/8b9f6ce6566934e8296ba151d96d5d64534fa8e2) |
| 2026-12-13 | TBL @ STL | 39.5% | 7–2 | [93863b6](https://github.com/ireinahedad/arakice-nhl-predictions/commit/93863b6844413a9cd76d46d0f408fc256678c63f) |
| 2026-12-13 | ANA @ TOR | 50.4% | 4–3 | [93863b6](https://github.com/ireinahedad/arakice-nhl-predictions/commit/93863b6844413a9cd76d46d0f408fc256678c63f) |
| 2026-12-13 | CBJ @ NYR | 60.2% | 1–2 | [93863b6](https://github.com/ireinahedad/arakice-nhl-predictions/commit/93863b6844413a9cd76d46d0f408fc256678c63f) |
| 2026-12-13 | BOS @ CAR | 79.9% | 1–4 | [93863b6](https://github.com/ireinahedad/arakice-nhl-predictions/commit/93863b6844413a9cd76d46d0f408fc256678c63f) |
| 2026-12-12 | VAN @ LAK | 76.8% | 3–2 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | NSH @ SEA | 40.5% | 3–2 (OT) | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |
| 2026-12-12 | WSH @ COL | 61.5% | 2–0 | [f41748c](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f41748cbb593c5572e57b2860d9f2d6f1f07cb9d) |

_Model estimates. Not financial, legal or betting advice._

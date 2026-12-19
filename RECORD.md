# Track record

Generated 2026-12-19T17:08:40.810Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**253 settled games** · 9 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 253 | 0.6676 | 0.2373 | 60.1% |
| Home −1.5 | 253 | 0.5619 | 0.1887 | — |
| Away −1.5 | 253 | 0.5518 | 0.1847 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 4 | 27.3% | 25.0% |
| 0.3-0.4 | 21 | 35.7% | 28.6% |
| 0.4-0.5 | 62 | 44.9% | 33.9% |
| 0.5-0.6 | 79 | 54.7% | 46.8% |
| 0.6-0.7 | 57 | 64.5% | 63.2% |
| 0.7-0.8 | 27 | 73.6% | 66.7% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-18 | NYI @ VGK | 62.8% | 3–2 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | CAR @ COL | 51.7% | 4–3 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | ANA @ MIN | 65.8% | 2–3 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | MTL @ BUF | 53.5% | 3–4 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | NSH @ NYR | 48.8% | 5–1 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | DET @ PHI | 64.4% | 2–5 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | SEA @ PIT | 66.0% | 4–5 (OT) | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
| 2026-12-18 | CHI @ OTT | 75.1% | 5–1 | [9e7fe97](https://github.com/ireinahedad/arakice-nhl-predictions/commit/9e7fe97249c8277c87ef7bd3ee36ff32b3e37b69) |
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

_Model estimates. Not financial, legal or betting advice._

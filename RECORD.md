# Track record

Generated 2026-12-20T17:21:36.042Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**262 settled games** · 8 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 262 | 0.6663 | 0.2367 | 59.9% |
| Home −1.5 | 262 | 0.5622 | 0.1888 | — |
| Away −1.5 | 262 | 0.5504 | 0.1841 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 4 | 27.3% | 25.0% |
| 0.3-0.4 | 23 | 35.9% | 26.1% |
| 0.4-0.5 | 64 | 44.9% | 35.9% |
| 0.5-0.6 | 79 | 54.7% | 46.8% |
| 0.6-0.7 | 61 | 64.4% | 62.3% |
| 0.7-0.8 | 28 | 73.5% | 67.9% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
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

_Model estimates. Not financial, legal or betting advice._

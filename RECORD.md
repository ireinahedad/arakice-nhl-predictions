# Track record

Generated 2026-11-28T20:10:25.423Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**152 settled games** · 0 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 152 | 0.6929 | 0.2493 | 55.3% |
| Home −1.5 | 152 | 0.5522 | 0.1841 | — |
| Away −1.5 | 152 | 0.6057 | 0.2084 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 2 | 28.3% | 50.0% |
| 0.3-0.4 | 12 | 34.8% | 25.0% |
| 0.4-0.5 | 39 | 44.9% | 35.9% |
| 0.5-0.6 | 55 | 54.3% | 43.6% |
| 0.6-0.7 | 30 | 64.4% | 56.7% |
| 0.7-0.8 | 11 | 73.1% | 54.5% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-11-27 | PIT @ BUF | 57.3% | 6–3 | [bc6f4dd](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bc6f4dd305288a889003351a4a3644bb1a5ab1e9) |
| 2026-11-27 | SEA @ EDM | 69.2% | 4–2 | [bc6f4dd](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bc6f4dd305288a889003351a4a3644bb1a5ab1e9) |
| 2026-11-27 | WPG @ NYI | 56.1% | 3–1 | [bc6f4dd](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bc6f4dd305288a889003351a4a3644bb1a5ab1e9) |
| 2026-11-27 | NYR @ CHI | 34.1% | 1–2 | [bc6f4dd](https://github.com/ireinahedad/arakice-nhl-predictions/commit/bc6f4dd305288a889003351a4a3644bb1a5ab1e9) |
| 2026-11-25 | SJS @ ANA | 63.4% | 0–7 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | CHI @ SEA | 57.5% | 3–1 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | MTL @ COL | 58.5% | 0–6 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | NSH @ DAL | 61.3% | 3–1 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | UTA @ MIN | 58.9% | 4–3 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | VAN @ DET | 70.6% | 1–5 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | WPG @ BOS | 60.1% | 4–2 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | NYR @ BUF | 51.2% | 1–5 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | CAR @ TBL | 51.3% | 3–1 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | OTT @ FLA | 46.5% | 3–5 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | STL @ NYI | 50.4% | 2–3 (SO) | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | CGY @ PIT | 60.6% | 6–3 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | PHI @ WSH | 61.7% | 3–7 | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-25 | NJD @ CBJ | 44.9% | 3–2 (SO) | [ca4d9fb](https://github.com/ireinahedad/arakice-nhl-predictions/commit/ca4d9fb054cb239d00ef6d3963cbd7e2eb08b813) |
| 2026-11-24 | VGK @ EDM | 51.9% | 5–3 | [280cac6](https://github.com/ireinahedad/arakice-nhl-predictions/commit/280cac6a451f2abdcd4604b0e2e21e1a73548333) |
| 2026-11-23 | MIN @ SJS | 34.5% | 5–2 | [a93695a](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a93695a22b8fe72cd2ca8f7aaf873fbb3d5a2751) |
| 2026-11-23 | ANA @ SEA | 43.1% | 2–3 | [a93695a](https://github.com/ireinahedad/arakice-nhl-predictions/commit/a93695a22b8fe72cd2ca8f7aaf873fbb3d5a2751) |
| 2026-11-22 | CHI @ VAN | 49.2% | 6–3 | [7705018](https://github.com/ireinahedad/arakice-nhl-predictions/commit/770501887f93803c294b97358d68ed01ab3c936e) |
| 2026-11-22 | EDM @ STL | 47.4% | 4–5 (SO) | [7705018](https://github.com/ireinahedad/arakice-nhl-predictions/commit/770501887f93803c294b97358d68ed01ab3c936e) |
| 2026-11-22 | PIT @ DAL | 68.0% | 0–1 | [7705018](https://github.com/ireinahedad/arakice-nhl-predictions/commit/770501887f93803c294b97358d68ed01ab3c936e) |
| 2026-11-22 | BUF @ TBL | 70.0% | 6–2 | [7705018](https://github.com/ireinahedad/arakice-nhl-predictions/commit/770501887f93803c294b97358d68ed01ab3c936e) |
| 2026-11-21 | MIN @ VAN | 29.7% | 3–4 (SO) | [f62b259](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f62b259a2faaace058ed8d1cd7095c2d1ada07ba) |
| 2026-11-21 | SEA @ SJS | 54.6% | 3–4 | [f62b259](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f62b259a2faaace058ed8d1cd7095c2d1ada07ba) |
| 2026-11-21 | ANA @ UTA | 60.6% | 2–3 | [f62b259](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f62b259a2faaace058ed8d1cd7095c2d1ada07ba) |
| 2026-11-21 | WSH @ BOS | 53.6% | 5–7 | [f62b259](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f62b259a2faaace058ed8d1cd7095c2d1ada07ba) |
| 2026-11-21 | CBJ @ TOR | 43.5% | 4–3 | [f62b259](https://github.com/ireinahedad/arakice-nhl-predictions/commit/f62b259a2faaace058ed8d1cd7095c2d1ada07ba) |

_Model estimates. Not financial, legal or betting advice._

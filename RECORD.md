# Track record

Generated 2026-12-03T15:05:41.710Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**168 settled games** · 0 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 168 | 0.6773 | 0.2419 | 58.3% |
| Home −1.5 | 168 | 0.5488 | 0.1825 | — |
| Away −1.5 | 168 | 0.5814 | 0.1977 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 2 | 28.3% | 50.0% |
| 0.3-0.4 | 13 | 35.0% | 23.1% |
| 0.4-0.5 | 43 | 44.9% | 32.6% |
| 0.5-0.6 | 60 | 54.5% | 45.0% |
| 0.6-0.7 | 33 | 64.4% | 60.6% |
| 0.7-0.8 | 14 | 73.1% | 64.3% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
| 2026-12-02 | WPG @ UTA | 62.1% | 5–6 (SO) | [cd57032](https://github.com/ireinahedad/arakice-nhl-predictions/commit/cd5703259f6ecad28ca0e663627cb637c20a399e) |
| 2026-12-02 | PIT @ STL | 59.7% | 3–2 | [cd57032](https://github.com/ireinahedad/arakice-nhl-predictions/commit/cd5703259f6ecad28ca0e663627cb637c20a399e) |
| 2026-12-02 | TBL @ MTL | 45.5% | 2–1 | [cd57032](https://github.com/ireinahedad/arakice-nhl-predictions/commit/cd5703259f6ecad28ca0e663627cb637c20a399e) |
| 2026-11-29 | VAN @ BOS | 77.1% | 3–4 (OT) | [700a882](https://github.com/ireinahedad/arakice-nhl-predictions/commit/700a882d8b6aba6234fc5379f8c91603b1e12279) |
| 2026-11-28 | EDM @ SEA | 37.7% | 3–2 (OT) | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | SJS @ COL | 70.6% | 3–6 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | ANA @ LAK | 57.1% | 4–5 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | UTA @ DAL | 55.9% | 4–7 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | NYI @ PHI | 45.9% | 2–1 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | NSH @ DET | 48.6% | 3–2 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | WPG @ NJD | 63.8% | 1–2 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | CGY @ NYR | 68.7% | 0–1 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | TOR @ PIT | 58.4% | 2–3 (OT) | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | OTT @ CAR | 71.4% | 2–3 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | WSH @ STL | 53.2% | 4–1 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
| 2026-11-28 | TBL @ FLA | 40.5% | 2–1 | [9901808](https://github.com/ireinahedad/arakice-nhl-predictions/commit/99018087cf72290a66d997df203f9b074890ab3b) |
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

_Model estimates. Not financial, legal or betting advice._

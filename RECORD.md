# Track record

Generated 2026-12-04T20:54:54.966Z by `scripts/build-record.mjs` from this repository's git history and the public NHL score feed. Do not edit by hand.

**180 settled games** · 4 pending · 0 void · 0 not eligible (see `record.json`).

| Market | Games | Log-loss | Brier | Accuracy |
|---|---:|---:|---:|---:|
| Home win | 180 | 0.6751 | 0.2407 | 59.4% |
| Home −1.5 | 180 | 0.5468 | 0.1818 | — |
| Away −1.5 | 180 | 0.5807 | 0.1977 | — |

Lower log-loss and Brier are better. For reference, a constant 50% forecast scores log-loss 0.6932 and Brier 0.2500.

## Calibration (home win)

When the model says 60–70%, the home team should win about 60–70% of the time.

| Predicted | Games | Mean predicted | Observed |
|---|---:|---:|---:|
| 0.2-0.3 | 2 | 28.3% | 50.0% |
| 0.3-0.4 | 14 | 35.1% | 28.6% |
| 0.4-0.5 | 48 | 44.8% | 29.2% |
| 0.5-0.6 | 63 | 54.6% | 46.0% |
| 0.6-0.7 | 34 | 64.5% | 61.8% |
| 0.7-0.8 | 16 | 72.8% | 62.5% |
| 0.8-0.9 | 3 | 81.8% | 66.7% |

## Latest settled games

| Date | Game | P(home win) | Final | Proof |
|---|---|---:|---|---|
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

_Model estimates. Not financial, legal or betting advice._

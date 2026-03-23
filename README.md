# Zbigniew Protocol

![Hit Rate](https://img.shields.io/badge/Hit%20Rate-68%25-brightgreen)
![Active Predictions](https://img.shields.io/badge/Active%20Predictions-62-blue)
![Accountability](https://img.shields.io/badge/Accountability-IPFS%20Pinned-orange)

**AI-assisted geopolitical intelligence analysis. Predictions tracked publicly, pinned to IPFS for immutable accountability.**

---

## What This Is

The Zbigniew Protocol is a structured methodology for generating, tracking, and evaluating geopolitical predictions. Named after a Polish strategic tradition of thinking in decades, not news cycles.

It is not forecasting theater. Every prediction has:
- A specific, falsifiable claim
- A confidence level (1-5)
- A deadline
- An IPFS-pinned timestamp (immutable, pre-publication)
- A resolution verdict when the deadline passes

The hit rate is not cherry-picked. The wrong calls are listed too.

---

## Current Stats

| Metric | Value |
|--------|-------|
| Active predictions | 62 |
| Confirmed correct | 13 |
| Confirmed wrong | 2.5 |
| On-track (unresolved) | 41 |
| Hit rate (resolved only) | **68%** |
| Hit rate (confirmed + on-track) | **88%** |
| Timeframe | 2026-02-15 to present |
| Latest IPFS pin | See `predictions/accuracy_public.md` |

---

## Methodology Pillars

**1. Cui Bono Analysis**
Every event has beneficiaries. Map them before mapping causes. Follow incentive structures, not stated intentions.

**2. Cascade Modeling**
First-order effects are what everyone sees. Second and third-order effects are where the predictions live. A shipping disruption is first-order. What it does to insurance rates, re-routing costs, and port politics is where accuracy comes from.

**3. Weak Signal Amplification**
Diplomatic language shifts, troop movement patterns, commodity futures positioning, visa application spikes at specific embassies - these are the signals before the headlines.

**4. Falsification Criteria**
Every prediction includes what would prove it wrong. A prediction without falsification criteria is an opinion. The methodology enforces this at the schema level.

**5. IPFS Pinning for Accountability**
Predictions are hashed and pinned to IPFS before events resolve. This makes post-hoc rationalization structurally impossible. The timestamp is the integrity layer.

---

## Sample Prediction

```json
{
  "id": "pred_2026_025",
  "category": "energy",
  "claim": "Brent crude crosses $100/bbl before April 1, 2026",
  "confidence": 4,
  "confidence_pct": "75-85%",
  "called": "2026-03-07",
  "deadline": "2026-04-01",
  "falsification": "Brent stays below $95 through March 31, 2026",
  "resolution": "CONFIRMED",
  "resolved": "2026-03-08",
  "rationale_signals": [
    "Hormuz traffic data showing 23 consecutive days of reduced throughput",
    "Saudi Aramco maintenance window overlap with Iranian naval exercise schedule",
    "Brent/WTI spread compression suggesting supply-side not demand-side driver"
  ],
  "ipfs_cid": "bafkreihdwdcefgh4..."
}
```

This prediction was called March 7. Confirmed March 8. Confidence 4/5 (75-85%).

---

## Public Scorecard

Full prediction tracking is published at:

**[maciejjankowski.com](https://maciejjankowski.com)** - updated after each resolution event

---

## What's NOT in This Repository

This repo is a methodology showcase. The following are part of the **Zbigniew Intelligence Brief** - a subscription product:

- Full 62-prediction dataset with rationale chains
- Cascade modeling templates (1st/2nd/3rd order frameworks)
- Source verification protocols
- Weak signal catalogs by region/category
- Persona stability frameworks for actor modeling
- Assessment methodology (how raw signals become structured predictions)
- Live OSINT integration tooling
- New predictions as they are generated

**[Subscribe to the Zbigniew Intelligence Brief](https://structureclarityconfidence.com/zbigniew-intelligence-brief/)**

---

## Repository Structure

```
zbigniew-protocol/
├── methodology/README.md       - Prediction schema and process
├── predictions/
│   ├── sample.jsonl            - 5 sample confirmed predictions
│   └── accuracy_public.md      - Public accuracy summary + IPFS CID
├── assessments/README.md       - Published assessment index
└── LICENSE
```

---

## Why "Zbigniew"?

Zbigniew Brzezinski's 1997 *The Grand Chessboard* outlined US strategic interests in Eurasia with a precision that proved accurate over the following two decades. The name represents that mode of thinking: systemic, long-horizon, adversarially aware, and comfortable with being specific enough to be wrong.

---

*Built by [Maciej Jankowski](https://maciejjankowski.com). Methodology questions: maciejxjankowski@proton.me*

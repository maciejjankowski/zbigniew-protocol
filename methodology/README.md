# Methodology Overview

The Zbigniew Protocol uses a structured schema for every prediction. No exceptions. This is what separates intelligence analysis from opinion.

---

## Prediction Schema

Each prediction is a JSON object with required and optional fields:

```json
{
  "id": "pred_YYYY_NNN",
  "category": "energy | military | diplomatic | economic | political | social",
  "claim": "Specific, falsifiable statement",
  "confidence": 1,
  "confidence_pct": "55-65%",
  "called": "YYYY-MM-DD",
  "deadline": "YYYY-MM-DD",
  "falsification": "What would prove this wrong",
  "resolution": "PENDING | CONFIRMED | WRONG | PARTIAL | VOID",
  "resolved": "YYYY-MM-DD or null",
  "rationale_signals": ["Signal 1", "Signal 2", "Signal 3"],
  "ipfs_cid": "bafkrei..."
}
```

**Required fields:** id, category, claim, confidence, called, deadline, falsification

**Optional:** resolution (added when resolved), resolved date, IPFS CID (added at pin time)

---

## Confidence Levels

| Level | Label | Probability | Meaning |
|-------|-------|-------------|---------|
| 1 | Speculative | 35-50% | Weak signal, low conviction - worth tracking |
| 2 | Possible | 50-65% | Moderate signal, plausible pathway |
| 3 | Probable | 65-75% | Clear signal, multiple corroborating sources |
| 4 | Likely | 75-85% | Strong signal, near-term catalyst identified |
| 5 | Near-certain | 85-95% | Structural inevitability, only timing uncertain |

Confidence 5 is rare. It is reserved for structural predictions where the outcome is almost certain and only the timing varies (e.g., "Turkey will face another currency crisis before 2028").

Confidence above 95% is not used. That range represents certainty, which intelligence analysis does not produce.

---

## Resolution Process

**CONFIRMED** - The claim occurred within the deadline. Partial credit possible if the core directional call was correct but magnitude was off.

**WRONG** - The claim did not occur, or the opposite occurred. Counted as 1.0 in the error column.

**PARTIAL** - The claim occurred outside the deadline, or the core direction was correct but a key condition failed. Counted as 0.5 in the error column.

**VOID** - The prediction was invalidated by an upstream event that made the claim unanswerable (e.g., predicting an election result when the election was cancelled). Not counted in hit rate.

**PENDING** - Deadline has not passed. No resolution yet.

---

## The 5 Rules

These are enforced at generation time, not review time:

1. **Be specific.** "Tensions will rise" is not a prediction. "X will do Y by date Z" is.

2. **Set a deadline.** Open-ended predictions cannot be resolved. Every claim has a date after which it either confirmed or failed.

3. **State your confidence.** 1-5 scale, recorded before the event. Calibration is tracked over time.

4. **Define falsification.** What would prove you wrong? If you cannot answer this, you do not have a prediction. You have a preference.

5. **Record immediately.** The IPFS timestamp is the integrity layer. A prediction recorded after the fact is worth nothing.

---

## Calibration Goals

A well-calibrated analyst should see:

- Confidence 3 predictions confirming at ~70%
- Confidence 4 predictions confirming at ~80%
- Confidence 5 predictions confirming at ~90%

Systematic over-confidence (high-confidence predictions failing often) or under-confidence (low-confidence predictions confirming often) both indicate calibration errors that need correction.

Current calibration data is published in `predictions/accuracy_public.md`.

---

## What Makes a Good Signal

Three categories of signals are weighted in the methodology:

**Structural signals** - Demographic shifts, treaty obligations, resource constraints, debt cycles. These move slowly and are highly reliable for long-horizon predictions.

**Behavioral signals** - Actor decision patterns, institutional incentives, historical analogues. Require an actor model to interpret correctly.

**Weak signals** - Diplomatic language changes, unusual financial flows, logistics data, visa patterns, military exercise scheduling. Highest alpha when correctly interpreted. Highest noise-to-signal ratio.

The methodology for weighting these signals across categories is part of the full framework available in the Zbigniew Intelligence Brief.

---

*Full methodology documentation: [structureclarityconfidence.com/zbigniew-intelligence-brief/](https://structureclarityconfidence.com/zbigniew-intelligence-brief/)*

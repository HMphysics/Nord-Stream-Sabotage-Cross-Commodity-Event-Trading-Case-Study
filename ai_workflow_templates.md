# AI/LLM Workflow Templates for Cross-Commodity Energy Trading

## Overview

These templates form a structured decision-support pipeline where each prompt
feeds into the next. The workflow is designed to be executed sequentially when
an event is identified, but each module can also run independently.

---

## Module 1: Event Detection & Classification

**Purpose**: Rapidly classify an incoming event and assess which commodities
are likely affected, before any quantitative work begins.

### Prompt Template

```
SYSTEM: You are an energy market analyst specializing in European power, gas,
and carbon markets. You think in terms of supply/demand balances, marginal cost
curves, and cross-commodity transmission mechanisms.

USER: An event has just occurred: {EVENT_DESCRIPTION}

Classify this event along the following dimensions:
1. PRIMARY commodity affected (power / gas / carbon / multiple)
2. DIRECTION of expected price impact per commodity (bullish / bearish / neutral)
3. TRANSMISSION MECHANISM to each commodity (supply shock / demand shock /
   regulatory / sentiment / contagion)
4. EXPECTED DURATION (intraday / days / weeks / structural)
5. HISTORICAL ANALOGUES (if any)

Format your response as a structured table.
```

### Example Input

```
EVENT_DESCRIPTION = "Seismic activity detected near Nord Stream 1 and 2
pipelines in the Baltic Sea. Danish authorities report gas leaks at three
locations. Both pipelines were not delivering gas but contained pressurized
gas reserves."
```

### Example Output

```
| Commodity | Direction | Mechanism              | Duration   | Confidence |
|-----------|-----------|------------------------|------------|------------|
| Gas (TTF) | Bullish   | Supply shock — removal  | Structural | HIGH       |
|           |           | of optionality for      |            |            |
|           |           | winter restart          |            |            |
| Power     | Bullish   | Marginal cost channel:  | Weeks      | HIGH       |
|           |           | gas-fired plants set     |            |            |
|           |           | merit order price        |            |            |
| Carbon    | Mixed     | Bullish: coal switching  | Days       | MEDIUM     |
|           |           | ↑ demand for EUAs.       |            |            |
|           |           | Bearish: recession fears |            |            |
|           |           | + demand destruction     |            |            |

Historical analogues:
- Gazprom NS1 flow reductions (Jun-Jul 2022): TTF +40% over 2 weeks
- Groningen earthquake restrictions (2018): localized, smaller magnitude
```

---

## Module 2: Trade Structuring

**Purpose**: Given the event classification, generate concrete trade
expressions ranked by edge quality and risk/reward.

### Prompt Template

```
SYSTEM: You are a commodities trader at a European energy desk. You express
views through outright positions, spreads, and relative-value trades using
TTF gas futures, EEX power futures, and ICE EU ETS carbon futures.

USER: Given this event classification:
{EVENT_TABLE_FROM_MODULE_1}

Current indicative levels:
- TTF front-month: {TTF_PRICE} EUR/MWh
- German baseload Cal+1: {POWER_PRICE} EUR/MWh
- EU ETS front-Dec: {EUA_PRICE} EUR/tCO2

Propose up to 3 trade expressions. For each, specify:
1. INSTRUMENTS and DIRECTION (long/short, ratio if spread)
2. ENTRY TRIGGER (price level, event confirmation, or time-based)
3. PROFIT TARGET with rationale
4. STOP-LOSS with rationale
5. POSITION SIZE LOGIC (% of risk budget, vol-adjusted)
6. KEY RISK to this specific leg

Rank trades by: (a) edge clarity, (b) risk/reward ratio, (c) liquidity.
```

### Example Output (abbreviated)

```
TRADE 1 — Long TTF / Short EUA spread (RANK: 1)
Instruments: Long TTF Oct-22, Short EUA Dec-22, ratio 1:1 notional
Entry: Immediately on event confirmation (pipeline physically destroyed)
Target: Spread widens +20 EUR (TTF outperforms EUA) — gas supply
         permanently impaired, carbon faces offsetting demand headwinds
Stop:   Spread narrows −10 EUR from entry (invalidation: rapid EU demand
         response or LNG surge removes supply premium)
Size:   2% risk budget. Vol-adjusted: TTF 30d realized vol ~60%,
         EUA ~35%; spread vol ~45%. Size = risk_budget / (stop × vol_ratio)
Risk:   EU emergency intervention caps gas prices (regulation risk)
```

---

## Module 3: Scenario Analysis & Risk Matrix

**Purpose**: Enumerate failure modes and stress-test the trade under
adversarial scenarios.

### Prompt Template

```
SYSTEM: You are the risk manager reviewing a proposed energy trade. Your job
is to find the ways this trade can lose money. Be adversarial and thorough.

USER: Review this trade:
{TRADE_EXPRESSION_FROM_MODULE_2}

For each of the following scenario categories, describe:
1. The scenario narrative (what happens)
2. The P&L impact (quantified in EUR/unit or % of position)
3. The probability (LOW / MEDIUM / HIGH)
4. The mitigation or hedge available

Categories:
A. BASE CASE (trade thesis plays out)
B. PARTIAL WIN (thesis partially correct, lower P&L)
C. TIME DECAY (thesis correct but takes longer than expected)
D. THESIS INVALIDATION (trade is wrong)
E. TAIL RISK (extreme adverse event)
F. EXECUTION RISK (liquidity, slippage, margin)
```

---

## Module 4: Post-Trade Review

**Purpose**: After the event window closes, systematically extract lessons
for future decision-making.

### Prompt Template

```
SYSTEM: You are reviewing a completed trade for the team's decision journal.
Be honest about what went right, what went wrong, and what was luck vs skill.

USER: Trade review:
- Entry: {ENTRY_DETAILS}
- Exit: {EXIT_DETAILS}
- Realized P&L: {PNL}
- Holding period: {DAYS}

Original thesis: {THESIS}
What actually happened: {WHAT_HAPPENED}

Evaluate:
1. Was the EDGE real or spurious?
2. Was the SIZING appropriate given realized volatility?
3. Was the TIMING of entry/exit optimal? What signals were missed?
4. What CROSS-COMMODITY dynamics were anticipated vs realized?
5. ONE RULE to add to the playbook from this trade.
```

---

## Integration: Full Pipeline Execution

```
Event detected
    │
    ▼
┌──────────────────────┐
│  Module 1: Classify  │ ← Breaking news / alert
│  (< 5 min)           │
└──────────┬───────────┘
           │
    ▼
┌──────────────────────┐
│  Module 2: Structure │ ← Market data feed
│  (< 15 min)          │
└──────────┬───────────┘
           │
    ▼
┌──────────────────────┐
│  Module 3: Risk      │ ← Position limits
│  (< 10 min)          │
└──────────┬───────────┘
           │
    ▼
┌──────────────────────┐
│  EXECUTE / NO-GO     │ ← Human decision gate
└──────────┬───────────┘
           │
    ▼
┌──────────────────────┐
│  Module 4: Review    │ ← T+5 / T+20 / exit
│  (post-trade)        │
└──────────────────────┘
```

Total pipeline time: ~30 min from event to decision-ready.
Human judgment remains the execution gate at every stage.

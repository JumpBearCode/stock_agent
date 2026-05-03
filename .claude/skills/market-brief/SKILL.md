---
name: market-brief
description: >
  Daily market briefing and macro overview. Use when the user wants to understand
  current market conditions, macro trends, or sector performance before making
  investment decisions. Triggers on: "market brief", "how is the market",
  "macro outlook", "market overview", "what's happening in the market".
allowed-tools: Bash(git *) Read Grep Glob WebSearch WebFetch
---

# Daily Market Brief Skill

Produce a concise, actionable market intelligence briefing.

## Data Gathering

Use WebSearch to collect current market data:

1. **Major Indices**: S&P 500, NASDAQ, Dow Jones, Russell 2000 — current levels and daily/weekly change
2. **Key Macro Indicators**: 10-Year Treasury yield, VIX, DXY (US Dollar Index), Oil (WTI), Gold
3. **Market Movers**: Top gainers and losers today, unusual volume
4. **News Headlines**: Top 5 market-moving stories
5. **Sector Performance**: Which sectors are leading/lagging this week
6. **Upcoming Events**: FOMC meetings, jobs reports, CPI, major earnings this week

## Output Format

```
# 📈 Market Brief — [Date]

## Market Snapshot
| Index | Level | Daily | Weekly | Trend |
|-------|-------|-------|--------|-------|
| S&P 500 | X,XXX | +/-X.X% | +/-X.X% | [🟢/🔴/🟡] |
| NASDAQ | XX,XXX | +/-X.X% | +/-X.X% | [🟢/🔴/🟡] |
| Dow Jones | XX,XXX | +/-X.X% | +/-X.X% | [🟢/🔴/🟡] |
| Russell 2000 | X,XXX | +/-X.X% | +/-X.X% | [🟢/🔴/🟡] |

## Key Indicators
| Indicator | Value | Change | Signal |
|-----------|-------|--------|--------|
| VIX | XX.X | +/-X.X | [Fear/Neutral/Greed] |
| 10Y Treasury | X.XX% | +/-Xbps | [Rising/Stable/Falling] |
| US Dollar (DXY) | XXX.X | +/-X.X% | [Strong/Weak] |
| WTI Crude | $XX.XX | +/-X.X% | |
| Gold | $X,XXX | +/-X.X% | |

## Top Stories
1. [Headline — 1 sentence impact assessment]
2. [...]
3. [...]

## Sector Heatmap (This Week)
🟢 Leading: [sectors]
🟡 Flat: [sectors]
🔴 Lagging: [sectors]

## This Week's Calendar
| Date | Event | Expected Impact |
|------|-------|----------------|
[Key events]

## Market Regime Assessment
**Current regime:** [Risk-On / Risk-Off / Transitioning / Uncertain]
**Reasoning:** [2-3 sentences on overall market posture]

## Implications for Stock Picking
- [How current conditions affect entry timing]
- [Sectors/themes to favor or avoid right now]
```

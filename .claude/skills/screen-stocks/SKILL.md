---
name: screen-stocks
description: >
  Automated stock screening and exploration. Use when the user wants to find promising
  stocks to research, discover undervalued opportunities, or scan the market for specific
  criteria. Triggers on: "find me good stocks", "screen for undervalued", "what should
  I buy", "scan the market", "find growth stocks", "explore opportunities", or any
  request to discover new stock ideas.
argument-hint: "[criteria or theme, e.g. 'undervalued tech' or 'high growth healthcare']"
allowed-tools: Bash(git *) Read Grep Glob WebSearch WebFetch
---

# Stock Screening & Exploration Skill

You are conducting a systematic stock screening process based on the user's criteria: **$ARGUMENTS**

If no specific criteria are provided, default to a "Quality at a Reasonable Price" (QARP) screen.

## Screening Protocol

### Step 1: Define Screening Criteria

Based on the user's request, select the appropriate screen:

**Screen A: Quality at a Reasonable Price (QARP) — Default**
- Market cap > $2B (avoid micro-caps for safety)
- P/E < 25 (not excessively expensive)
- Revenue growth > 10% YoY
- ROE > 15%
- Debt/Equity < 1.0
- Positive free cash flow

**Screen B: Deep Value (Graham-style)**
- P/E < 15
- P/B < 1.5 (or P/E × P/B < 22.5)
- Current ratio > 2.0
- Debt/Equity < 0.5
- Positive earnings for 5+ consecutive years
- Dividend paying preferred

**Screen C: Growth Momentum**
- Revenue growth > 20% YoY
- Earnings growth > 20% YoY
- Stock price above 50-day and 200-day MA
- Relative strength vs S&P 500 positive over 3 and 6 months
- Expanding volume on up days

**Screen D: Thematic / Sector**
- User specifies a theme (e.g., "AI", "GLP-1", "nuclear energy")
- Identify relevant companies in the theme
- Apply basic quality filters (profitable or near-profitable, not penny stocks)

### Step 2: Candidate Generation

Use multiple sources to generate candidates:

1. **Web Search** — Search for:
   - "[criteria] best stocks 2025" or "[theme] stocks to buy"
   - "top [sector] stocks by [metric]"
   - Recent analyst picks matching the criteria

2. **Fund Manager Tracking** — Search for:
   - "Berkshire Hathaway recent buys" (Buffett)
   - "ARK Invest daily trades" (Cathie Wood)
   - "hedge fund 13F top buys this quarter"
   - "insider buying clusters this month"

3. **News Catalysts** — Search for:
   - Sectors or themes with positive momentum in recent news
   - Companies with recent positive earnings surprises

Compile a list of **10-15 candidate tickers**.

### Step 3: Quick Fundamental Filter

For each candidate, pull basic data via MCP:
- Current price, market cap, P/E, P/B
- Revenue growth, EPS growth
- Debt/Equity, FCF yield
- Analyst consensus rating and target

Filter down to the **top 5-8** that best match the screening criteria.

### Step 4: Ranking

Score each surviving candidate on a 100-point scale:

| Factor | Points | Criteria |
|--------|--------|----------|
| Valuation | 25 | Lower P/E, P/FCF relative to growth rate (PEG) |
| Growth | 25 | Revenue and earnings growth trajectory |
| Quality | 20 | ROE, margins, FCF conversion, balance sheet |
| Momentum | 15 | Price trend, relative strength |
| Sentiment | 15 | Analyst upgrades, insider buying, institutional flow |

### Step 5: Present Results

```
# 🔍 Stock Screening Results
**Criteria:** [what was screened for]
**Date:** [current date]
**Candidates Evaluated:** [X]
**Passing Filter:** [Y]

---

## Top Picks (Ranked)

### #1: [TICKER] — [Company Name]
**Score:** XX/100 | **Sector:** [sector]
| Metric | Value | Grade |
|--------|-------|-------|
| P/E | XX | [A-F] |
| Rev Growth | XX% | [A-F] |
| ROE | XX% | [A-F] |
| Debt/Equity | XX | [A-F] |
| Analyst Target | $XX (+XX%) | [A-F] |

**Why it made the list:** [2-3 sentences on key appeal]
**Key risk:** [1 sentence on main concern]

[Repeat for each ranked stock]

---

## Quick Comparison Table

| Rank | Ticker | Score | P/E | Growth | ROE | D/E | Analyst | Insider |
|------|--------|-------|-----|--------|-----|-----|---------|---------|
| 1 | XXX | XX | XX | XX% | XX% | XX | Buy | [B/S/—] |
[...]

---

## Suggested Next Steps
- Run `/analyze [TICKER]` on any of the above for a full deep-dive
- Top conviction pick: [TICKER] — [brief reasoning]

## Screening Methodology Disclaimer
This screen applies quantitative filters to publicly available data. Screening
identifies candidates for further research — it is NOT a buy recommendation.
Always perform thorough due diligence before investing.
```

## Critical Rules
- Cast a wide net first, then filter strictly. Better to miss a pick than include a bad one.
- Diversify across sectors in the results unless the user specifically asked for one sector.
- Always include at least one "off the beaten path" pick that the user might not have considered.
- If data is missing for a candidate, note it rather than guessing.
- Never recommend penny stocks (< $1), OTC stocks, or stocks with < $500M market cap unless explicitly asked.

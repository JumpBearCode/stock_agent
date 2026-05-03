# Valuation Quick Reference

## DCF (Discounted Cash Flow) — Owner Earnings Method

### Steps
1. Get 5-year historical Free Cash Flow (FCF) from cash flow statement
2. Calculate FCF CAGR: `(FCF_latest / FCF_earliest) ^ (1/years) - 1`
3. Apply haircut: use 80-90% of historical CAGR (cap at 15%)
4. Growth decay: Year 1 = growth rate, Year 2 = ×0.95, Year 3 = ×0.90, Year 4 = ×0.85, Year 5 = ×0.80
5. Terminal value: `Year_5_FCF × (1 + 2.5%) / (WACC - 2.5%)`
6. Discount all cash flows back to present at WACC
7. Subtract net debt, divide by shares outstanding = fair value per share

### WACC by Sector
| Sector | Typical WACC |
|--------|-------------|
| Utilities | 6-7% |
| Consumer Staples | 7-8% |
| Real Estate | 7-9% |
| Industrials | 8-9% |
| Healthcare, Financials, Energy | 8-10% |
| Technology | 8-12% |

### Adjustments
- High debt (D/E > 1.5): +1-2% to WACC
- Small cap (< $2B): +1-2%
- Market leader with moat: -0.5-1%
- Recurring revenue model: -0.5-1%

### Sanity Checks
- Terminal value should be 50-80% of total enterprise value
- Calculated EV should be within 30% of reported market EV
- Cross-check: FCF/share × 15-25 as rough sanity check

## Graham Number
`Graham Number = sqrt(22.5 × EPS × Book Value Per Share)`
- If Price < Graham Number → margin of safety exists
- Margin > 50%: strong buy signal (Graham style)
- Margin > 20%: moderate buy signal

## Relative Valuation Benchmarks
| Metric | Cheap | Fair | Expensive |
|--------|-------|------|-----------|
| P/E | < 15 | 15-25 | > 25 |
| P/B | < 1.5 | 1.5-3 | > 3 |
| P/S | < 2 | 2-5 | > 5 |
| EV/EBITDA | < 10 | 10-15 | > 15 |
| PEG | < 1 | 1-2 | > 2 |
| FCF Yield | > 8% | 4-8% | < 4% |

Note: Growth companies deserve higher multiples. Always compare within sector.

## Financial Health Thresholds (Graham-inspired)
| Metric | Strong | Adequate | Weak |
|--------|--------|----------|------|
| Current Ratio | > 2.0 | 1.5-2.0 | < 1.5 |
| Debt/Equity | < 0.5 | 0.5-1.0 | > 1.0 |
| Interest Coverage | > 8× | 4-8× | < 4× |
| ROE | > 20% | 10-20% | < 10% |
| FCF/Net Income | > 1.0 | 0.7-1.0 | < 0.7 |
| Operating Margin | > 20% | 10-20% | < 10% |

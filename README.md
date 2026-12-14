# UCITS Fund Risk and Oversight Review: iShares S&P 500 Information Technology Sector UCITS ETF (IUIT)

An investment oversight review of a real Irish-domiciled UCITS ETF, written up the way a management company's
Fund Risk or Investment Management Oversight team would. All data is public and the workbook is formula-driven,
so every result recalculates if the inputs change.

**Fund:** iShares S&P 500 Information Technology Sector UCITS ETF (IUIT), ISIN IE00B3WJKG14
**Structure:** Irish UCITS, physical full replication of the S&P 500 Capped 35/20 Information Technology Index
**Net assets:** USD 16,986m | **Holdings date:** 11 Dec 2026 | **Price history:** 1 Dec 2023 to 11 Dec 2026 (766 daily returns)

## Questions this project answers

1. **Is the fund inside its UCITS investment limits?** Checks each issuer against the standard 5/10/40 rule (Art. 52)
   and the index-tracking rules that actually apply (Art. 53: 20% per issuer, 35% for one issuer).
2. **How risky is it?** Volatility, 1-day 99% Value at Risk (historical and parametric), VaR back-test, maximum drawdown and tracking error.
3. **Could it meet large redemptions?** Days to sell each position at 20% of average daily volume, plus 10% and 25% redemption stress tests.

## Key findings

| Test | Result | Status |
|---|---|---|
| Largest issuer (Apple) vs 35% single-issuer allowance | 23.05% | Watch |
| Issuers above 20% (max 1 allowed) | 1 | Pass |
| 2nd largest issuer (Microsoft) vs 20% | 15.54% | Watch (within 5pp) |
| Holdings above 5%, combined | 61.15% | Not applicable to Art. 53 index funds (ESMA Q&A) |
| 1-day 99% historical VaR | 4.39% (USD 746m) | Information |
| 20-day VaR (scaled) vs 20% absolute-VaR reference | 19.64% | Watch |
| VaR back-test | 8 breaches vs 7.7 expected | Model behaving |
| Annualised volatility / max drawdown | 26.5% / -26.7% | Information |
| Annualised tracking error | 0.07% | Pass |
| Equity portfolio sellable in 1 day | 91.4% | Pass |

**The main insight:** a quick look says the fund "breaches" UCITS rules (Apple at 23%, three stocks above 10%, 61% in
holdings above 5%). It doesn't. As an index-replicating UCITS it falls under Art. 53, which allows 20% per issuer and
35% for a single issuer, and ESMA confirms the 40% rule does not apply. Its benchmark, the S&P 500 *Capped 35/20* IT
index, is built around exactly these limits. The real oversight point is that the fund relies on that single-issuer
allowance, so a second stock moving above 20% (Microsoft is closest) would be a breach.

## Files

| File | What it is |
|---|---|
| `UCITS_Fund_Risk_Oversight_IUIT.xlsx` | The analysis workbook (formula-driven) |
| `IUIT_Oversight_Note.pdf` / `.docx` | One-page oversight note with findings and actions |
| `data/` | Raw inputs: holdings, daily NAV and benchmark, average daily volumes |

### Workbook tabs

- **Dashboard:** headline results with Pass / Watch / Breach status
- **Assumptions:** every limit and assumption in one place, with its source (yellow cells can be changed)
- **Holdings:** 83 lines from the iShares holdings file, with issuer-level limit flags
- **UCITS_Limits:** Art. 52 vs Art. 53 tests, data-integrity checks and a top-10 concentration chart
- **NAV_Data:** daily NAV, fund and benchmark total-return series, daily and active returns, drawdown
- **Risk_Metrics:** volatility, VaR, back-test, drawdown and tracking error, with charts
- **Liquidity:** days to liquidate each position and redemption stress tests
- **Findings:** oversight log with status and recommended action
- **Sources**

## Method

- **Issuer limits:** each holding is treated as one issuer (no two holdings in this fund share an issuer).
  Cash, money-market funds and futures are excluded from issuer tests and checked separately.
- **VaR:** historical VaR is the 1st percentile of 766 daily returns. Parametric VaR = 2.326 × daily volatility.
  The 20-day figure uses square-root-of-time scaling, compared with the CESR/10-788 absolute-VaR cap as a reference only.
- **Liquidity:** shares held ÷ (20% × 3-month average daily volume). Redemptions are assumed to be paid in cash and sold
  pro rata, which is conservative because ETF redemptions are mostly settled in kind.

## Limitations

- One snapshot of holdings; a real oversight team would run these tests daily.
- Annualised volatility (26.5%, daily data) differs from iShares' published 3-year figure (22.29%, monthly data to 30 Nov 2026).
- I did not check the prospectus for the fund's global-exposure method, so the VaR cap is shown for reference only.
- Watch buffers and stress sizes are my own assumptions and can be changed on the Assumptions tab.

## Sources

- iShares IUIT product page and fund data download: https://www.ishares.com/uk/individual/en/products/280510/
- Yahoo Finance daily price and volume data (3-month range)
- UCITS Directive 2009/65/EC, Articles 52 and 53
- ESMA UCITS Q&A (ESMA34-43-392), Section 1, Q5a
- CESR/10-788 Guidelines on Risk Measurement and the Calculation of Global Exposure for UCITS

*Data retrieved 14 Dec 2026. Built as a self-directed learning project; not investment advice.*

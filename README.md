# Britannia Industries: DCF and reverse DCF

An Excel discounted cash flow model of a listed Indian company (NSE: BRITANNIA), valued on 28 December 2026. Academic project, MBA (Business Analytics), IIFT Delhi.

**Result:** the base case is ₹1,988 per share against a market price of ₹4,640. The reverse DCF shows the price needs about 19.5% revenue growth every year from FY28 to FY36. Actual growth over FY21-26 was 7.8% a year.

![Value per share in three scenarios against the market price](valuation_chart.svg)

| | Bear | Base | Bull |
|---|---|---|---|
| FY28 growth, fading to FY36 | 6% to 5% | 7% to 6% | 10% to 7.5% |
| EBITDA margin | 16.5% | 17.9% | 19.0% |
| Terminal growth | 5.0% | 6.0% | 6.5% |
| **Value per share (₹)** | **1,557** | **1,988** | **2,634** |
| Versus price | -66% | -57% | -43% |

## Files

| File | What it is |
|---|---|
| [`Britannia_DCF_Model.xlsx`](Britannia_DCF_Model.xlsx) | The model, 14 sheets. Open `Start_Here` first. |
| [`Britannia_Valuation_Memo.pdf`](Britannia_Valuation_Memo.pdf) | Two-page summary with the sensitivity table. |

## What would justify the market price

With everything else at base, any one of these would do it:

| Lever | Price needs | Base case | Best in FY21-26 |
|---|---|---|---|
| Revenue growth, every year FY28-36 | 19.5% | 7% fading to 6% | 15.3% (one year) |
| EBITDA margin, forever | 39.6% | 17.9% | 19.1% |
| WACC | 8.2% | 11.5% | n/a |

## Method

1. Six years of consolidated financials (FY21-26), tied to reported profit.
2. Forecast to FY36: the reported first half of FY27, then assumptions.
3. FCFF = EBIT x (1 - tax) + D&A - capex - rise in working capital.
4. WACC of 11.5%, using CAPM. Beta comes from a two-year weekly regression against the Nifty 50 (raw 0.45, adjusted 0.63).
5. Terminal value by Gordon growth at 6%, with reinvestment tied to growth.
6. Bridge from enterprise value to equity using the 30 September 2026 balance sheet.
7. Scenarios, a 35-cell WACC and terminal growth table, a reverse DCF, an exit multiple check and peer P/E ratios.

## Using it

Change the yellow cells in `Assumptions` and everything recalculates. Blue text is an input, black is a formula and green is a link to another sheet. There are no macros. The `Checks` sheet confirms that the historical data ties to the filings and that the scenario and sensitivity calculations agree with the main valuation.

## Limits

- Beta has an R-squared of about 0.11, so the discount rate is uncertain.
- The WACC adds India's equity premium to the full G-Sec yield, which counts some country risk twice. The alternative WACC of 9.8% gives ₹2,799.
- Terminal value is 60% of enterprise value, so long-run assumptions carry most of the answer.
- The 40% return on new investment after FY36 is a judgement.
- First-half FY27 figures are unaudited.
- Associates are held at book value, and ₹705 crore of other financial assets is left out of the bridge.
- Damodaran's July 2026 figures were read from secondary sites.

Sources are listed in the `Sources` sheet. This is a student project, not investment advice.

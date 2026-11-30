
## V5 — Treasury-Funded Conditional Leverage

### Hypothesis

A SHY reserve can earn a return between stress events and fund larger SPXL purchases when VIX reaches 28. V5 tests whether the additional deployment can raise IRR while maintaining or improving Sharpe relative to SPY DCA.

### Methodology

V5 allocates \$100 per month using the VIX close on the first trading day. The benchmark invests the full contribution in SPY. The simulation uses adjusted ETF closes and holds the SPXL shares through the end of each run.

| Regime | VIX | Allocation |
| --- | --- | --- |
| Calm | `VIX < 20` | Invest \$95 in SPY and \$5 in SHY. |
| Elevated | `20 ≤ VIX < 28` | Invest \$100 in SPY. |
| Stress | `VIX ≥ 28` | Sell the full SHY reserve and invest the proceeds plus \$100 in SPXL. |

The full window runs from January 2009 through May 2026. The robustness run starts with a fresh portfolio in January 2012 and uses the same end date.

### Visualization

![VIX Regime 3.0](https://github.com/tide-of-eternity/Conviction-Engine/blob/main/outputs/VIX%20Regime%20continuous%20tier%20v3.pdf)

### Results

| Metric | Full DCA | Full V5 | 2012-start DCA | 2012-start V5 |
| --- | ---: | ---: | ---: | ---: |
| Total contributed | \$20,900 | \$20,900 | \$17,300 | \$17,300 |
| Final value | \$90,270 | \$254,064 | \$56,938 | \$65,219 |
| Total return on contributions | 331.9% | 1,115.6% | 229.1% | 277.0% |
| Annualised IRR | 15.06% | 24.84% | 15.19% | 16.83% |
| Sharpe ratio | 0.766 | 0.700 | 0.840 | 0.790 |
| Max drawdown | −23.0% | −50.7% | −22.6% | −27.2% |
| Annualised volatility | 16.4% | 38.6% | 15.0% | 17.6% |

### Interpretation

- **Full window.** V5 finished \$163,794 ahead of DCA and added 9.78 percentage points of IRR. Annualised volatility more than doubled, the measured peak-to-trough loss reached 50.7%, and DCA had the higher Sharpe ratio.
- **2012-start window.** V5 finished \$8,281 ahead of DCA, with a 1.64 percentage point IRR advantage. Its Sharpe was again lower. The later start dropped 14 stress months. SPXL made up 72.5% of the full-window terminal portfolio and 20.7% of the 2012-start portfolio.
- **Reserve deployment.** SHY sales funded \$504.75 of the \$1,704.75 invested in SPXL in the 2012-start run. That was 29.6% of the dollars deployed. Seven of the 12 stress months were funded entirely by the new contribution.
- **Comparison with V4b.** Over the same 2012-start window, V5 added \$3,094 of final value and 0.59 percentage points of IRR. Sharpe fell from 0.817 to 0.790, and the maximum drawdown deepened from 24.3% to 27.2%.

### Key Insight

The reserve increases the size of the first SPXL purchase after a calm stretch. Once SHY is liquidated, further stress months are funded by the regular \$100 contribution until calm months rebuild the reserve. The early purchases continue to affect portfolio exposure as their market values change.

### Limitations

- The two windows overlap. The later start tests sensitivity to the early years within the same market path.
- An otherwise identical run using a cash reserve would help isolate the effect of earning a return on SHY. The V4b comparison also changes when contributions reach equity and how much goes into SPXL.
- Drawdown is measured on monthly account balances that include contributions. Deposits can cushion the measured decline, and intramonth losses can be deeper.

### Future Direction

V6 tests an exit when VIX falls below 20 at a monthly review. A comparison at the same \$5 reserve contribution can isolate what changes when SPXL proceeds are rotated back into SPY.

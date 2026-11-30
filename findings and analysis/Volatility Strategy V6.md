## V6 — Conditional SPXL with an Exit Rule

### Hypothesis

Rotating SPXL back to SPY once volatility normalises could reduce the drawdowns from carrying leverage across regimes. V6 tests how much of V5's return advantage survives when the SPXL position has a defined exit.

### Methodology

V6 uses the January 2012–May 2026 window and the same \$100 monthly contribution. At `VIX ≥ 28`, it sells the SHY reserve and buys SPXL with the proceeds plus \$100. At a monthly review with `VIX < 20`, it sells any SPXL position and reinvests the proceeds in SPY. In calm months, the selected dollar amount of the new contribution goes to SHY and the rest goes to SPY. When `20 ≤ VIX < 28`, the full contribution goes to SPY.

The sweep tests seven calm-month SHY contributions from \$5 to \$95. The dashboard uses the setting with the highest in-sample Sharpe ratio.

### Visualization

![VIX Regime 3.0](https://github.com/tide-of-eternity/Conviction-Engine/blob/main/outputs/VIX%20Regime%20continuous%20tier%20v3.pdf)

### Results

| Calm-month SHY contribution | Final value | Annualised IRR | Sharpe ratio | Max drawdown | Annualised volatility |
| --- | ---: | ---: | ---: | ---: | ---: |
| SPY DCA | \$56,938 | 15.19% | 0.840 | −22.6% | 15.0% |
| **\$5** | **\$58,208** | **15.46%** | **0.840** | **−23.3%** | **15.2%** |
| \$10 | \$58,145 | 15.44% | 0.834 | −23.8% | 15.2% |
| \$20 | \$58,019 | 15.42% | 0.820 | −24.9% | 15.3% |
| \$30 | \$57,893 | 15.39% | 0.804 | −26.0% | 15.5% |
| \$50 | \$57,640 | 15.34% | 0.768 | −28.2% | 15.9% |
| \$70 | \$57,388 | 15.29% | 0.725 | −30.5% | 16.5% |
| \$95 | \$57,072 | 15.22% | 0.667 | −33.5% | 17.6% |

### Interpretation

- **Against DCA.** The \$5 setting finished \$1,270 ahead, with a 0.27 percentage point IRR advantage and a 0.7 percentage point deeper drawdown. Both Sharpe ratios round to 0.840. The console flag reflects V6's slight lead at full precision.
- **Against V5 at the same \$5 reserve.** The exit rule improved Sharpe from 0.790 to 0.840 and reduced the maximum drawdown from 27.2% to 23.3%. IRR fell from 16.83% to 15.46%, giving up 1.37 percentage points in this window.
- **Reserve-size sensitivity.** Larger reserves produced progressively lower Sharpe ratios and deeper drawdowns across the tested settings. The \$95 case reached a 33.5% drawdown, compared with 23.3% for the \$5 case.
- **Statistical test.** The Newey–West test evaluates the mean paired monthly excess-return difference. The estimated annualised difference was +0.17 percentage points, with a t-statistic of 0.8401 and a one-sided p-value of 0.2004 using four lags. The evidence of a positive mean return difference is inconclusive at the 5% level.

### Key Insight

The \$5 case recorded five SPXL exits. The largest rotated \$1,918.32 into SPY on April 1, 2021, when VIX was 17.33. A single calm signal can close positions accumulated over several stress months and transfer their value back into the core SPY holding.

### Limitations

- The reserve setting was selected and evaluated in the same window. The sweep and the associated p-value are exploratory.
- The test uses same-session VIX and ETF closes. Trading on the next available session and including costs would test sensitivity to execution timing.
- A direct test of the Sharpe difference would need to account for differences in both the return mean and its volatility.

### Future Direction
Test the \$5 setting across rolling start dates, with the reserve and thresholds fixed before each test window. This would show whether the exit rule consistently improves risk-adjusted performance over V5 and how often its small IRR advantage over DCA persists.

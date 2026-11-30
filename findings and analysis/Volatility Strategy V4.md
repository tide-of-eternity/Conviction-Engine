## V4b — Stress-Triggered SPXL Contributions

### Hypothesis

Directing new contributions to SPXL when VIX reaches 28 could improve long-term returns over flat SPY DCA. Starting in 2012 tests the rule after excluding the 2009–2011 recovery window.

### Methodology

The backtest runs from January 2012 through May 2026, with 173 monthly contributions of \$100. On the first trading day of each month, V4b invests the contribution in SPXL when `VIX ≥ 28` and in SPY when `VIX < 28`. Both positions are held through the end of the backtest. The benchmark invests \$100 in SPY every month over the same window.

### Visualization

![VIX Regime 3.0](https://github.com/tide-of-eternity/Conviction-Engine/blob/main/outputs/VIX%20Regime%20continuous%20tier%20v3.pdf)

### Results

| Metric | SPY DCA | V4b |
| --- | ---: | ---: |
| Final value | \$56,938 | \$62,125 |
| Annualised IRR | 15.19% | 16.24% |
| Sharpe ratio | 0.840 | 0.817 |
| Max drawdown | −22.6% | −24.3% |
| Annualised volatility | 15.0% | 16.4% |

### Interpretation

- V4b finished \$5,187 ahead of DCA, with a 1.05 percentage point IRR advantage. DCA had the higher Sharpe ratio, and V4b's maximum drawdown was 1.7 percentage points deeper.
- Twelve of the 173 contributions went to SPXL. That directed \$1,200, or 6.9% of all contributed capital, to SPXL. The other 161 contributions went to SPY.

### Key Insight

The VIX trigger limits when a new leveraged position is added. Each purchase can continue to affect portfolio risk long after its entry month. The share of contributions directed to SPXL therefore describes the buying schedule, and the market value of those accumulated positions determines how much leveraged exposure the portfolio carries.

### Limitations

- The SPY benchmark measures the combined effect of using leverage and timing entries with VIX. A benchmark with comparable leveraged exposure would help isolate the timing effect.
- The 2012 start tests one later starting point. Results can vary with the sequence of stress entries and subsequent market returns.

### Future Direction

V5 adds a SHY reserve during calm months. Liquidating it during stress increases the dollars available for each SPXL purchase and gives the saved portion exposure to short-term Treasuries between deployments.

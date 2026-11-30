## V4: Conditional Leverage Allocation Based on Volatility

### Hypothesis
Conditional leverage allocation based on leverage may improve the behavioral sustainability of DCA without sacrificing long-term performance.

---

### Methodology
Monthly budget: $100
Benchmark: Standard flat DCA ($100/month, no regime conditioning)
Regime rules (continuous scaling):
VIX <20: Invest = $100, Save = S0
20 ≤ VIX < 28: Invest = $95, Save = $5
VIX ≥ 28: Invest = $100 + all saved capital deployed, Save = $0
- Benchmark: Standard DCA

---

### Visulization

![VIX Regime 3.0](https://github.com/tide-of-eternity/Conviction-Engine/blob/main/outputs/VIX%20Regime%20continuous%20tier%20v3.pdf)

---

### Interpretation

- Although V4 outperformed DCA based on the IRR metric, it underperformed DCA based on the Sharpe ratio metric. Such material drag came from leverage



---

### Key Insight



---

### Limitation



---



### Future Direction


# Hi, I'm Drew 👋

🎓 **Baruch MFE candidate (expected Dec 2027)** · B.S. Computer Science, **Georgia Tech** (Dec 2025)  
🎯 Aspiring **buy-side quant** — systematic research · derivatives & volatility · ML for markets

---

## Featured research

[![PRISM research overview and annual walk-forward Sharpe ratios](https://raw.githubusercontent.com/drewverzino/PRISM/master/docs/presentation/prism-overview.png)](https://github.com/drewverzino/PRISM)

I built **PRISM**, a dollar-neutral crypto strategy, to test whether momentum, reversal, and funding forecasts could rank assets well enough to cover trading costs. Across 2,395 daily rankings, the top quintile outperformed the bottom by an average of **1.30 percentage points** over the next seven days. In a separate 332-week portfolio backtest, net Sharpe at $1M of simulated capital fell from **0.80 to 0.70** when market impact was estimated using eight hours of trading volume.

**[Explore the code and results](https://github.com/drewverzino/PRISM)** · [Read the one-page note](https://github.com/drewverzino/PRISM/blob/master/docs/presentation/PRISM_Research_Note.pdf)

---

## 🔎 Focus

My research interests include systematic trading, derivatives pricing, and strategy evaluation.

- **Signal / alpha research** — factor construction, time-series & regime models, cross-sectional and time-series momentum
- **Derivatives & volatility** — pricing and Greeks (Black–Scholes PDE, Monte Carlo, finite difference), volatility smile calibration (SVI) and static-arbitrage diagnostics, risk-neutral densities
- **Systematic portfolio construction** — mean-variance / HRP allocation, VaR & risk decomposition, cost-aware execution
- **Robust evaluation** — walk-forward validation, bootstrap significance testing, overfitting controls

Targeting **buy-side quantitative research / trading** for 2027.

---

## 💼 Experience

- **Morgan Stanley** — Equity Derivatives Strats Summer Associate *(Summer 2026)* · Wealth Management Tech *(Summer 2025)*
- **Hive Financial Systems** — Data Science: systematic credit allocation, backtesting, Monte Carlo validation
- **Georgia Tech Student Foundation** — Senior Quant Director: led 37 analysts running a **$50K systematic sleeve** inside a **$2.6M** student-managed fund

---

## 🔬 Selected Projects

- 📊 **[option-density-viz](https://github.com/drewverzino/option-density-viz)** — *volatility surfaces & risk-neutral densities*  
  Fits SVI smiles to option quotes and estimates risk-neutral densities from call-price curvature using Breeden–Litzenberger. The [saved SPY example](https://github.com/drewverzino/option-density-viz/blob/main/docs/run_spy/results.json) reports 122 IV points and a negative density estimate at 35.9% of grid points before clipping.

- 🤖 **[market-rl-simulator](https://github.com/drewverzino/market-rl-simulator)** — *execution & market microstructure*  
  Compares PPO, SAC, market-making, and baseline policies in a simulated order book using SPY, BTC, and a 10-year Treasury yield series. The simulator treats the yield level as a price, which limits how its [agent comparisons](https://github.com/drewverzino/market-rl-simulator/tree/master/results/summary) translate to tradable portfolios.

- 📐 **[Neural-PDE-Option-Greeks](https://github.com/drewverzino/Neural-PDE-Option-Greeks)** — *derivatives pricing via PINNs*  
  Benchmarked a physics-informed neural network against analytical Black–Scholes values, finite differences, and Monte Carlo. One [held-out evaluation](https://github.com/drewverzino/Neural-PDE-Option-Greeks/blob/main/results/full_report_run/oos_metrics.json) recorded mean absolute errors of 0.00852 for delta and 0.000534 for gamma. *(Georgia Tech Deep Learning.)*

- 🏦 **[company-bankruptcy-predictor](https://github.com/jwstanly/company-bankruptcy-predictor)** — *applied ML*  
  End-to-end pipeline forecasting corporate default from financial ratios (Logistic Regression → Random Forest → SVM → Gradient Boosting → neural nets), tuned for recall on distressed firms.

---

## 🛠 Toolkit

- **Languages** — Python · C++ · SQL · Java
- **Research / ML** — NumPy · pandas · SciPy · scikit-learn · statsmodels · XGBoost · PyTorch · TensorFlow
- **Quant methods** — Factor models · Time-series (ARIMA/GARCH) · Regime detection (HMM) · Monte Carlo · Vol surfaces (SVI) · Risk-neutral densities · Portfolio optimization (Mean-Variance, HRP) · VaR & risk decomposition · Backtesting (walk-forward, bootstrap)
- **Execution / tooling** — IBKR API · Backtrader · Plotly/Dash · Git · Linux · Docker

---

## 🤝 Connect

- 📫 [drew.verzino@gmail.com](mailto:drew.verzino@gmail.com)
- 💼 [linkedin.com/in/drew-verzino](https://linkedin.com/in/drew-verzino)

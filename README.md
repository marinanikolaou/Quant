# Quant
Projects and algos covering quantitative finance basics, written in Python.

This is a self-directed curriculum of eight projects. Each one builds on the ones before it: returns and risk, portfolio construction, stochastic simulation, derivatives pricing, backtesting, factor models and tail risk.

| # | Project | Key concepts |
|---|---|---|
| 1 | [Return & Risk Calculator](notebooks/01_return_risk_calculator.ipynb) | Log vs. simple returns, annualization, Sharpe ratio |
| 2 | [Portfolio Optimizer (Mean-Variance)](notebooks/02_portfolio_optimizer.ipynb) | Covariance matrix, efficient frontier, convex optimization |
| 3 | [Monte Carlo Stock Price Simulator](notebooks/03_monte_carlo_simulator.ipynb) | Geometric Brownian motion, drift and diffusion, log-normal prices |
| 4 | [Options Pricer (Black-Scholes)](notebooks/04_black_scholes.ipynb) | Black-Scholes, the Greeks, implied volatility |
| 5 | [Monte Carlo Options Pricer](notebooks/05_monte_carlo_options.ipynb) | Risk-neutral pricing, convergence, variance reduction |
| 6 | [Moving Average Crossover Backtest](notebooks/06_backtest_ma_crossover.ipynb) | Look-ahead bias, drawdowns, transaction costs, overfitting |
| 7 | [Factor Models (CAPM & Fama-French)](notebooks/07_factor_models.ipynb) | Regression, alpha vs. beta, statistical significance |
| 8 | [Value at Risk & Expected Shortfall](notebooks/08_var_cvar.ipynb) | Historical, parametric and Monte Carlo VaR, CVaR, fat tails |

## Projects

**Project 1: Return & Risk Calculator**
Return & Risk Calculator that takes up to four user-specified stock tickers, pulls their historical price data from Yahoo Finance, and computes three core quantitative metrics:
  - annualized return (simple and log)
  - annualized volatility (scaled up to annual figure *√252)
  - Sharpe ratio (how much excess return per unit of risk taken)

All of this is presented in a four-panel dashboard: a normalized price chart that puts all tickers on equal footing, a return distribution histogram that reveals the shape and spread of daily moves, a volatility bar chart for quick comparison across tickers, and a risk-vs-return scatter plot with iso-Sharpe curves that lets you see at a glance which stocks offered the best return for the risk assumed.

**Project 2: Portfolio Optimizer (Mean-Variance)**
Given a set of assets, compute the efficient frontier using scipy.optimize. Find the minimum-variance and max-Sharpe portfolios using covariance matrices, diversification, and convex optimization. The risk-free rate is the current 13-week Treasury bill yield.

**Project 3: Monte Carlo Stock Price Simulator**
Estimates a stock's drift (μ) and volatility (σ) from its history, then simulates 1,000 one-year price paths with Geometric Brownian Motion. The simulated cone of outcomes is checked against GBM's closed-form solution, and the terminal prices confirm that GBM produces log-normally distributed prices.

**Project 4: Options Pricer (Black-Scholes)**
Implements the Black-Scholes formula for European calls and puts from scratch, along with all five Greeks (delta, gamma, vega, theta, rho). Includes a put-call parity check and an implied-volatility solver that recovers σ from an option price.

**Project 5: Monte Carlo Options Pricer**
Prices the same options by simulating 50,000 terminal prices under the risk-neutral measure, averaging the payoffs and discounting. The result is validated against Black-Scholes, with convergence plots showing the error shrinking as 1/√N and antithetic variates reducing it further.

**Project 6: Moving Average Crossover Backtest**
Backtests a 50/200-day moving-average crossover against buy-and-hold, with transaction costs, drawdowns, CAGR and Sharpe. The signal is lagged a day to prevent look-ahead bias, and a parameter sweep checks whether the result is robust or just fitted to the past.

**Project 7: Factor Models (CAPM & Fama-French)**
Regresses a stock's excess returns on the CAPM, Fama-French 3-factor and 5-factor models to separate alpha from factor exposure. Reports t-statistics, p-values and R², and uses rolling regressions to show how factor betas drift over time.

**Project 8: Value at Risk & Expected Shortfall**
Measures the downside risk of a five-stock portfolio with historical, parametric and Monte Carlo VaR, plus CVaR (expected shortfall). Shows where the normal assumption understates tail risk, and backtests the VaR models with the Kupiec test.

## Running the notebooks

Requires Python 3.10 or newer.

```bash
pip install -r requirements.txt
```

Open any notebook in Cursor or Jupyter and run all cells. Projects 1–4 ask for ticker symbols when they start. Each notebook saves its dashboard as a PNG next to itself; the same chart is embedded in the notebook's output.

## Data sources

- Daily prices: Yahoo Finance, via [yfinance](https://github.com/ranaroussi/yfinance)
- Risk-free rate: 13-week Treasury bill yield (`^IRX`)
- Factor returns: [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

For learning purposes only, not investment advice.

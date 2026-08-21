# Market Risk Foundations with Python

A collection of self-directed Python notebooks exploring common trading and market-risk workflows using Pandas, NumPy and SciPy.

The repository connects financial concepts with practical data analysis, including returns, position P&L, trade validation, portfolio covariance, volatility, VaR, stress testing and derivatives.

## Notebooks

| Notebook | Topics |
|---|---|
| `01_prices_returns_pnl.ipynb` | Simple/log returns, long and short positions, exposure and daily P&L |
| `02_trade_validation_pnl_reconciliation.ipynb` | Trade validation, instrument enrichment, positions, cash flows, marking and P&L reconciliation |
| `03_portfolio_covariance_volatility.ipynb` | Covariance, correlation, diversification and portfolio variance |
| `04_var_es_stress_drawdown.ipynb` | Historical/parametric VaR, Expected Shortfall, drawdown and stress testing |
| `05_futures_hedging.ipynb` | Futures P&L, multipliers, notional exposure and hedging |
| `06_options_scenario_analysis.ipynb` | Option payoffs, Greeks, volatility shocks and scenario analysis |

## Current status

- [x] Prices, returns and P&L
- [x] Trade validation and P&L reconciliation
- [ ] Portfolio covariance and volatility
- [ ] VaR, Expected Shortfall and stress testing
- [ ] Futures and hedging
- [ ] Options and scenario analysis

## Setup

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

```bash
python -m pip install -r requirements.txt

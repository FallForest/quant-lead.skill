# Quant Research Playbook

## Objective Framing

- Treat high return as risk-adjusted excess return, not raw annualized return.
- Define completion using a metric basket instead of a single score:
  - Annualized excess return
  - Sharpe and Calmar
  - Max drawdown
  - Turnover and capacity
  - Net performance after costs

## Data and Label Integrity

- Check look-ahead leakage, survivor bias, and stale fundamentals.
- Version data snapshots and feature generation configs.
- Report train, validation, and test date ranges explicitly.

## Validation Standards

- Prefer walk-forward or purged/embargo-style validation over random splits.
- Always report out-of-sample results and regime sensitivity.
- Include confidence intervals or stability summaries when possible.

## Factor Governance

- Start from economic intuition and tradability.
- Standardize processing order:
  - Winsorization or clipping
  - Scaling and normalization
  - Neutralization where required
- Keep factors only when they are robust across windows and cost assumptions.

## Model Governance

- Build strong baselines before complex architectures.
- Require ablation studies to isolate alpha contributors.
- Track sensitivity to training seeds, hyperparameters, and data revisions.

## Portfolio and Execution Governance

- Convert scores to weights under explicit risk constraints:
  - Sector/style exposures
  - Single-name caps
  - Leverage and drawdown controls
- Model transaction costs, slippage, and liquidity limits.
- Reject improvements that disappear after realistic cost assumptions.

## Robustness and Overfitting Controls

- Run stress windows (high volatility, liquidity shock, style rotation).
- Track how often the strategy remains profitable by period, not just aggregate return.
- Use overfitting-aware evaluation for broad model and factor searches.

## Suggested References

- Bailey and Lopez de Prado, [The Deflated Sharpe Ratio](https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf).
- Bailey et al., [The Probability of Backtest Overfitting](https://www.davidhbailey.com/dhbpapers/probability_of_backtest_overfitting.pdf).
- Yang et al., [Qlib: An AI-oriented Quantitative Investment Platform](https://arxiv.org/abs/2009.11189).

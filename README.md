# quantitative-portfolio-analysis
Python-based quantitative portfolio optimization, risk analysis, and backtesting using Modern Portfolio Theory

# Quantitative Portfolio Analysis

## Overview

A Python-based quantitative finance project
exploring portfolio optimization, risk measurement,
and historical investment performance.

The project applies Harry Markowitz's Modern
Portfolio Theory to a diversified universe of
20 publicly traded stocks.

## Objectives

- Analyze historical stock returns and volatility.
- Examine correlation and covariance.
- Optimize portfolio allocations.
- Construct the Efficient Frontier.
- Calculate VaR, CVaR, and maximum drawdown.
- Backtest portfolio strategies against SPY.

## Technologies

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- yfinance
- Jupyter Notebook

## Strategies Compared

1. Markowitz optimized portfolio
2. Constrained Markowitz portfolio
3. Equal-weight portfolio
4. SPY benchmark

## Preliminary Findings

The equal-weight portfolio outperformed the
constrained Markowitz portfolio, which
outperformed SPY during the selected
out-of-sample testing period.

## Limitations

- Historical returns do not guarantee future results.
- Stock selection introduces survivorship bias.
- Transaction costs and taxes are not included.
- Portfolio weights are held constant during testing.

## Future Improvements

- Rolling-window optimization
- Transaction cost modeling
- Stress testing
- Additional risk metrics
- Sector-level analysis

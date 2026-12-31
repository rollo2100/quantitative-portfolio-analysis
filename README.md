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

## Results

Efficient Frontier:
<img width="1182" height="771" alt="Screenshot 2026-12-31 170204" src="https://github.com/user-attachments/assets/7a854582-9c41-4b90-a990-c2bda624f9a0" />


Portfolio allocation:
<img width="1332" height="725" alt="Screenshot 2026-12-31 170831" src="https://github.com/user-attachments/assets/185b6120-73dd-4bbb-b7fa-74db8ba0227c" />


Backtest Preformance:
<img width="1467" height="772" alt="Screenshot 2026-12-31 170853" src="https://github.com/user-attachments/assets/824d04e8-7985-42f7-9ab7-2a7eadfc03eb" />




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

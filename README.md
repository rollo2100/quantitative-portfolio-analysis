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

## Strategies Compared

1. Constrained Markowitz portfolio
2. Equal-weight portfolio
3. SPY benchmark

## Preliminary Findings

Modern Portfolio Theory was used to construct a portfolio that maximizes the Sharpe ratio subject to long-only constraints and a maximum 15% allocation per asset. Expected returns were estimated using historical average daily returns, annualized by multiplying by 252. Portfolio weights were optimized using SciPy's Sequential Least Squares Programming (SLSQP) algorithm. 10 stocks were selected out of 20 based on their performance from 1/1/2017 to 1/1/2024.  The portfolio was then tested from 1/1/2024 to 12/30/2026.

Note: In order to stay true to the original weights selected, this was a daily rebalanced portfolio rather than a traditional buy and hold portfolio.

<img width="1332" height="725" alt="Screenshot 2026-12-31 170831" src="https://github.com/user-attachments/assets/185b6120-73dd-4bbb-b7fa-74db8ba0227c" />


<img width="1467" height="772" alt="Screenshot 2026-12-31 170853" src="https://github.com/user-attachments/assets/824d04e8-7985-42f7-9ab7-2a7eadfc03eb" />

The equal-weight portfolio outperformed the constrained Markowitz portfolio, which outperformed SPY during the selected out-of-sample testing period.

## Risk Metrics

-Sharpe Ratio: The Sharpe Ratio measures a portfolios excess return relative to its volatility. It evaluates how much return an investor receives for each unit of risk taken.

Sharpe Ratio $= \frac{R_p-R_f}{\sigma_p}$

  $(R_p)$ = Annualized portfolio return
  
  $(R_f)$ = Risk-free rate of return
  
  $(\sigma_p)$ = Annualized portfolio volatility

A higher Sharpe Ratio generally indicates better risk-adjusted performance.

-Value at Risk (VaR) and Conditional Value at Risk (CVaR): Value at Risk (VaR) estimates the potential loss of a portfolio over a specified time horizon at a given confidence level. Conditional Value at Risk (CVaR), also known as Expected Shortfall, measures the average loss among outcomes that exceed the VaR threshold.

This project uses historical simulation to estimate both metrics from observed portfolio returns.

-Maximum Drawdown: Measures the largest peak-to-trough decline in portfolio value over the evaluation period.

$MDD = \frac{\text{Peak Value}-\text{Trough Value}}{\text{Peak Value}}$

Helps evaluate the severity of historical losses and the portfolio's ability to withstand market turndowns.

## Limitations

- Historical returns do not guarantee future results.
- Stock selection introduces survivorship bias.
- Transaction costs and taxes are not included.
- Portfolio weights are held constant during testing.

## Technologies

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- yfinance
- Jupyter Notebook

## Future Improvements

- Rolling-window optimization
- Transaction cost modeling
- Stress testing
- Additional risk metrics
- Sector-level analysis

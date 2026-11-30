# Optimal Portfolio Construction for 8 Vietnamese Stocks

Group assignment, Financial Investment course, University of Economics and Law (VNU-HCM), Oct 2026.

## Overview
Built a Max Sharpe portfolio of 8 Vietnamese listed stocks (VCB, FPT, HPG, MWG, VNM, GAS, REE, GMD)
using Markowitz optimization and CAPM, based on daily closing prices from Sep 2023 to Sep 2026.

## Method
- Daily returns, volatility, correlation and covariance matrices
- Beta estimation against VN-Index
- ARIMA forecasts: VN-Index ARIMA(4,0,5), 1-year government bond yield ARIMA(3,0,4)
- CAPM expected returns, then Max Sharpe and GMVP optimization (with and without short-selling)
- Efficient frontier and Capital Allocation Line

## Key results
| Portfolio | Expected return | Std. dev. | Sharpe |
|---|---|---|---|
| Max Sharpe | 15.75% | 19.43% | 0.57 |
| Equal-weight | 15.22% | 18.77% | 0.56 |
| VN-Index | 17.12% | 18.56% | 0.67 |

The proposed portfolio did not beat VN-Index on Sharpe ratio; limitations and risks are discussed in the report.

## Files
- `report.pdf` – full report (Vietnamese)
- `portfolio_model.xlsx` – optimization workbook

## Tools
Excel, ARIMA time-series modelling

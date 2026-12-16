# econ5200-lab20-time-series
# Time Series Diagnostics and Decomposition

## Objective

I examined how seasonal patterns, stationarity, and structural breaks affect the analysis of economic time series.

## Methodology

- Applied STL decomposition to U.S. retail sales from FRED (2000–2026).
- Used logarithms to account for seasonal fluctuations that grow with sales.
- Applied ADF and KPSS tests to examine stationarity in real GDP.
- Used MSTL to separate daily and weekly seasonal patterns in simulated electricity demand.
- Constructed moving block bootstrap confidence bands for GDP trends.
- Applied PELT to detect structural breaks in GDP growth.
- Developed `src/decompose.py` for decomposition, stationarity testing, and regime analysis.

## Key Findings

- The original STL decomposition overstated the growth in seasonal fluctuations. After using logarithms, the ratio of the 2025 seasonal swing to the 2000 swing fell from 2.18 to 0.90.
- Correcting the ADF and KPSS specifications showed that log GDP is non-stationary.
- MSTL identified daily and weekly seasonal swings of 184.5 MW and 117.9 MW, respectively.
- Block bootstrap preserved dependence between neighboring quarters when estimating trend uncertainty.
- PELT identified structural breaks after 1983 and 2000. Testing GDP growth separately across regimes revealed differences in average growth and volatility.

## Conclusion

I found that choosing the wrong decomposition or stationarity test can produce misleading conclusions. Accounting for proportional seasonality, time dependence, and structural breaks provides a more reliable understanding of economic time series.

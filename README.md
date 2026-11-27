# econ3916-lab20-time-series

# Decomposing Economic Time Series

## Objective

The objective of this lab was to understand economic time series by identifying trends, seasonal patterns, stationarity, and structural breaks.

## Methodology

- I pulled 322 months of U.S. retail sales data (RSXFSN) and quarterly real GDP data (GDPC1) from 1990 using FRED and `fredapi`.
- I used classical multiplicative decomposition to separate retail sales into trend, seasonal, and residual components.
- I used STL decomposition on log retail sales to allow seasonal patterns to change over time and reduce the impact of extreme observations on the trend.
- I used the ADF and KPSS tests to determine whether GDP was stationary before and after first-differencing.
- I used the PELT algorithm from the `ruptures` library with the RBF cost model and a penalty of 1 to identify structural breaks in quarterly GDP growth.
- I compared different penalty values to understand how the penalty affects the number of structural breaks detected.
- I created a function called `seasonal_index()` using pandas to recreate the twelve seasonal factors from classical decomposition.
- For the bonus section, I used STL decomposition and PELT to analyze Boston housing prices using the Case-Shiller Home Price Index (BOXRHTNSA).

## Key Findings

- **Classical decomposition:** The seasonal fluctuations in retail sales increased as retail sales grew over time, making multiplicative decomposition more appropriate. December had the highest seasonal factor of 1.1465, while February had the lowest seasonal factor of 0.8885. This makes sense because people tend to spend more during the holiday season.

- **STL decomposition:** STL allowed seasonal patterns to change over time, while classical decomposition assumed the same seasonal pattern every year. The residual standard deviation was 0.0236 for STL compared to 0.0204 for classical decomposition. STL reduced the impact of extreme observations, such as COVID-19, on the overall trend.

- **Stationarity:** The ADF and KPSS tests suggested that GDP was non-stationary in levels but became stationary after first-differencing. This suggests that GDP is integrated of order 1, or I(1).

- **Structural breaks:** Using a penalty of 1, the PELT algorithm detected four structural breaks on 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01. These breakpoints were around major economic events, including recessions, the dot-com bubble, and the COVID-19 pandemic. A penalty of 0.5 detected 14 structural breaks, while a penalty of 2 detected none. This showed how the penalty helps balance overfitting and underfitting.

- **Seasonal index function:** My `seasonal_index()` function passed the required checks and recreated the twelve seasonal factors from classical decomposition. December's seasonal factor decreased from 1.1637 in 2000–2009 to 1.1274 in 2015–2024. This suggests that December spending became less significant relative to the overall retail sales trend over time.

- **Bonus — Boston housing prices:** Boston housing prices increased more rapidly after 2020. The residuals showed that housing prices deviated more from their expected trend during and following the COVID-19 pandemic than during the 2008 financial crisis. The PELT algorithm detected seven structural breaks, including one around the beginning of the pandemic and two in 2022.

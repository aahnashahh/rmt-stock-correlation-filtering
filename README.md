<img width="543" height="432" alt="Unknown" src="https://github.com/user-attachments/assets/b903dde2-8b1c-46a2-a672-6698f7a907fe" />
# Random Matrix Theory for Filtering Stock Correlations

## Question
Does removing noise from a stock correlation matrix produce less risky portfolios on unseen data?

## Method
1. Downloaded daily prices for 60 large US stocks (2019-2024) using yfinance.
2. Computed the correlation matrix and its eigenvalues.
3. Compared the eigenvalues to the Marchenko-Pastur noise limit from random matrix theory.
4. Replaced the noise eigenvalues with their average (eigenvalue clipping).
5. Built minimum-variance portfolios from the raw and the filtered matrices.
6. Tested them out of sample with a rolling window: 500 days to fit, then 60 days to hold.

## Results
- 4 of 60 eigenvalues lie above the noise limit. The largest (about 24.5) is the market-wide mode.
- Annual out-of-sample volatility with a 500-day window: raw 13.81%, filtered 13.90%, equal-weight 14.25%.
- At this window length (q = 60/500 = 0.12) filtering did not improve on the raw matrix.
- Effect of window length (annual out-of-sample volatility):

| Window | q = N/T | Raw | Filtered | Ledoit-Wolf | Equal-weight |
|---|---|---|---|---|---|
| 100 days | 0.60 | 21.3% | 18.5% | 17.1% | 19.6% |
| 250 days | 0.24 | 20.2% | 20.8% | 19.1% | 20.5% |
| 500 days | 0.12 | 13.8% | 13.9% | 13.3% | 14.3% |

- Filtering reduced risk only when data was scarce (100 days, q = 0.6), and the benefit disappeared at longer windows.
- Ledoit-Wolf shrinkage had the lowest volatility at every window length, so simple eigenvalue clipping did not beat this standard method.
- Volatility levels differ across rows because each window length tests a different period (only the 100-day window includes the March 2020 crash), so compare methods within a row.

## Limitations
- Only current large companies were used, so there is survivorship bias.
- No transaction costs are included.
- One market and one time period.

## How to run
Open `RMT_project.ipynb` in Google Colab and run all cells.

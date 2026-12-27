# Random Matrix Theory for Filtering Stock Correlations

## Question
Does removing noise from a stock correlation matrix produce less risky portfolios on unseen data?

## Data
Daily closing prices for 60 large US stocks from January 2019 to December 2024 (1,508 daily returns), downloaded with `yfinance`.

## Method
1. Converted prices to daily log returns and computed the 60 x 60 correlation matrix.
2. Computed its eigenvalues and compared them with the **Marchenko-Pastur** upper limit, the largest eigenvalue expected from pure noise.
3. Checked the theory on random data: the largest eigenvalue of a random matrix of the same size was 1.437, against a theoretical limit of 1.439.
4. **Filtered** the matrix by replacing all eigenvalues inside the noise band with their average (eigenvalue clipping) and rescaling to a unit diagonal.
5. Built **minimum-variance portfolios** from the raw and the filtered matrices.
6. Tested out of sample with a rolling window: fit on N days, then hold for the next 60 days, and repeat through the whole period. Compared against an equal-weight portfolio and Ledoit-Wolf shrinkage, a standard covariance cleaning method.

## Eigenvalue plot
<img width="543" height="432" alt="Unknown" src="https://github.com/user-attachments/assets/cf5da506-9569-4cb7-bd51-e57b1fb6e9bc" />

(Histogram of the correlation matrix eigenvalues with the noise limit in red.)

## Results

**Signal vs noise:** 4 of the 60 eigenvalues lie above the noise limit (about 1.44). The largest is about 24.5, so a single market-wide pattern explains roughly 40% of total variance. The next three (about 4.2, 3.9 and 1.6) likely reflect sector effects.

**Out-of-sample annual volatility** (lower is better), by window length:

| Window | q = N/T | Raw | Filtered | Ledoit-Wolf | Equal-weight |
|---|---|---|---|---|---|
| 100 days | 0.60 | 21.3% | 18.5% | 17.1% | 19.6% |
| 250 days | 0.24 | 20.2% | 20.8% | 19.1% | 20.5% |
| 500 days | 0.12 | 13.8% | 13.9% | 13.3% | 14.3% |

## Conclusion
- Filtering reduced risk only when data was scarce (100-day window, q = 0.6), where the raw matrix was so noisy that it did worse than equal-weighting.
- At 250 and 500 days, filtered and raw portfolios performed about the same, because with more data there is little noise to remove.
- **Ledoit-Wolf shrinkage had the lowest volatility at every window length**, so simple eigenvalue clipping did not beat this standard method.
- Volatility levels differ between rows because each window length tests a different period (only the 100-day window includes the March 2020 crash), so methods should be compared within a row.

## Limitations
- Only current large companies were used, so there is survivorship bias.
- No transaction costs are included.
- One market and one time period, so the results show patterns and are not proof.
- Only one noise-filtering method (eigenvalue clipping) was tested.

## How to run
Open `RMT_project.ipynb` in Google Colab and run all cells from top to bottom.

## Tools
Python, pandas, NumPy, yfinance, scikit-learn, matplotlib.

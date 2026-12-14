# Do Stocks Group by Risk and Return Instead of by Sector?

K-Means clustering analysis of 40 large U.S. stocks from 2021 through 2025. The notebook compares data-driven risk and return groupings with traditional GICS sectors.

## Contents

- `stock_risk_kmeans.ipynb` — project report, analysis, figures, and robustness checks.

## Run the notebook

The notebook was prepared for Google Colab. It downloads adjusted daily prices with `yfinance` and uses Python packages including NumPy, pandas, Matplotlib, and scikit-learn. Uncomment the installation line in the first code cell if your environment needs the packages.

## Data and limitations

The notebook uses publicly available historical market prices from Yahoo Finance through `yfinance`; see the notebook for source details, feature definitions, and analysis. The sample contains 40 well-known companies currently in the S&P 500, so it has selection and survivorship bias. Results describe historical behavior and are not investment advice.

## Author

Veer Patel · DSA 412 · NC State University · Fall 2026

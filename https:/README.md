# Sales Data Cleaning & Exploratory Analysis

A small retail sales dataset that arrives messy: mixed date formats, prices stored as text, inconsistent category names and missing values. This notebook takes it from raw to analysis-ready, then explores it.

## Files
- `project.ipynb` - the full notebook
- `sales_messy.csv` - the raw dataset

## 1. Data quality assessment

Checked before changing anything:
- duplicate rows and repeated transaction IDs
- three mixed date formats, plus one impossible date
- region and channel values with extra spaces and different casing (`" south "`, `"EAST"`, `"East"`)
- prices stored as text with `$`, `USD` and decimal commas
- quantities stored as text, including the word `two`, a `0` and a `-1`
- missing values in product, quantity and unit price

## 2. Cleaning
- dropped duplicate rows
- stripped spaces and standardised casing
- converted price to float, quantity to int, and dates with the correct day-first format
- treated impossible values (quantity <= 0) as missing instead of guessing
- filled missing prices from each product's known price, since every product has exactly one price
- left missing quantity and date as missing, and added flag columns that record which rows had a problem
- checked outliers with IQR and z-score; the values were normal sale sizes and prices, so they were kept

## 3. Exploratory analysis
- most orders are small, 1 to 3 units
- revenue by region and by sales channel
- region by channel crosstab
- correlation between quantity, price and revenue

The dataset is small, so differences between groups are described rather than over-trusted.

## 4. Encoding and scaling
- label encoding for region
- ordinal encoding for product, ordered by price
- one-hot encoding for sales channel
- frequency encoding for region
- MinMax, Standard and Robust scaling compared side by side
- scaler fitted on the training split only, to avoid data leakage

## 5. Feature engineering
- `revenue` = quantity x unit price
- date features: day of week, week number, weekend flag
- `price_category` from quantiles
- `order_size` from quantity

The notebook ends by exporting the cleaned table as `sales_clean.csv`.

## Requirements

pandas, numpy, matplotlib, seaborn, scikit-learn

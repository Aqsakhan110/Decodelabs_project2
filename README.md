# E-Commerce Orders — Outlier Detection Analysis

## Overview
This project builds on the cleaned e-commerce orders dataset (1,200 records) to identify statistical outliers in order value and understand relationships between key numeric fields. It flags unusual orders that may warrant closer review (e.g. pricing errors, bulk purchases, fraud checks) and summarizes the dataset's core distribution statistics.

## Dataset
Single sheet (`Sheet1`) containing all original order fields plus one new analysis column:

| Column | Description |
|---|---|
| *(original 14 columns)* | OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, TrackingNumber, ItemsInCart, CouponCode, ReferralSource, TotalPrice |
| `Is_Outlier` | Flags each order as `Normal` or `Outlier` based on IQR-based outlier detection on `TotalPrice` |

A separate summary panel alongside the data reports the descriptive statistics and correlations used to derive the flags.

## Method
- **Outlier detection:** IQR (interquartile range) method applied to `TotalPrice`. Orders falling outside `Q1 − 1.5×IQR` to `Q3 + 1.5×IQR` are flagged as `Outlier`.
- **Correlation checks:** Pearson correlation computed between `UnitPrice` vs `TotalPrice` and `Quantity` vs `TotalPrice` to sanity-check that order value scales sensibly with price and quantity.

## Key Results

| Metric | Value |
|---|---|
| Total orders | 1,200 |
| Normal orders | 1,192 |
| Outlier orders | 8 |
| Mean TotalPrice | 1,053.97 |
| Median TotalPrice | 823.62 |
| Q1 (25th percentile) | 410.52 |
| Q3 (75th percentile) | 1,578.48 |
| Min value | 11.39 |
| Max value | 3,456.40 |
| Correlation: UnitPrice vs TotalPrice | 0.72 |
| Correlation: Quantity vs TotalPrice | 0.62 |

## Insights
- Only **8 of 1,200 orders (0.67%)** were flagged as statistical outliers — the dataset is largely well-behaved with no major pricing anomalies.
- `TotalPrice` shows a moderate-to-strong positive correlation with both `UnitPrice` (0.72) and `Quantity` (0.62), confirming order value scales as expected with these two drivers rather than being distorted by data errors.
- The gap between the median (823.62) and mean (1,053.97) suggests a right-skewed distribution — a small number of high-value orders pull the average upward, which is typical for order-value data and consistent with the flagged outliers.

## Tools Used
- Microsoft Excel (formulas: QUARTILE, IF-based IQR bound checks, CORREL)

## Next Steps
- Investigate the 8 flagged outlier orders individually to confirm whether they are genuine bulk/high-value purchases or data entry errors.
- Extend outlier detection to `Quantity` and `UnitPrice` independently for a fuller data quality picture.

---
*Part of a data analytics portfolio — builds on the cleaned dataset from the companion data cleaning project.*

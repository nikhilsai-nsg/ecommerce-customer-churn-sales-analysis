# E-commerce Customer Churn & Sales Trend Analysis

**Data Science Internship — Project 3**  
End-to-end exploratory data analysis, RFM customer segmentation, rule-based inactivity (potential churn) analysis, pivot-table reporting, and business intelligence visualization on real-world e-commerce transactions.

---

## Project Objectives

1. **Sales Trends:** Analyze monthly and daily revenue, completed orders, average order value (AOV), month-over-month (MoM) growth, and seasonality.
2. **Geographic & Product Performance:** Identify top-performing countries and merchandise SKUs while separating non-product postage/fee codes.
3. **Customer Behaviour:** Understand purchasing frequency, one-time vs. repeat buyer value, day-of-week patterns, and peak ordering hours.
4. **Customer Segmentation (RFM):** Score and segment identified customers using Recency, Frequency, and Monetary quantiles with safe tie handling.
5. **Inactivity / Potential Churn Analysis:** Apply a transparent, rule-based inactivity indicator (0–30, 31–90, >90 days) anchored at the final transaction date—explicitly noting that the dataset has no verified churn label.
6. **Actionable Business Recommendations:** Translate quantitative findings into concrete retention, growth, merchandising, and data-hygiene actions.

---

## Project Structure

```text
Ecommerce-Customer-Churn-Sales-Analysis/
├── data/
│   └── online_retail.xlsx      # Official UCI Online Retail dataset (unmodified, offline-ready)
├── ecommerce_analysis.ipynb    # Main analysis notebook (executed with outputs & 8 charts)
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation, attribution & findings
└── .gitignore                  # Excludes .venv/, caches, checkpoints, OS files
```

---

## Dataset Attribution & License

- **Dataset:** Online Retail (UCI Machine Learning Repository, ID: 352)
- **Author / Donor:** Daqing Chen (School of Engineering, London South Bank University)
- **Year:** 2015 (Transactions span **1 December 2010 – 9 December 2011**)
- **Official Info Page:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Direct Download Archive:** https://archive.ics.uci.edu/static/public/352/online+retail.zip
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Citation:**
  > Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

The original Excel workbook is stored locally at `data/online_retail.xlsx` (541,909 rows × 8 columns, ~22.6 MB) and kept unmodified so the notebook executes **100% offline**. No fabricated or synthetic transaction data is used anywhere in this project.

---

## Setup & Running Offline

1. **Create and activate a virtual environment (Windows PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   *(On macOS/Linux: `source .venv/bin/activate`)*

2. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook and open `ecommerce_analysis.ipynb`:**
   ```powershell
   jupyter notebook ecommerce_analysis.ipynb
   ```
   The notebook reads `data/online_retail.xlsx` directly from disk and requires no internet connection.

4. **To re-execute the entire notebook from the command line:**
   ```powershell
   jupyter nbconvert --to notebook --execute --inplace ecommerce_analysis.ipynb
   ```

---

## Technologies Used

- **Python 3.13**
- **Pandas** — data cleaning, datetime features, aggregations, `pd.pivot_table()`, quantile scoring
- **NumPy** — numerical operations and binning
- **Matplotlib & Seaborn** — publication-quality charts and heatmap
- **OpenPyXL** — `.xlsx` workbook reading
- **Jupyter Notebook** — interactive narrative and reproducible outputs

---

## Key Analytical Highlights

| Metric | Value |
|---|---|
| Raw dataset dimensions | 541,909 rows × 8 columns |
| Exact duplicates removed (`keep='first'`) | 5,268 rows (0.97%) |
| Completed valid sale lines (`sales_df`) | 524,878 rows (19,960 unique orders) |
| Gross completed sales | **£10,642,110.80** |
| Returns / cancellations (`C`-prefixed invoices) | **-£893,979.73** (9,251 rows, 8.40% of gross) |
| Net sales (Gross + Cancellations) | **£9,748,131.07** |
| Guest checkout revenue (missing `CustomerID`) | £1,754,901.91 (16.49% of gross — retained in store totals) |
| Unique identified customers (valid sales) | **4,338** |
| Best full month | **November 2011** (£1,503,866.78, 2,769 orders) |
| Weakest full month | **February 2011** (£522,545.56, 1,100 orders) |
| Partial final month | December 2011 (1–9 Dec only; flagged separately) |
| **Champions** RFM segment | 941 customers (**21.7%**) → **£5,741,913.58 (64.6%)** revenue |
| Recently Active (`0–30 days`) | 1,667 customers (**38.4%**) |
| At Risk (`31–90 days`) | 1,222 customers (**28.2%**) |
| Potentially Churned (`>90 days`) | 1,449 customers (**33.4%**) — incl. 70 high-value buyers (£389.5k) |

---

## Important Methodological Notes & Limitations

- **No Ground-Truth Churn Labels:** Inactivity thresholds (`0–30`, `31–90`, `>90` days) relative to `2011-12-09` are **rule-based indicators**, not verified real-world customer churn. Seasonality, holiday gift buying, and wholesale reordering cycles can cause legitimate >90-day gaps.
- **No Look-Ahead Bias Claim:** Metrics are computed retrospectively for descriptive BI reporting; predictive modeling would require a strict temporal train/test split.
- **Tied RFM Quantiles:** Because 34.4% of customers placed only 1 order, `rank(method="first")` is used before `pd.qcut(..., 5)` to ensure equal-sized quintile buckets without duplicate bin-edge errors; true `Frequency == 1` is checked explicitly for `New Customers`.
- **Guest Checkouts:** 135,080 raw rows (24.93%) lack `CustomerID` and cannot be assigned to RFM or inactivity segments, though they remain included in store-wide revenue, product, and country totals.
- **Gross vs. Net & Fee Codes:** Returns/cancellations and non-product service/adjustment codes (`DOT`, `POST`, `M`, `AMAZONFEE`, `B`, `C2`, `BANK CHARGES`, `S`, `PADS`) are explicitly separated so product rankings and net revenue remain accurate.
- **Partial December 2011 & No Saturday Orders:** December 2011 covers only 9 trading days, and no Saturday transactions appear in the dataset.
- **Correlation ≠ Causation:** Observed inactivity and seasonal patterns do not prove underlying causes.

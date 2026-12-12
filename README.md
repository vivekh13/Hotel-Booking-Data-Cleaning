# Data Cleaning & Preprocessing: Hotel Booking Demand

Week 2 Data Cleaning and Preprocessing project on the **Hotel Booking Demand** dataset (`119,390` raw rows, `32` columns), focused on auditing data integrity issues, validating cleaning choices with statistical tests, and measuring Before-vs-After impact in Python.

## Dataset
- **Source:** Hotel Booking Demand (`hotel_bookings.csv`) — Antonio, Almeida & Nunes (Kaggle)
- **Raw Shape:** 119,390 rows × 32 columns
- **Cleaned Shape:** 87,221 rows × 34 columns (with engineered features)

## Key Cleaning Steps & Statistical Validation
- **Missing Values:** Dropped `company` (94.31% missing), filled `country` with `'Unknown'`, imputed `children` with `0`, and filled `agent` (13.69% missing) with `0` (`Direct / No Agent`). A **Chi-square test** confirmed missing `agent` rows were not random (`24.66%` vs `39.00%` cancellation rate, `p < 0.001`).
- **Anomalies & Outliers:** Removed `180` physically impossible zero-guest bookings and `2` invalid `adr` outliers (`-6.38` and `5400.0`).
- **Deduplication:** Removed `31,987` exact duplicate rows after filtering, correcting an inflated cancellation rate (`37.04%` → `27.53%`).
- **Distribution & Signal Check:** `adr` skewness improved from `10.53` to `0.88` (**Levene's test:** `stat = 464.61, p < 0.001`), and a **Mann-Whitney U test** confirmed canceled bookings still show double the median lead time (`80` vs `38` days, `p < 0.001`).
- **Feature Engineering:** Parsed `arrival_date` and `reservation_status_date` to `datetime`, and created `total_guests`, `total_nights`, and `estimated_revenue`.

## Files Included
- `Week2_Hotel_Data_Cleaning.ipynb` — Complete Python cleaning & statistical validation notebook
- `Week2_Hotel_Data_Cleaning_Report.docx` — Full Week 2 report with rationale, code, and Before/After comparisons
- `adr_before_after_boxplot.png`, `adr_before_after_hist.png`, `lead_time_vs_cancel.png` — Saved validation plots

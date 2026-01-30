# Lab 2 — Data Collection and Pre-processing

This project implements an end-to-end data engineering pipeline applied to a
realistic e-commerce dataset. The workflow covers data ingestion, cleaning,
transformation, feature engineering, aggregation, and serialization, following
best practices for reproducible data analysis.

The goal of this lab is to demonstrate the ability to structure data processing
logic, document design decisions, and prepare clean, enriched data for downstream
analytics or machine learning tasks.

## Quick Start

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells from top to bottom.

## Data Sources

Primary dataset:
1000 Sales Records (ExcelBIAnalytics)
https://excelbianalytics.com/wp/downloads-18-sample-csv-files-data-sets-for-testing-sales/

Secondary metadata:
Coupon lookup table created synthetically for educational purposes and stored
as data/coupons_metadata.csv.
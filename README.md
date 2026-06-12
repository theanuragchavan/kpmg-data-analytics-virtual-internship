# KPMG AU Data Analytics Virtual Internship (Forage)

Three-phase consulting engagement simulation: data quality audit, customer segmentation and EDA, and a Tableau dashboard identifying high-value customer segments for Sprocket Central Pty Ltd.

## Tasks

### Task 1 — Data Quality Analysis (`Task 1/KPMG - TASK 1.ipynb`)
Audited three datasets (customer demographics, customer addresses, transactions) for data quality issues: missing values, duplicates, inconsistent formatting, cardinality problems, and out-of-range values. Produced a structured data quality report with issue count per column and recommended fixes.

### Task 2 — Customer Segmentation & EDA (`Task 2/KPMG - Task 2.pptx`)
Analysed 3 years of transaction history to identify high-value customer segments using RFM (Recency, Frequency, Monetary) analysis. Identified the demographic and behavioural attributes of the most profitable customers.

### Task 3 — Tableau Dashboard (`Task 3/KPMG - Task 3.pdf`)
Built a Tableau dashboard presenting the segment findings and a recommendation for which new customer prospects Sprocket Central should target.

## Setup

```bash
pip install pandas openpyxl
jupyter notebook "Task 1/KPMG - TASK 1.ipynb"
```

## Dataset

`Dataset/KPMG_VI_New_raw_data_update_final.xlsx` — anonymised synthetic dataset provided by the Forage programme (3 sheets: CustomerDemographic, CustomerAddress, Transactions).

## Notes

- Completed as part of the KPMG AU Data Analytics Virtual Experience on Forage (certificate issued)
- Tableau visualisation output is in `Task 3/KPMG - Task 3.pdf`

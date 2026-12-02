# Bank Loan Analysis

Interactive Power BI dashboard built from two datasets of 39,717 customer loan records each (Finance domain), prepared with Python in Google Colab.

## Tools
Python (pandas), Google Colab, Power BI Desktop

## Approach
1. Loaded Finance_1 and Finance_2 and verified the full row counts.
2. Cleaned the data and joined on `id` (39,717 rows, no loss).
3. Fixed corrupted date values (month-year stored as 2026 dates) to rebuild loan years 2007-2011.
4. Exported a cleaned table and built a 2-page Power BI dashboard.

## KPIs
1. Year-wise loan amount
2. Grade and sub-grade wise revolving balance
3. Total payment: Verified vs Non-Verified
4. State-wise and month-wise loan status
5. Home ownership vs last payment date

## Key findings
- Lending grew from 2.2M (2007) to 260.5M (2011).
- Grades A to C hold about 73% of the revolving balance.
- Verified loans bring in about 68% of total payments.
- 83% of loans are Fully Paid, 14% Charged Off and 3% Current.

## Dashboard
![Overview](dashboard/screenshots/overview.png)
![State and Home Ownership](dashboard/screenshots/state_home_ownership.png)

## Files
- `notebook/` Python data preparation (Google Colab)
- `dashboard/` Power BI file (.pbix) and PDF export
- `presentation/` Project presentation

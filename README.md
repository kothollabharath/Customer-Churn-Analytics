# DATHEON Task 3: Customer Cohort and Churn Analytics

## About the project

The goal of this project is to understand why telecom customers leave and which groups need more attention. The analysis uses the IBM Telco Customer Churn dataset, with 7,043 customer records.

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

## Analysis

- Checked for duplicate records and missing values. Converted TotalCharges to a numeric column and filled 11 blank entries for customers with zero tenure.
- Calculated the overall churn and retention rates.
- Grouped customers by tenure, contract type, payment method and monthly charges.
- Created a retention matrix and a churn heatmap to compare customer groups.
- Identified high-risk service segments and prepared retention recommendations.

## Main findings

- Overall churn is 26.54% (1,869 out of 7,043 customers), while retention is 73.46%.
- Customers in their first 12 months have a churn rate of 47.44%.
- Month-to-month contracts have a churn rate of 42.71%, compared with 2.83% for two-year contracts.
- Electronic check users have the highest churn rate among payment methods at 45.29%.
- The highest-risk contract and service segment with at least 50 customers is month-to-month fiber optic users without technical support, with 57.52% churn (1,033 out of 1,796).

The company could test better onboarding, voluntary longer-term plans, easier payment options, plan-price reviews and proactive technical support.

## Cohort retention matrix

![Cohort retention matrix](outputs/Cohort_Retention_Matrix.png)

The matrix compares the percentage of non-churned customers across tenure groups and contract types.

## Project files

- `Customer_Churn_Analysis.ipynb` - Python notebook with the analysis and charts
- `data/` - Original IBM Telco dataset
- `outputs/` - All ten chart PNG files
- `Churn_Analysis_Report.pdf` - Final analysis report
- `business_findings.md` - Findings and retention recommendations

## How to run

Open the project folder in a terminal and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open the notebook, then restart the kernel and run all cells. VS Code with the Jupyter extension also works. Click Run All to display each chart and result beneath its own code cell. All ten PNG charts are also saved separately in the outputs folder. Running the notebook regenerates the cleaned dataset and detailed summary tables (not separately included in this compact submission).

## Note

The dataset is a single snapshot without signup dates, churn dates or monthly customer history. The matrix shows observed retention by tenure, not historical signup-cohort retention. The extra Kaplan–Meier chart assumes tenure represents event or censoring time; those assumptions cannot be verified here, so it is exploratory rather than a future churn forecast. The findings show associations, not proof of what causes churn.

The project includes a PDF report and Python visualizations, rather than a Power BI file.

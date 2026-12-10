# Customer Churn Data Cleaning & Validation


<p align="center">
  <img src="assets/project-overview.svg" alt="customer churn data cleaning project overview" width="100%">
</p>


<p align="center">
  <img src="assets/project-overview.svg" alt="customer churn data cleaning project overview" width="100%">
</p>

A beginner-friendly Pandas notebook that prepares a sample customer churn dataset for downstream analysis by checking its structure, standardizing column names, validating numeric fields and exporting a cleaned CSV.

## What the notebook does

1. Loads the supplied customer churn sample.
2. Inspects dimensions, data types, missing values and duplicate records.
3. Standardizes column names to lowercase snake_case.
4. Trims whitespace from text values.
5. Converts numeric columns to explicit numeric types.
6. Checks numeric ranges and validates the relationship between TotalCharges, MonthlyCharges and TenureMonths.
7. Exports a cleaned CSV without the DataFrame index.

The notebook reports that the supplied sample contains no missing values or duplicate rows, so it does not perform unnecessary imputation or row deletion.

## Files

- `customer_churn_data_cleaning.ipynb` — complete cleaning and validation workflow.
- `customer_churn_sample (1).csv` — source sample dataset.

The notebook writes `customer_churn_sample_cleaned.csv` when executed. The generated output is not required to be committed; it can be recreated locally.

## Run locally

1. Install Python 3.9 or later.
2. Install dependencies:

   ```bash
   python -m pip install pandas jupyter
   ```

3. Open the notebook in Jupyter:

   ```bash
   jupyter notebook customer_churn_data_cleaning.ipynb
   ```

4. Run all cells from top to bottom.

The notebook loads `customer_churn_sample (1).csv` from the same working directory. If you rename the CSV, update the `input_file` value in the first code cell.

## Learning outcomes

- Data inspection and quality checks
- Column-name and text standardization
- Numeric type validation
- Duplicate and missing-value handling
- Basic business-rule validation
- Exporting clean data for further analysis

This is a small educational dataset and should not be used to make real customer-retention decisions.

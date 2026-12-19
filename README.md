# Customer Data Pre-processing in Pure Python

Turning a flat CSV of 1,000 customer records into clean, nested JSON with only Python's standard library, then exploring the cleaned data with pandas and Seaborn.

**Tools:** Python (csv, json), pandas, Matplotlib, Seaborn
**Context:** MSc Artificial Intelligence and Data Science, University of Hull (Programming for Data Science and AI module, 2026)

## What it does

**Data processing (standard library only)**
1. Reads the raw CSV with the `csv` module and handles a missing file.
2. Rebuilds the flat columns into nested records for **vehicle**, **credit card** and **address**, casting each value to the right type.
3. Finds 19 rows with blank or invalid dependants values, replaces them with 0 and reports which rows were fixed.
4. Writes every customer to `processed.json`.
5. Splits customers into `retired.json` (246 people) and `employed.json`.
6. Flags credit cards with more than 10 years between start and expiry into `remove_ccard.json`.
7. Adds a salary-to-commute metric and sorts customers by it into `commute.json`.

**Analysis**
- Distributions of age and dependants, age against salary, salary conditioned on dependants and marital status, and commute distance against salary.

![Age vs salary](images/age_vs_salary_jointplot.png)

## Project structure

```
customer_data_preprocessing.ipynb   processing and analysis, with outputs
images/                             charts produced by the notebook
```

## How to run

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook customer_data_preprocessing.ipynb
```

The input file (`acw_user_data.csv`, fictional customer records) was supplied by the university and isn't included here.

## Author

Shisham Bhattarai, MSc AI and Data Science, University of Hull

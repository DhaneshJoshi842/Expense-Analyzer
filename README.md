# Expense Analyzer

A Python notebook that reads income and expense transactions from a CSV file and prints a report for each month. The report shows totals, the remaining balance, spending by category and a few key figures.

I built it as a learning project in a data science course, using only Python's standard library.

## What it does

- **Loads** transactions from a CSV file, whose name you type when the notebook runs
- **Validates** the file before using it:
  - the headers must be exactly `Date, Category, Description, Amount, Type`
  - `Date` must be in `YYYY-MM-DD` format
  - `Amount` must be a number
  - `Type` must be `Income` or `Expense`
- **Finds every month** in the file and prints a report for each, in date order
- **Calculates for each month:**
  - total transactions, income and expenses
  - remaining balance (income − expenses)
  - total spending per category
  - the highest expense, the average expense and the highest-spending category

## CSV format

```csv
Date,Category,Description,Amount,Type
2026-11-01,Food,Lunch,150,Expense
2026-11-01,Salary,Monthly salary,39000,Income
2026-11-10,Travel,Petrol,500,Expense
```

| Column | Description |
|---|---|
| `Date` | Date of the transaction, `YYYY-MM-DD` |
| `Category` | For example Food, Travel, Shopping or Salary |
| `Description` | Short note about the transaction |
| `Amount` | A number. Decimals are allowed, like `449.50` |
| `Type` | `Income` or `Expense` |

## Files

| File | Purpose |
|---|---|
| `analyzer.ipynb` | The analyzer notebook |
| `exepence.csv` | Small sample file (8 transactions) |
| `exepence2.csv` | Larger sample file (40 transactions, Oct–Dec 2026) |
| `exepence_invalid.csv` | A file with deliberate errors, for testing the validation |

## How to run

1. Install Python 3 and Jupyter, or open the notebook in VS Code.
2. Open `analyzer.ipynb`.
3. Run all cells.
4. When asked, type a CSV file name, for example `exepence2.csv`.

## Sample output

For November 2026 in `exepence2.csv`:

```
======================================
 PERSONAL EXPENSE ANALYZER 2026-11
======================================

TRANSACTION OVERVIEW
--------------------------------------
Total Transactions : 13
Total Income       : Rs. 39000.0
Total Expenses     : Rs. 12148.0
Remaining balance  : Rs. 26852.00

CATEGORY-WISE EXPENSES
--------------------------------------
Food               : Rs. 2100.0
Utilities          : Rs. 2079.0
Travel             : Rs. 820.0
Entertainment      : Rs. 649.0
Shopping           : Rs. 5000.0
Gym                : Rs. 1500.0

EXPENSE INSIGHTS
--------------------------------------
Highest Expense           : Rs. 3200.0
Average Expense           : Rs. 1012.33
Highest Spending Category : Shopping
```

With an invalid file, the notebook prints what is wrong and doesn't print a report:

```
Invalid CSV: wrong Amount in row {'Date': '2026-11-10', 'Category': 'Travel', 'Description': 'Petrol', 'Amount': 'five hundred', 'Type': 'Expense'}
```

## Concepts used

- Reading CSV files with `csv.DictReader`
- Validating data with `try` / `except` and `datetime.strptime`
- Grouping and totals with dictionaries
- Using a set to collect the unique months
- Formatting output with f-strings (`:.2f`, `:<19`)

## Possible improvements

- Add thousand separators to amounts (`39,000.00`)
- Handle a month that has income but no expenses (the average currently divides by zero)
- Save each monthly report as a JSON file
- Add charts of spending by category

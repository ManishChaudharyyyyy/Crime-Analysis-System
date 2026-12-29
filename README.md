# Crime Analysis System

A menu-driven Python application for exploring the included [crime dataset](crime_csv.csv). Inspect a pandas DataFrame, select rows and columns, sort records and compare distributions with Matplotlib.

## Run locally

Use Python 3.9+ and run these commands from the repository root. The script opens an interactive menu and charts require a graphical desktop.

```sh
python -m pip install pandas numpy matplotlib
python Crime_ex.py
```

Use your own Python environment. The script uses the standard library version of pathlib.

## First run

| Menu | What to try |
| --- | --- |
| 1 | Read the CSV from the working directory |
| 2 | Inspect column labels and DataFrame dimensions |
| 3 | Compare selected rows or sort values |
| 4 | Experiment with changes to the in-memory data |
| 5 | Draw a line chart, bar chart or histogram |
| 6 | Exit |

Start with the dimensions, inspect a few rows and then choose a chart. Close the chart window to return to the program. The script does not automatically save edits to the source CSV.

## Scope

[Crime_ex.py](Crime_ex.py) is a descriptive analysis exercise. Treat the charts as summaries of the included records. Comparisons between regions require additional context such as population, time period and reporting coverage.

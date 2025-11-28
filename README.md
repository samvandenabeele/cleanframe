# cleanframe

cleanframe is a lightweight Python package that automatically:

- cleans messy CSV/Excel files
- normalizes column names
- infers data types
- fixes dates and numbers
- drops empty rows/columns
- generates a cleaning report

## Installation

pip install cleanframe

## Usage

```python
import cleanframe as cf

df, meta = cf.load("data.csv")
df, report = cf.clean(df)

print(cf.report.format_report(report))
```

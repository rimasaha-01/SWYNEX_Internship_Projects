
# SWYNEX Internship Task 01
## Source Data Profiling and Validation

### 1. Project Overview
This project focuses on profiling and validating a synthetic retail dataset using Python and Pandas.

The objective is to examine source-data structure, key uniqueness, timestamp validity, and basic data quality.

### 2. Tools and Technologies
- Python
- Pandas
- VS Code
- Jupyter Notebook

### 3. Input Files
The `data` folder contains:
- practice-data.csv
- data-dictionary.csv
- validation-template.csv

The dataset contains 160 records and 6 columns.

### 4. Profiling Activities
The following checks were performed:
- Dataset dimensions and data types
- Missing values
- Duplicate records
- Event ID and Order ID uniqueness
- Identifier format validation
- Timestamp conversion and validity
- Timestamp chronological ordering
- Negative amount checks
- Status and region value profiling

### 5. Validation Test Cases
Three validation cases were performed:

1. Event ID Uniqueness
2. Timestamp Validity
3. Amount Non-Negativity

Expected and observed results are recorded in `output/validation_results.csv`.

### 6. Output Files
The `output` folder contains:
- profile_summary.csv
- data_profiling_report.txt
- validation_results.csv

### 7. Assumptions and Limitations
- The supplied dataset is synthetic and used only for practice.
- Identifier formats were checked against the supplied examples.
- The data dictionary provides example values, not a complete list of allowed status or region values.
- No source-data corrections were made as part of the profiling checks.
- Validation results apply only to the supplied dataset and checks performed.

### 8. How to Run
1. Install Python.
2. Install Pandas using `pip install pandas`.
3. Open the project folder in VS Code.
4. Open `data_profiling.ipynb`.
5. Execute the notebook cells in order.


# DATA ANALYST INTERNSHIP
## TASK 01 - CLEAN TRANSACTION RECORDS

### 1. Project Overview
This project cleans a fictional retail sales dataset
for a simulated retail profitability exercise.

### 2. Input Files
- retail-sales-raw.csv
- data-dictionary.xlsx
- validation-template (1).csv

### 3. Tools Used
- Python
- Google Colab
- Pandas
- NumPy

### 4. Data Cleaning Operations
1. Inspected duplicate transaction records.
2. Removed exact duplicate rows, keeping the first copy.
3. Identified invalid dates.
4. Identified missing unit prices.
5. Quarantined records with invalid dates or missing prices.
6. Standardized category labels.
7. Calculated sales amounts for valid non-returned records.

### 5. Cleaning Summary
Original records: 525
Exact duplicates removed: 25
Records after duplicate removal: 500
Invalid dates after duplicate removal: 10
Missing unit prices after duplicate removal: 8
Accepted records: 483
Quarantined records: 17

### 6. Validation
Three validation cases were performed:
- T01: Normal input
- T02: Empty input
- T03: Constraint violation

Validation results are available in validation-results.csv.

### 7. Assumptions
- Exact duplicate rows are removed, keeping the first copy.
- Records with invalid dates or missing unit prices are quarantined.
- Original input data is preserved.
- Returned transactions have zero sales amount in the sales_amount field.

### 8. Limitations
- This is a fictional practice dataset.
- Quarantined records require further review before use.
- No real customer or production data was used.

### 9. Reproducibility
Run the Python code cells in the Google Colab notebook
in the order provided in the project workflow.

### 10. Output Files
- clean-retail-sales.csv
- quarantined-records.csv
- quality-log.csv
- validation-results.csv

Project completed as a simulated data cleaning exercise.

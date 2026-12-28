PROJECT REPORT – CLEAN WORKBOOK

*Project:* Advanced Excel MIS Internship – Task 01  
*Assignment:* Clean Workbook  
*Tool Used:* Microsoft Excel

 1. Project Objective
The objective of this project was to import the supplied CSV dataset into Microsoft Excel, standardize dates and numeric data types, perform data quality checks, and validate the workbook using three test cases.

 2. Input Dataset
*Input file:* practice-data.csv
- Total records: 160
- Total fields: 6
- Fields: record_id, date, team, target, actual, cost.

3. Cleaning Activities Performed
The following activities were completed:

1. Imported the original CSV dataset into Microsoft Excel.
2. Converted the date column from text into proper Excel date values.
3. Standardized the date display format to dd-mm-yyyy.
4. Verified that target, actual and cost were recognized as numeric values.
5. Preserved the original six field names.
6. Created a separate cleaned Excel workbook.

4. Data Quality Checks
The following checks were performed:

| Check | Result |
|---|---|
| Total records | 160 |
| Total fields | 6 |
| Missing values | 0 |
| Duplicate record IDs | 0 |
| Date type verification | Passed |
| Numeric type verification | Passed |

No missing values or duplicate record IDs were identified in the original dataset.

5. Validation Testing
Three validation cases were performed.

**T01 – Normal Input**

Expected: All 160 records should import correctly.

Observed: All 160 records were imported and data types were verified.

Result: PASS.

**T02 – Missing or Empty Input**

Expected: A missing date should be identified.

Observed: One missing date was identified using the COUNTBLANK function.

Result: PASS.

**T03 – Constraint Violation**

Expected: A negative cost value should be identified.

Observed: One negative cost value was identified using the COUNTIF function.

Result: PASS.

6. Assumptions

- Cost must be greater than or equal to zero for the T03 validation test.
- The original input dataset was preserved.
- Missing values were not automatically replaced.
- Separate test copies were used for validation.
- No units were assumed where they were not documented.

7. Tools and Functions Used
**Software:** Microsoft Excel
**Excel functions:**
- ISNUMBER()
- COUNTBLANK()
- COUNTIF()

8. Final Outcome
The CSV dataset was successfully imported, cleaned and verified. All three validation cases passed.

The final deliverable is Clean_Workbook.xlsx, supported by the completed validation template and evidence screenshots.

**Project Status: Completed**

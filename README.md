# Netflix Data Cleaning and Preprocessing

## 1. Project Overview
This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset to improve data quality and prepare it for further analysis.

## 2. Objective
- Handle missing values.
- Identify and remove duplicate records.
- Standardize text values.
- Correct data types.
- Standardize column names.
- Prepare a clean dataset for analysis.

## 3. Dataset
- **Dataset:** Netflix Movies and TV Shows
- **Original Rows:** 8,809
- **Final Rows:** 8,808
- **Columns:** 12

## 4. Tools Used
- Microsoft Excel
- Power Query

## 5. Data Cleaning Operations

| Operation | Description |
|---|---|
| Missing Values | Replaced missing values in director, cast, country, rating, duration, type and title with `Not Available`. |
| Error Handling | Removed one malformed record that caused a date column error. |
| Duplicate Check | Checked all 12 columns for fully duplicated rows. |
| Text Standardization | Applied Trim and Clean operations to text columns. |
| Data Types | Verified column data types. |
| Column Names | Ensured lowercase column names with underscores where needed. |

## 6. Final Dataset
- **File:** `Netflix_Cleaned.xlsx`
- **Final Rows:** 8,808
- **Final Columns:** 12
- **Errors:** 0 in the checked columns.
- **Missing Values:** Handled in the columns checked.

## 7. Key Learning Outcomes
- Understanding data-quality issues.
- Handling missing values in Power Query.
- Identifying malformed records.
- Checking duplicate records.
- Standardizing text and column names.
- Preparing datasets for analysis.

## 8. Project Status
Completed.

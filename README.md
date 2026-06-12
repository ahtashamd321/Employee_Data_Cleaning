# Employee Data Cleaning Project (Excel & Power Query)

## 📌 Project Overview

This project focuses on cleaning and standardizing a messy employee dataset using **Microsoft Excel** and **Power Query**. The objective was to identify and resolve data quality issues, improve data consistency, and prepare the dataset for reliable analysis and reporting.

### Project Details

| Metric | Value |
|----------|----------|
| Source File | `Messy_Employee_Dataset.xlsx` |
| Output File | `Cleaned_Employee_Dataset.xlsx` |
| Records Before Cleaning | 51,000 |
| Records After Cleaning | 50,367 |
| Duplicate Records Removed | 633 |
| Total Columns | 12 |
| Tools Used | Microsoft Excel, Power Query |
| Data Quality Categories Addressed | 10 |

---

## 🛠 Tools Used

- Microsoft Excel
- Power Query

---

## 📂 Dataset Structure

The dataset contains the following employee-related fields:

| Column Name | Description |
|-------------|-------------|
| Employee_ID | Unique employee identifier |
| Name | Employee full name |
| Age | Employee age |
| Salary | Annual salary (USD) |
| Department | Employee department |
| City | Employee location |
| Gender | Gender classification |
| Experience_Years | Total work experience |
| Joining_Date | Date of joining |
| Performance_Score | Employee performance rating |
| Email | Employee email address |
| Phone | Employee phone number |

---

## 🚨 Data Quality Issues Identified

### 1. Missing Values
- 3,500 missing Age values
- 2,551 missing Salary values
- 2,504 missing Department values
- 2,497 missing Email values

### 2. Duplicate Records
- 633 duplicate Employee IDs detected

### 3. City Name Inconsistencies
- Mixed casing such as:
  - Chicago
  - CHICAGO

### 4. Department Name Issues
- Trailing spaces
- Incorrect casing
- Misspellings

Examples:
- sale → Sales
- Hr → HR
- markting → Marketing
- ITTT → IT
- financee → Finance

### 5. Invalid Age Values
- 237 negative age values detected

### 6. Joining Date Issues
- Mixed date formats
- Placeholder dates (`2035-01-01`)
- Future dates

### 7. Invalid Emails
- Blank email records
- "invalid_email" entries

### 8. Phone Number Formatting Issues
Various formats including:
- Dashes
- Dots
- Brackets
- Country codes
- Extensions

### 9. Salary Outliers
- 386 records with salaries above $500,000

### 10. Titles & Credentials in Names
Examples:
- Dr.
- Mr.
- Mrs.
- PhD
- MD
- DDS
- Jr.

---

## 🔄 Data Cleaning Process

### Step 1: Handle Missing Values

| Column | Action |
|----------|----------|
| Salary | Replaced with median value (75,526) |
| Age | Replaced with median value (41) |
| Department | Filled where possible, otherwise marked as "Unknown" |
| Email | Replaced with "Not Available" |

---

### Step 2: Remove Duplicate Records

- Removed duplicates based on `Employee_ID`
- Deleted 633 duplicate rows

---

### Step 3: Standardize City Names

Applied:

```powerquery
Text.Proper()
```

Examples:

- CHICAGO → Chicago
- PHOENIX → Phoenix
- HOUSTON → Houston

---

### Step 4: Standardize Department Names

Applied:

```powerquery
Text.Trim()
```

Corrected common typos and formatting issues.

---

### Step 5: Fix Negative Age Values

Examples:

- -42 → 42
- -57 → 57

All ages standardized within a valid range.

---

### Step 6: Standardize Joining Dates

Actions performed:

- Converted all dates to `YYYY-MM-DD`
- Replaced placeholder dates (`2035-01-01`) with median joining date
- Converted column to proper Date datatype

---

### Step 7: Fix Email Values

Replaced:

- Blank emails
- invalid_email

With:

```text
Not Available
```

---

### Step 8: Standardize Phone Numbers

Removed:

- Dashes
- Dots
- Brackets
- Country codes
- Extensions

Result:

- Digits-only phone number format

---

### Step 9: Review Salary Outliers

- Salaries above $500,000 were retained
- Records flagged for business review

---

### Step 10: Clean Employee Names

Removed:

**Prefixes**
- Dr.
- Mr.
- Mrs.
- Ms.

**Suffixes**
- MD
- DDS
- PhD
- DVM
- Jr.
- III

Result:
- Standardized employee names

---

## 📊 Before vs After Summary

| Issue | Before | After |
|---------|---------|---------|
| Missing Salary | 2,551 blanks | Replaced with median |
| Missing Age | 3,500 blanks | Replaced with median |
| Missing Department | 2,504 blanks | Filled / Unknown |
| Missing Email | 2,497 blanks | Not Available |
| Invalid Emails | 1,009 records | Fixed |
| Duplicate Records | 633 duplicate IDs | Removed |
| City Casing | Mixed formats | Standardized |
| Department Names | 18 inconsistent values | Standardized |
| Negative Ages | 237 records | Corrected |
| Date Formats | Mixed formats | Standardized |
| Placeholder Dates | 510 records | Replaced & Flagged |
| Phone Numbers | Multiple formats | Uniform format |
| Salary Outliers | 386 records | Flagged |
| Name Titles | 1,601 records | Removed |

---

## ⚠️ Items Flagged for Further Review

The following records require business validation:

- 510 placeholder joining dates
- 386 salary outliers
- 3,506 unavailable email records
- 1,912 short phone numbers
- 2,481 unknown department assignments

---

## 📈 Final Results

| Metric | Value |
|----------|----------|
| Issues Identified | 10 Categories |
| Issues Fully Resolved | 9 Categories |
| Review Items Flagged | 5 |
| Records Before Cleaning | 51,000 |
| Records After Cleaning | 50,367 |
| Duplicate Records Removed | 633 |

---

## 📸 Before & After

### Before
![Before Dataset](images/Before.png)

### After
![After Dataset](images/After.png)

---

## 🎯 Key Learnings

- Importance of data quality before analysis
- Practical use of Power Query for data transformation
- Handling missing values and duplicate records
- Standardizing categorical and date fields
- Identifying records that require business review instead of automatic correction

---

## 👤 Author

**Ahtasham Anjum**

Data Cleaning Project using Microsoft Excel & Power Query.
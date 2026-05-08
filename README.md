# Global Layoffs Data Cleaning in MySQL

## Project Links
- **Portfolio case study:** https://georgeoduk.github.io/data-cleaning.html
- **GitHub repository:** https://github.com/GeorgeOduk/global-layoffs-data-cleaning-mysql

## Project Overview

This project demonstrates a structured MySQL data cleaning workflow using a global layoffs dataset. The dataset contains company-level layoff records across different locations, industries, company stages and countries.

The aim of the project was to clean and prepare the raw dataset for future exploratory analysis and reporting by removing duplicates, standardising inconsistent values, converting date fields and handling missing or unusable records.

## Business Problem

Raw workforce and layoff datasets often contain data quality issues such as duplicate records, inconsistent industry labels, blank fields, date values stored as text and records with missing key metrics.

Before this type of data can be used for reliable analysis, it needs to be cleaned and standardised. This project focuses on preparing the data so that future analysis of layoff trends, industries, locations and funding stages can be carried out more accurately.

## Tools Used

- MySQL
- MySQL Workbench
- SQL
- CSV data source
- GitHub

## Dataset

The dataset used in this project is `layoffs.csv`.

It contains 2,361 rows and 9 columns, including:

- company
- location
- industry
- total_laid_off
- percentage_laid_off
- date
- stage
- country
- funds_raised_millions

## Data Cleaning Process

### 1. Created a Staging Table

A staging table was created to protect the original raw dataset. All cleaning steps were performed on a copy of the data.

### 2. Removed Duplicate Records

Duplicate rows were identified using `ROW_NUMBER()` and `PARTITION BY` across the key fields in the dataset. Records with a row number greater than 1 were removed.

### 3. Standardised Text Values

Company names were cleaned using `TRIM()` to remove unwanted spaces. Industry and country fields were also reviewed and standardised.

### 4. Standardised Industry Categories

Inconsistent industry labels were corrected. For example, industry values beginning with `Crypto` were standardised into a single `Crypto` category.

### 5. Standardised Country Names

Country values were cleaned by removing unwanted punctuation, such as trailing full stops from country names.

### 6. Converted Date Fields

The `date` column was converted from text into a proper MySQL `DATE` format using `STR_TO_DATE()`.

### 7. Handled Null and Blank Values

Blank industry values were converted to `NULL`. Missing industry values were then populated where possible by matching records from the same company.

### 8. Removed Unusable Records

Rows where both `total_laid_off` and `percentage_laid_off` were missing were removed, as they did not provide usable layoff quantity information.

### 9. Removed Temporary Columns

The temporary `row_num` column used for duplicate detection was dropped after cleaning was complete.

## Project Preview

### Raw Data Preview

![Raw Data Preview](images/raw_data_preview.png)

### Duplicate Detection

![Duplicate Check Preview](images/duplicate_check_preview.png)

### Cleaned Data Preview

![Cleaned Data Preview](images/cleaned_data_preview.png)

### MySQL Script Preview

![MySQL Script Preview](images/mysql_script_preview.png)

## Key SQL Skills Demonstrated

- MySQL data cleaning
- Staging table creation
- Duplicate detection
- Window functions
- `ROW_NUMBER()`
- `PARTITION BY`
- Text standardisation
- `TRIM()`
- Date conversion
- `STR_TO_DATE()`
- Null and blank value handling
- Self joins
- `UPDATE` statements
- `DELETE` statements
- `ALTER TABLE`
- Preparing raw data for analysis

## Project Files

| File/Folder | Description |
|---|---|
| `mysql/layoffs_data_cleaning_mysql.sql` | Main MySQL data cleaning script |
| `data/raw/layoffs.csv` | Raw layoffs dataset |
| `images/` | Screenshots of the raw data, duplicate checks, cleaned data and SQL script |
| `docs/data_cleaning_summary.md` | Written summary of the data cleaning process |

## Key Outcome

The final dataset is cleaner, more consistent and more suitable for future analysis. The project shows how MySQL can be used to transform raw data into a structured analytical dataset by applying practical data cleaning techniques.

This project demonstrates my ability to identify data quality issues, apply SQL-based cleaning logic and prepare raw data for more reliable analysis and reporting.

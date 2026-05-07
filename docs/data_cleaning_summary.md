# Data Cleaning Summary

## Project Objective

The objective of this project was to clean and prepare a global layoffs dataset using MySQL. The raw dataset contained duplicate records, inconsistent text values, blank fields, null values and date fields that needed to be converted into a proper date format.

The final output is a cleaner staging table that is more suitable for exploratory analysis and reporting.

## Dataset Structure

The dataset contains company-level layoff records with the following fields:

- company
- location
- industry
- total_laid_off
- percentage_laid_off
- date
- stage
- country
- funds_raised_millions

## Cleaning Steps Completed

### 1. Created a Staging Table

A staging table was created to preserve the original raw data and perform cleaning work safely on a copy of the dataset.

### 2. Removed Duplicate Records

Duplicate records were identified using `ROW_NUMBER()` with `PARTITION BY` across key fields including company, location, industry, layoff totals, date, stage, country and funds raised.

Rows with a row number greater than 1 were removed.

### 3. Standardised Company Names

Company names were cleaned using `TRIM()` to remove unwanted leading or trailing spaces.

### 4. Standardised Industry Values

Inconsistent industry values were reviewed and standardised. For example, industry values beginning with `Crypto` were grouped under a single `Crypto` category.

### 5. Standardised Country Values

Country names were cleaned by removing unwanted trailing punctuation, including the trailing full stop in `United States.`.

### 6. Converted Date Values

The date field was converted from text into a proper MySQL `DATE` format using `STR_TO_DATE()`.

### 7. Handled Blank and Null Values

Blank industry values were converted to `NULL`, and missing industry values were populated where possible by matching records from the same company.

### 8. Removed Unusable Records

Rows where both `total_laid_off` and `percentage_laid_off` were missing were removed because they did not provide useful layoff quantity information.

### 9. Removed Temporary Columns

The temporary `row_num` column used for duplicate detection was dropped after the duplicate removal process was complete.

## MySQL Skills Demonstrated

- Data cleaning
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
- Updating records
- Deleting invalid rows
- Preparing raw data for analysis
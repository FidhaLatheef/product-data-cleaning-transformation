# Product Data Cleaning and Transformation

## Project Overview

This project focuses on cleaning and transforming a product dataset using Microsoft Excel. It demonstrates essential data preparation techniques to improve data quality, consistency, and usability.

The project involves identifying and removing duplicate records, handling missing values, correcting inconsistent text entries, and creating new columns through text extraction.

The objective is to prepare a structured and reliable dataset for further data analysis.

## Business Problem

A retail business maintains product information containing duplicate records, missing values, and inconsistent entries.

Before performing meaningful analysis, the dataset needs to be cleaned and transformed to improve its accuracy and consistency.

This project demonstrates how Excel can be used to prepare raw product data for further analysis.

## Project Objectives

- Identify and remove duplicate records.
- Identify and handle missing values.
- Replace missing numerical values using the mean.
- Correct inconsistent product names and category entries.
- Extract manufacturing date and country code information from Product IDs.
- Combine product brand information into a single column.
- Improve data presentation using Excel formatting features.

## Tools & Technologies

- Microsoft Excel
- CSV (Comma-Separated Values)
- GitHub
- Markdown

## Dataset Description

The project uses a product dataset provided as an Excel file.

The dataset contains product-related information, including Product ID, Product Name, Brand Name, Price, Quantity, and Category.

The original dataset is preserved separately from the completed Excel workbook to maintain a clear distinction between raw data and processed data.

## Data Cleaning Performed

The following cleaning operations were performed:

### 1. Duplicate Removal
- Identified 3 duplicate records.
- Removed the duplicate records.
- Final dataset contains 31 records.

### 2. Missing Value Handling
- Identified 3 missing values in the Price column.
- Calculated the mean using the 28 available price values.
- Replaced the missing prices with the calculated mean of $297.86.

### 3. Missing Category Handling

Filled 4 missing category values based on the corresponding product information:

- Backpack – Accessories
- Sneakers – Fashion
- Coffee Maker – Kitchen
- Fitness Tracker – Electronics

### 4. Text Correction
- Corrected product names containing lowercase inconsistencies.
- Corrected the category entry "Electroni" to "Electronics".

## Data Transformation Performed

### 1. Manufacturing Date Extraction

Used the LEFT function to extract manufacturing date information from the Product ID.

Formula:

`=LEFT(A2,6)`

### 2. Country Code Extraction

Used the RIGHT function to extract the country code from the Product ID.

Formula:

`=RIGHT(A2,2)`

### 3. Product Brand Combination

Combined Product Name and Brand Name into a single column.

Examples:

- Laptop-Dell
- Sneakers-Nike
- Coffee Maker-Keurig

## Key Results

| Metric | Result |
|---|---:|
| Original Records | 34 |
| Duplicate Records Removed | 3 |
| Final Records | 31 |
| Missing Price Values Handled | 3 |
| Missing Category Values Handled | 4 |
| Mean Price Used for Imputation | $297.86 |

## Excel Formatting

Additional formatting features were applied to improve data presentation:

- Data bars for product prices.
- Conditional formatting to highlight Electronics category entries.

## Project Structure

```text
product-data-cleaning-transformation/
│
├── data/
│   ├── .gitkeep
│   └── raw/
│       └── Excel Assignment 2 - Data Cleaning and Transformation.xlsx
│
├── excel/
│   └── product-data-cleaning-transformation.xlsx
│
└── README.md
```

## Scope of Analysis

This project focuses on fundamental data cleaning and transformation techniques using Microsoft Excel.

The scope includes duplicate removal, missing value handling, text correction, data extraction, and column transformation.

Advanced statistical analysis, data visualization, and business intelligence reporting are not included in the current scope.

## Learning Outcomes

Through this project, I practised:

- Identifying data quality issues.
- Removing duplicate records.
- Handling missing numerical and categorical values.
- Correcting inconsistent text entries.
- Applying Excel text functions.
- Transforming existing columns into useful information.
- Organizing raw and processed datasets.
- Documenting and publishing a data analytics project using GitHub.

---

**Project Category:** Beginner Data Analytics Project  
**Assignment:** Entri Assignment 2 – Data Cleaning and Transformation  
**Primary Tool:** Microsoft Excel  
**Status:** Completed

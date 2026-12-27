# 🌍 World Layoffs Data Cleaning | MySQL

A hands-on SQL project focused on cleaning and transforming a real-world layoffs dataset using **MySQL**.

The goal of this project was to take raw, inconsistent data and transform it into a structured, reliable dataset that can be used for further analysis and visualization.

## 📌 Project Overview

This project uses a global layoffs dataset containing information about companies, industries, locations, layoffs, funding, and dates.

I performed data cleaning operations using MySQL to improve data consistency, handle missing values, identify duplicates, and prepare the dataset for Exploratory Data Analysis (EDA).

## 🛠️ Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **Dataset:** [World Layoffs Dataset – Kaggle](https://www.kaggle.com/datasets/swaptr/layoffs-2022)

## 🧹 Data Cleaning Process

The project follows four major data-cleaning stages:

### 1. Removing Duplicates
- Identified potential duplicate records using `ROW_NUMBER()`.
- Used `PARTITION BY` to identify repeated entries.
- Manually inspected suspicious records before deletion.
- Created staging tables to preserve the original raw dataset.

### 2. Standardizing Data
- Converted blank industry values into NULL.
- Populated missing industry values using self-joins where possible.
- Standardized inconsistent industry names (e.g., Crypto Currency and CryptoCurrency → Crypto).
- Removed trailing periods from country names.
- Converted date strings into proper DATE format using `STR_TO_DATE()`.

### 3. Handling NULL Values
- Investigated missing values in `total_laid_off`, `percentage_laid_off`, and `funds_raised_millions`.
- Retained NULL values where information was genuinely unavailable rather than introducing inaccurate data.

### 4. Removing Unnecessary Data
- Identified records where both `total_laid_off` and `percentage_laid_off` were NULL.
- Removed records that could not provide meaningful layoffs information.
- Dropped the temporary `row_num` column after duplicate removal.

## 📂 Project Structure

```text
World-Layoffs-Data-Cleaning/
│
├── layoffs Data Cleaning.sql
└── README.md
```

## 📚 SQL Concepts Practiced

- SELECT & DISTINCT
- WHERE & LIKE
- ORDER BY
- GROUPING using PARTITION BY
- Window Functions (`ROW_NUMBER`)
- Common Table Expressions (CTEs)
- UPDATE & DELETE
- ALTER TABLE
- CREATE TABLE & INSERT INTO
- JOIN (Self Join)
- NULL handling
- STR_TO_DATE()
- Data Type Conversion

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- Working with real-world, messy datasets.
- Understanding the importance of preserving raw data.
- Identifying duplicates without accidentally deleting legitimate records.
- Handling missing and inconsistent values.
- Using SQL window functions and joins for data cleaning.
- Preparing datasets for downstream analysis.

## 🚀 What's Next?

The next step is to perform **Exploratory Data Analysis (EDA)** on the cleaned dataset to uncover patterns, trends, and insights about global layoffs.

---

**Author:** Pranjal Awasthi

*My journey into Data Analytics and Data Science — one project at a time.*

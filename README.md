# NYC Housing Data Cleaner

A Python-based data cleaning and preprocessing tool built to prepare a real-world NYC housing dataset for analysis and machine learning.

## 📌 Overview

This project processes a raw housing dataset by identifying and fixing common data quality issues such as missing values, duplicates, inconsistent columns, and unscaled features.

The workflow is automated using reusable Python functions, making it easy to apply the same cleaning pipeline to new datasets.

---

## 🚀 Features

- Loads and inspects a CSV dataset
- Detects and handles missing values
- Removes duplicate records
- Cleans and standardizes column names
- Resolves redundant columns (e.g., borough fields)
- Validates data integrity (e.g., negative values)
- Scales numeric features using scikit-learn
- Saves a cleaned dataset for further use
- Automates the entire workflow with functions

---

## 🛠️ Technologies Used

- Python
- pandas
- NumPy
- scikit-learn
- missingno

---

## ⚙️ How It Works

1. Load dataset
2. Inspect structure and data types
3. Identify missing values and duplicates
4. Clean and standardize data
5. Handle missing values
6. Validate numeric fields
7. Scale selected features
8. Save cleaned dataset

---

## ▶️ How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

python data_cleaner.py

---

## Output

nyc_housing_cleaned.csv → cleaned dataset ready for analysis or ML

---

## Future Improvements

-Add support for multiple file formats (CSV, Excel)
-Add command-line arguments for custom file paths
-Add logging system for tracking changes
-Add visualization dashboard for data quality

---

## What I Learned

-Handling real-world messy datasets
-Building reusable data pipelines
-Automating data cleaning workflows
-Preparing data for machine learning

---

## Dataset

This project uses a NYC housing dataset. Due to file size and licensing,
the dataset is not included in this repository.

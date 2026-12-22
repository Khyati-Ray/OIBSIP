# Titanic Dataset – Data Cleaning and Preprocessing

## OASIS INFOBYTE Internship Project

**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 3 – Cleaning Data

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python, Pandas, and NumPy.
The main objective is to identify data quality issues and transform the dataset into a clean, analysis-ready format.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset Information
- Original Dataset: 418 rows and 12 columns
- Cleaned Dataset: 418 rows and 11 columns

## Data Cleaning Process

1. **Data Inspection:** Checked dataset structure, missing values, data types, and duplicate records.
2. **Missing Value Treatment:** Filled missing values in Age and Fare columns using median imputation.
3. **Column Removal:** Removed Cabin because approximately 78.23% of its values were missing.
4. **Duplicate Check:** Checked duplicate records. No duplicate rows were found.
5. **Categorical Data Analysis:** Checked Sex and Embarked columns for inconsistent values.
6. **Outlier Detection:** Used the IQR method to identify potential outliers in Age and Fare. The identified observations were retained.
7. **Data Type Handling:** Reviewed and adjusted data types where needed.

## Project Files
- `Data_Cleaning_Titanic.ipynb` – Jupyter Notebook containing the cleaning process.
- `Raw_Data_Data_cleaning.csv` – Original dataset.
- `cleaned_titanic.csv` – Cleaned dataset.

## Conclusion
The project demonstrates data cleaning techniques such as missing value treatment, duplicate checking, categorical data inspection, 
and outlier detection. The cleaned dataset is prepared for further analysis.

## Acknowledgement
Completed as part of the OASIS INFOBYTE Data Analytics Internship.

## Author
[Khyati Ray]


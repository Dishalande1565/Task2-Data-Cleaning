# Task 2: Data Cleaning & Missing Value Handling
## Data Analytics Internship

## Objective
To clean the Titanic dataset by handling missing values,
treating outliers and preparing data for analysis.

## Dataset Used
- Titanic Dataset (891 rows × 12 columns)

## Tools Used
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (SimpleImputer)

## Files
- Task2_Titanic_Cleaning.ipynb → Main notebook
- Titanic_Cleaned.csv → Final cleaned dataset

## Steps Performed
1. Identified missing values using isnull().sum()
2. Visualized missing data using heatmap
3. Dropped Cabin column (77% missing)
4. Filled Age with Median value
5. Filled Embarked with Mode value
6. Used SimpleImputer for automated handling
7. Treated outliers using IQR method
8. Saved cleaned dataset as CSV

## Key Findings
- Age: 177 missing values → filled with median
- Cabin: 687 missing values → dropped column
- Embarked: 2 missing values → filled with mode
- Dataset cleaned successfully ✅

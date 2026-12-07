VIRTUALWORKS DATA ANALYTICS INTERNSHIP – TASK 1
Data Cleaning & Structural Validation

FILES
1. retail_orders_raw.csv – original supplied dataset (unchanged values)
2. retail_orders_clean.csv – cleaned dataset
3. cleaning_workbook_completed.xlsx – data dictionary, cleaning log, validation checklist, raw data and clean data tabs
4. cleaning_starter_completed.ipynb – reproducible Python cleaning and validation notebook

RESULT
Raw rows: 1,251
Clean rows: 1,193
Removed: 37 exact duplicate rows, 3 later records with already-used order IDs, and 18 rows with impossible quantities.

IMPORTANT CLEANING DECISIONS
- For conflicting repeated order IDs, the first source occurrence was retained.
- Missing unit prices were imputed using the median price for the same product.
- Blank city and payment method values were labeled Unknown.
- Blank discounts were retained as missing because the source dictionary says blank means not recorded.
- Invalid ratings (0 and 6) were set to blank.
- Blank state values were retained rather than guessed.
- Slash-formatted dates were interpreted as day/month/year, as directed by the data dictionary.

Place the raw CSV in the same folder as the notebook before running it.

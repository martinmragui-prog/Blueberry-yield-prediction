# Blueberry Yield Prediction

This project predicts blueberry yield from pollination, weather, and fruit-development data. The notebook covers data inspection and cleaning, exploratory data analysis, feature engineering, regression model comparison, validation, and final predictions.

## Files

- `Blueberry_Yield_Prediction_Final.ipynb` — the end-to-end analysis and modeling notebook.
- `Blueberry cleaned Data.xlsx` — the source workbook used by the notebook. It contains training and test data, along with data inspection, duplicate-check, variable-analysis, and prepared-data sheets.
- `Blueberry_Yield_Predictions.csv` — the generated prediction file, with `id` and `yield` columns.

The workbook's training sheet has 15,289 data rows and includes the `yield` target. The test sheet has 10,194 data rows and is used to generate predictions. Both contain pollination, weather, and fruit-development features; the test sheet does not contain `yield`.

The notebook loads the included workbook from the repository root. If you move the workbook, update the `file_path` value in the notebook's **Load the data** section.

## Run the notebook

Install the required packages in your Python environment:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
```

From the repository root, start Jupyter, open `Blueberry_Yield_Prediction_Final.ipynb`, and run the cells in order. The final cell writes `Blueberry_Yield_Predictions.csv` to the notebook's working directory.

## Modeling

The notebook compares Linear, Ridge, Lasso, and Polynomial Ridge regression using five-fold cross-validation and a held-out validation split. Lasso is selected based on the notebook's cross-validation results; its score is very close to Ridge and Linear Regression.

# Blueberry Yield Prediction

This project predicts blueberry yield from pollination, weather, and fruit-development data. The notebook covers data inspection and cleaning, exploratory data analysis, feature engineering, regression model comparison, validation, and final predictions.

## Files

- `Blueberry_Yield_Prediction_Final.ipynb` — the end-to-end analysis and modeling notebook.
- `Blueberry_Yield_Predictions.csv` — the generated prediction file, with `id` and `yield` columns.

## Data requirements

The notebook loads an Excel workbook with `train` and `test` sheets. That source workbook is not included in this repository. Update the `file_path` value in the notebook's **Load the data** section to point to your workbook before running it.

The training sheet must include a `yield` target column; the test sheet is used to generate predictions. Both sheets should include the input features expected by the notebook.

## Run the notebook

Install the required packages in your Python environment:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
```

Start Jupyter, open `Blueberry_Yield_Prediction_Final.ipynb`, update the workbook path, and run the cells in order. The final cell writes `Blueberry_Yield_Predictions.csv` to the notebook's working directory.

## Modeling

The notebook compares Linear, Ridge, Lasso, and Polynomial Ridge regression using five-fold cross-validation and a held-out validation split. Lasso is selected based on the notebook's cross-validation results; its score is very close to Ridge and Linear Regression.

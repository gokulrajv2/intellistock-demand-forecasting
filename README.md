# IntelliStock – Retail Analytics & Demand Forecasting

An educational data-science project built around the Online Retail II transaction dataset. The notebook prepares retail data for analysis and explores a machine-learning workflow using Python.

## Current notebook workflow

- Installs and imports Pandas, NumPy, Matplotlib, Seaborn, LightGBM, Scikit-learn, OpenPyXL and Joblib.
- Accepts a ZIP upload and extracts an Excel workbook.
- Reads the available yearly worksheets and combines them into one DataFrame.
- Inspects the transaction records and prepares the data for further analysis.

## Dataset

The notebook expects an Online Retail II Excel workbook, commonly distributed as a ZIP archive. Upload the dataset when prompted in Google Colab.

The transaction data contains fields such as invoice, stock code, product description, quantity, invoice date, price, customer ID and country.

## Technology

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- LightGBM and Scikit-learn
- OpenPyXL and Joblib
- Google Colab

## Run

1. Open `IntelliStock_AI_Step_by_Step (1).ipynb` in Google Colab.
2. Run the setup and import cells.
3. Upload the Online Retail II ZIP file when prompted.
4. Run the remaining notebook cells in order.

## Recommended next steps

- Clean returns, cancellations, missing customer IDs and invalid quantities.
- Aggregate transactions into daily or weekly product-level demand.
- Create time-based train/validation/test splits.
- Build a baseline forecast and compare it with LightGBM.
- Evaluate with MAE, RMSE and a clearly explained business metric.
- Add plots, model results and reproducible instructions.

**Project status:** The inspected notebook establishes data loading and preparation. A completed forecasting model and its performance results should be added before presenting this as a finished demand-forecasting system.

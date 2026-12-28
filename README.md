# Electricity Consumption Analysis

This document provides an overview and analysis of the electricity consumption data processing and prediction workflow, as implemented in the provided Jupyter notebooks (`data.ipynb`, `preprocessing.ipynb`, and `processing.ipynb`). The goal is to process historical electricity consumption data, perform feature engineering, and build a predictive model for daily consumption in Turkey.

## 1. Data Collection (`data.ipynb`)

### Overview
The `data.ipynb` notebook retrieves electricity consumption data from the EPIAS Transparency Platform for the years 2016 to 2024. The data is downloaded as CSV files for each year and then combined into a single dataset.

### Key Steps
- **Authentication**: Obtains a Ticket Granting Ticket (TGT) for API access using provided credentials.
- **Data Download**: Fetches real-time consumption data for each year (from January 1 to December 31) using the EPIAS API and saves it as temporary CSV files (`temp_<year>.csv`).
- **Data Consolidation**: Combines all yearly CSV files into a single file (`bileşik_tüketim.csv`) using pandas' `pd.concat`.

### Notes
- Set the `EPIAS_USERNAME` and `EPIAS_PASSWORD` environment variables in the environment that launches Jupyter before running `data.ipynb`. Missing or empty values stop execution before any API request. Never enter real credentials into notebook cells or commit them. For example, in Bash, enter the values interactively and then start Jupyter from the same terminal:

  ```bash
  read -r -p "EPİAŞ username: " EPIAS_USERNAME
  read -rs -p "EPİAŞ password: " EPIAS_PASSWORD; printf '\n'
  export EPIAS_USERNAME EPIAS_PASSWORD
  jupyter notebook
  ```

- HTTP errors report the status code, not the raw response body.
- The API requests are made for each year sequentially, and the resulting CSV files are merged into a single dataset for further processing.

## 2. Data Preprocessing (`preprocessing.ipynb`)

### Overview
The `preprocessing.ipynb` notebook processes the raw data from `bileşik_tüketim.csv` to prepare it for modeling. It includes data cleaning, feature engineering, and saving the processed data to a new CSV file.

### Key Steps
- **Data Loading and Cleaning**:
  - Loads the CSV file with `;` as the delimiter and `utf-8` encoding.
  - Renames columns to English (`Tarih` → `Date`, `Tüketim Miktarı (MWh)` → `consumption_mwh`).
  - Converts the `Date` column to datetime format (`%d.%m.%Y`).
  - Cleans the `consumption_mwh` column by removing dots, replacing commas with dots, and converting to numeric values.
- **Aggregation**: Groups the data by date to compute daily total consumption.
- **Feature Engineering**:
  - Adds `day_of_week`, `is_weekend` (binary: 1 for Saturday/Sunday), `month`, and `day_of_year` based on the `Date` column.
  - Incorporates Turkey's national holidays using the `holidays` library for the years in the dataset.
  - Creates lag features (`lag_1`, `lag_7`) and a 7-day rolling mean (`rolling_mean_7`).
- **Data Cleaning**: Drops rows with NaN values resulting from lag and rolling features.
- **Output**: Saves the processed data to `pre_data.csv` with `;` as the delimiter.

### Notes
- A `FutureWarning` is raised due to deprecated behavior in `pandas.isin` for datetime comparisons. To resolve this, explicitly cast the `Date` column to the appropriate dtype before the `isin` check.
- The processed dataset includes temporal features and holidays, making it suitable for time-series modeling.

## 3. Data Processing and Modeling (`processing.ipynb`)

### Overview
The `processing.ipynb` notebook extends the preprocessing steps and builds a linear regression model to predict daily electricity consumption for 2024. It also evaluates the model and visualizes the results.

### Key Steps
- **Preprocessing**: Repeats the preprocessing steps from `preprocessing.ipynb` (data cleaning, aggregation, and feature engineering).
- **Train-Test Split**:
  - Training data: All data before 2024.
  - Test data: Data from 2024.
- **Model Training**:
  - Uses `LinearRegression` from `sklearn` with features: `day_of_week`, `is_weekend`, `month`, `day_of_year`, `is_holiday`, `lag_1`, `lag_7`, `rolling_mean_7`.
  - Target variable: `consumption_mwh`.
- **Evaluation**:
  - Computes Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE) for the test set.
  - Outputs: MAE ≈ 27,637.78 MWh, RMSE ≈ 48,472.10 MWh.
- **Visualization**:
  - Plots actual vs. predicted consumption for 2024 using `matplotlib`.
  - Includes MAE and RMSE in the plot title.

### Notes
- The preprocessing steps are duplicated from `preprocessing.ipynb`, which could be refactored into a shared module to avoid redundancy.
- The linear regression model provides a baseline, but the high MAE and RMSE suggest potential for improvement with more complex models (e.g., time-series models like ARIMA or machine learning models like XGBoost).
- The visualization helps identify discrepancies between actual and predicted values, which could guide further feature engineering or model tuning.


## 4. Conclusion
The provided notebooks implement a complete pipeline for downloading, preprocessing, and modeling electricity consumption data. The linear regression model serves as a baseline, but there is significant potential for improvement through advanced modeling techniques and additional features. Addressing the noted warnings and optimizing the codebase will enhance reliability and maintainability.
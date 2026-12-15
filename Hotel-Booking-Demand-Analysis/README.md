# Hotel Booking Demand Analysis and Predictive Modeling

An exploratory data analysis and predictive modeling project using hotel booking records. The notebook examines booking patterns, cancellations, room prices, length of stay, and several prediction tasks using Python and scikit-learn.

## Project contents

- `Project.ipynb` — data cleaning, exploratory analysis, diagnostic analysis, predictive modeling, and prescriptive recommendations.
- `data/hotel_data_part1.csv` and `data/hotel_data_part2.csv` — the two input CSV files supplied with the project.
- `docs/Project_Report_FA.docx` — an anonymized Persian-language project report.
- `requirements.txt` — Python dependencies.

The cleaned dataset is generated as `data/hotel_data_cleaned.csv` when the notebook is run; it is not duplicated in the repository.

## How to run

1. Install Python and Git (if needed).
2. From the repository root, install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Project.ipynb` and run the cells from top to bottom.

Keep the `data` folder next to the notebook. The notebook uses relative paths and writes the cleaned CSV into that folder.

## Methods

- Data cleaning and missing-value handling
- Exploratory data analysis and visualizations
- Descriptive, diagnostic, and prescriptive analytics
- One-hot encoding and standard scaling
- Linear Regression and Random Forest Regression
- Evaluation using Mean Absolute Error (MAE) and R-squared (R²)

## Recorded predictive results

The values below are the outputs saved in the submitted notebook. They have not been independently re-estimated for this public copy.

| Task | Model | MAE | R² |
|---|---|---:|---:|
| Average Daily Rate (ADR) | Linear Regression | 23.00 | 0.618 |
| Average Daily Rate (ADR) | Random Forest | 15.03 | 0.805 |
| Expected revenue per booking | Random Forest | 63.99 | 0.897 |
| Monthly booking count | Linear Regression with trend and month indicators | Not reported | 0.867* |
| Length of stay | Random Forest | 1.37 | 0.395 |

`*` The monthly booking model's R² is calculated on the same time series used for fitting (in-sample), not on a held-out future period. It should not be interpreted as validated future forecasting accuracy.

## Important limitations

- The expected-revenue target is constructed as `ADR × total nights`, while the input features include the weekend and weekday night counts. The reported score is therefore influenced by information used to construct the target and should not be interpreted as evidence of a fully independent revenue forecast.
- Some data-cleaning and outlier-treatment steps are performed before the train/test split. This can introduce information leakage into the evaluation; the reported test metrics should be treated as exploratory results rather than definitive generalization estimates.
- The length-of-stay model has modest predictive performance (R² ≈ 0.395).
- The notebook's analysis and the supplied report are based on the submitted course dataset and its cleaning choices; they are not a production hotel revenue-management system.

## Dataset attribution

The dataset is based on the hotel booking demand data described in:

Nuno Antonio, Ana de Almeida, and Luis Nunes (2019). “Hotel booking demand datasets.” *Data in Brief*, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

The source article identifies the data as open access under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Please retain this attribution when redistributing the dataset. The published article describes 119,390 records; the two supplied CSV files in this project contain 119,490 rows before cleaning. This difference is preserved as received and has not been reconciled here.

## Code license

No open-source license is currently granted for the project code. Public visibility on GitHub does not by itself grant permission to reuse or redistribute the code. Confirm any applicable course or university rules before publishing.

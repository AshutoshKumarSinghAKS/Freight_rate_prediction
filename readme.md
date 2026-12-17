# Freight Rate Prediction Using Machine Learning

## 1. Project Overview

This project develops a machine learning regression system to predict freight transportation rates based on shipment characteristics, geographical information, equipment type, weight, and market-related signals.

The objective is to estimate freight rates accurately and analyze how different shipment and market features influence pricing.

## 2. Dataset

The project uses historical freight shipment data containing:

- 48,000 labeled records from January–October 2025.
- 12,000 unlabeled records for November–December 2025 prediction.
- A separate December 2025 dataset containing 31 daily records for a specified freight lane.

**Target variable:** `posted_rate`

## 3. Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- CatBoost
- Random Forest
- XGBoost
- Jupyter Notebook

## 4. Data Preprocessing and Feature Engineering

The following preprocessing and feature engineering steps were performed:

- Examined missing values and duplicate records.
- Analyzed the target variable distribution.
- Extracted month, day, day of week, day of year, and weekend indicators.
- Calculated geographical distance using the Haversine formula.
- Created route features by combining pickup and delivery locations.
- Prepared categorical variables for model training.

## 5. Model Development

Three regression algorithms were evaluated:

1. CatBoost Regressor
2. Random Forest Regressor
3. XGBoost Regressor

A chronological validation strategy was used:

- Training period: January–August 2025.
- Holdout period: September–October 2025.

The validation period was kept separate from the training period to evaluate performance on later observations.

## 6. Model Evaluation

Models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² score.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| CatBoost | $112.59 | $632.71 | 0.8281 |
| Random Forest | $179.37 | $666.05 | 0.8095 |
| XGBoost | $200.77 | $673.36 | 0.8053 |

CatBoost achieved the best performance across all three reported metrics and was selected as the final model.

## 7. Final Predictions

The selected model was retrained using all 48,000 labeled records.

It was then used to generate:

- 12,000 freight rate predictions for the November–December validation dataset.
- 31 daily freight rate estimates for December 2025.

The December predictions were visualized to examine the estimated daily rate pattern for the specified route.

## 8. Limitations

- Prediction performance is weaker for a small number of high-value shipments.
- The December dataset does not contain daily market index or quote signal values. Historical median values were used for these features.
- December estimates should therefore be interpreted as model-based estimates rather than confirmed market prices.
- Model performance may change when applied to future freight markets with different conditions.

## 9. Project Structure

```text
spotter-freight-rate/
├── data/
├── notebooks/
│   └── freight_rate_prediction.ipynb
├── models/
│   └── catboost_freight_rate.cbm
├── outputs/
│   ├── validation_predictions.csv
│   ├── december_predictions.csv
│   └── model_comparison.csv
├── reports/
│   └── december_prediction_chart.png
├── requirements.txt
└── README.md
```

## 10. How to Run

1. Clone the repository.
2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Place the permitted dataset files in the `data/` directory.
4. Open the notebook:

```bash
jupyter notebook notebooks/freight_rate_prediction.ipynb
```

5. Run the notebook cells sequentially.

## 11. Conclusion

The project demonstrates an end-to-end freight rate prediction workflow, including data exploration, feature engineering, chronological model validation, algorithm comparison, error analysis, and final prediction generation.

CatBoost was selected based on its superior holdout performance among the three evaluated algorithms.
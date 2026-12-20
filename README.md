# Aircraft Engine Predictive Maintenance

## Project Overview

This project uses machine learning to predict the Remaining Useful Life (RUL) of aircraft engines using NASA's C-MAPSS FD001 turbofan engine degradation dataset.

The objective is to estimate how many operational cycles an engine has remaining before failure, supporting predictive maintenance analysis.

## Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab
- Power BI

## Project Workflow

1. Data loading and exploration
2. Data quality checks
3. Exploratory Data Analysis (EDA)
4. Sensor analysis and correlation analysis
5. Feature engineering and RUL calculation
6. Model training using Random Forest and Gradient Boosting
7. Model evaluation
8. Feature importance analysis
9. Power BI dashboard development

## Machine Learning Models

Two regression models were trained and compared:

- Random Forest Regressor
- Gradient Boosting Regressor

Random Forest was selected as the primary model based on its lower Mean Absolute Error (MAE).

## Model Performance

Evaluation on the official FD001 test set:

| Metric   | Result |
| -------- | -----: |
| MAE      |  12.23 |
| RMSE     |  16.65 |
| R² Score |  0.827 |

The test targets were capped at 125 cycles, consistent with the training target preparation.

## Key Findings

- Sensor 11 and operational cycle were the two most influential features in the Random Forest model.
- Sensor 11 contributed approximately 51.77% of the model's feature importance.
- The model achieved an R² score of 0.827 on the capped test targets.

## Power BI Dashboard

The dashboard presents:

- Total engines analysed
- Average prediction error
- Test RMSE
- Test R² score
- Actual vs. predicted RUL by engine
- Top 10 influential features
- Prediction error analysis

## Limitations

- The project uses simulated NASA benchmark data, not real airline operational records.
- FD001 represents one operating condition and one fault mode.
- RUL targets are capped at 125 cycles.
- Predictions contain errors and should not be treated as guaranteed failure dates.
- Feature importance indicates model reliance, not physical causation.

## Dataset

NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset:

[https://www.nasa.gov/content/prognostics-center-of-excellence-data-set-repository/](https://www.nasa.gov/content/prognostics-center-of-excellence-data-set-repository/)

## Project Structure

```text
Aircraft-Engine-Predictive-Maintenance/
├── Aircraft_Engine_Predictive_Maintenance.ipynb
├── Aircraft_Engine_Predictive_Maintenance.pbix
├── engine_predictions.csv
├── feature_importance.csv
├── README.md
└── images/
    └── dashboard.png
```

##

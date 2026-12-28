# Wind Power Forecasting Application

Forecasting wind turbine power output with machine learning and deep learning, served through a Streamlit web app for real-time prediction.

## Results

| Model | R² |
| --- | --- |
| Linear Regression / XGBoost (tuned, cross-validated) | **0.9667** |
| LSTM (best deep learning model) | **0.92** |

## Overview

The application predicts wind power (LV ActivePower, kW) from wind speed, wind direction, the theoretical power curve, hour, month, and lag features from previous hours. It combines classical ML models, neural networks, and time-series feature engineering, with a Streamlit interface for interactive prediction.

## Features

- **Machine learning:** Linear Regression, XGBoost, and ensemble methods with hyperparameter tuning and cross-validation
- **Deep learning:** single and multi hidden-layer networks and LSTM networks for temporal dependencies
- **Feature engineering:** hourly aggregation, lag features (Lag_1, Lag_2), month/hour extraction, scaling, missing-value and outlier handling
- **Web app:** Streamlit interface with model selection and real-time forecasts

## Technology Stack

- **Language:** Python
- **ML:** scikit-learn, XGBoost
- **Deep learning:** TensorFlow / Keras
- **Web framework:** Streamlit
- **Data:** Pandas, NumPy, Matplotlib, Seaborn

## Dataset

`WIND.csv` — 50,530 rows of 2018 wind turbine data at 10-minute intervals:

| Column | Meaning |
| --- | --- |
| `Date/Time` | Timestamp |
| `LV ActivePower (kW)` | Actual power generated (target) |
| `Wind Speed (m/s)` | Wind speed at hub height |
| `Theoretical_Power_Curve (KWh)` | Theoretical power from the turbine power curve |
| `Wind Direction (°)` | Wind direction in degrees |

The app aggregates the data to hourly averages and engineers lag features before training.

## Repository Structure

```text
app.py                     Streamlit application (training + prediction UI)
WIND.csv                   Turbine dataset (50,530 rows, 2018)
best_lstm_model_0.92.h5    Trained LSTM model (R² 0.92)
requirements.txt           Python dependencies
```

## How to Run

```bash
git clone https://github.com/manemsai/wind-power-prediction.git
cd wind-power-prediction
pip install -r requirements.txt
streamlit run app.py
```

Then open the URL shown in your terminal (usually http://localhost:8501).

## Skills Highlighted

Machine Learning (Linear Regression, XGBoost, Ensembles) · Deep Learning (Neural Networks, LSTM) · Time Series Analysis · Feature Engineering · Streamlit App Development

## License

MIT — see [LICENSE](LICENSE).

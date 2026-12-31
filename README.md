# Wind Power Prediction

I built this to predict how much power a wind turbine will generate, using weather data like wind speed and direction. There's a Streamlit app where you can enter the values and get a prediction.

## Results

| Model | R² |
| --- | --- |
| XGBoost | **0.9667** |
| LSTM | **0.92** |

I tried linear regression, XGBoost, a few neural networks, and an LSTM. XGBoost did the best, so that's the main model. The LSTM is also in the app if you want to compare.

## What I did

- Cleaned the data and converted it from 10-minute readings to hourly averages
- Added lag features (previous hour's power), hour, and month
- Scaled the features and split the data by time, 80% train and 20% test
- Tuned XGBoost with cross-validation
- Trained an LSTM for the time-series side and saved it as `best_lstm_model_0.92.h5`
- Built the Streamlit app around both models

## Data

`WIND.csv` has 50,530 rows of turbine data from 2018, recorded every 10 minutes.

| Column | What it is |
| --- | --- |
| `Date/Time` | Timestamp |
| `LV ActivePower (kW)` | Actual power generated. This is what we predict |
| `Wind Speed (m/s)` | Wind speed |
| `Theoretical_Power_Curve (KWh)` | Expected power from the turbine's power curve |
| `Wind Direction (°)` | Wind direction |

## Files

```text
app.py                     Streamlit app
WIND.csv                   Dataset
best_lstm_model_0.92.h5    Trained LSTM model
requirements.txt           Dependencies
```

## How to run

```bash
git clone https://github.com/manemsai/wind-power-prediction.git
cd wind-power-prediction
pip install -r requirements.txt
streamlit run app.py
```

Open the link it shows in the terminal, usually http://localhost:8501.

## Tools used

Python, Pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, Streamlit, Matplotlib, Seaborn

## License

MIT. See [LICENSE](LICENSE).

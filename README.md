# How Far Back Should a Forecaster Look?
Look-back length in day-ahead electricity load forecasting. Minjun Kwon, Sujin Jung (UNIST).

- Page: https://backintime-unist.github.io
- Notebook (with outputs): `Code/Lookback_Forecast_Submit.ipynb`, HTML view: `notebook.html`
- Poster: `poster.pdf`
- Data: `electricity_hourly_dataset/` (Monash/UCI electricity, 321 customers, hourly, 2012-2014)

## Run
Python 3.10+, install PyTorch for your CUDA version first, then `pip install -r requirements.txt`.
Open `Code/Lookback_Forecast_Submit.ipynb` and Run All. Trained results are cached in `Code/results/`, so finished runs are skipped.

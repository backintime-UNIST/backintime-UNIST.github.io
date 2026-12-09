# How Far Back Should a Forecaster Look?
Look-back length in day-ahead electricity load forecasting. Minjun Kwon, Sujin Jung (UNIST).

- Page: https://backintime-unist.github.io
- Notebook (with outputs): `Code/Lookback_Forecast_Submit.ipynb`, HTML view: `notebook.html`
- Poster: `poster.pdf`
- Data: `electricity_hourly_dataset/` (Monash/UCI electricity, 321 customers, hourly, 2012-2014)

## Run
Python 3.10+, install PyTorch for your CUDA version first, then `pip install -r requirements.txt`.
Open `Code/Lookback_Forecast_Submit.ipynb` and Run All. The saved notebook already contains all outputs.
Model checkpoints and large caches (`checkpoints/`, `results/extra/*cache`, SARIMA fits) are not in this repository, so a full re-run retrains everything (several hours on a GPU, SARIMA about 15 minutes per fit). Figures and result tables are in `Code/results/`.

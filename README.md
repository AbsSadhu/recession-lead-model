# Recession Prediction

Forecast U.S. recessions using a simple macro/market feature set (VIX regime flags and yield-curve shifts) and a Random Forest classifier. The accompanying notebook walks through data prep, feature engineering, model training, and basic evaluation.

## What this project does
- Loads macro time series (recession indicator), equity volatility (^VIX), and Treasury yields.
- Builds two intuitive signals: VIX regime change (`Greater`) and 6-month yield change (`Neg`), then shifts them forward to predict future recession status.
- Balances the target class with RandomOverSampler and trains a baseline Random Forest classifier.
- Reports cross-validated accuracy and a confusion matrix; exports a trained model artifact (`recession_model.sav`) for reuse.

## Repository layout
- `Recession_Model2.ipynb` — end-to-end workflow: data loading, feature engineering, training, and evaluation.
- `recession_model.sav` — pickled Random Forest model produced by the notebook.
- `^VIX.csv` — sample VIX history used in the notebook (expects `Date` and `Adj Close`).
- `datetick.csv`, `Recession.txt` — supporting reference data; `Recession.txt` lists historical recession periods.

## Data sources expected by the notebook
You will need the following files in the project root (some are already included):
- `JHDUSRGDPBR.csv` — NBER recession indicator from FRED.
- `^VIX.csv` — VIX time series (already present).
- `ust_daily.xlsx` — Treasury yield data with a `date` column and a `BC_6MONTH` column.

Column expectations:
- Recession: `DATE`, `JHDUSRGDPBR` (converted to `Adj Close`).
- VIX: `Date`, `Adj Close`.
- Yields: `date`, `BC_6MONTH`.

## How it works (high level)
1) Load and align time series on their dates.
2) Feature engineering
	- `Feat1`: VIX one-year lookback regime flag (`Adj Close` today > `Adj Close` 21-trading-day shift).
	- `Feat2`: 6-month yield one-year delta flag (`BC_6MONTH` today > `BC_6MONTH` one-year shift).
	- Targets (`Y`): recession indicator, backfilled for alignment.
3) Shift features forward by ~1 year (252/12 trading days) to predict future recession states.
4) Handle class imbalance with `RandomOverSampler`.
5) Train `RandomForestClassifier`, cross-validate (`KFold`, 10 splits), and inspect accuracy + confusion matrix.

## Quickstart
1) Create and activate a virtual environment (Windows PowerShell):
	```powershell
	python -m venv .venv
	.venv\Scripts\Activate.ps1
	```
2) Install dependencies:
	```powershell
	pip install pandas matplotlib scikit-learn imbalanced-learn jupyter
	```
3) Place the required data files (`JHDUSRGDPBR.csv`, `^VIX.csv`, `ust_daily.xlsx`) in the repo root.
4) Launch Jupyter and run the notebook:
	```powershell
	jupyter notebook Recession_Model2.ipynb
	```
5) (Optional) Load the saved model in Python:
	```python
	import pickle
	with open("recession_model.sav", "rb") as f:
		 model = pickle.load(f)
	# model.predict(X_new)
	```

## Notes and limitations
- This is a small, illustrative model; it omits many macro variables and may not generalize.
- Data freshness matters: refresh VIX, yield curve, and recession indicator before retraining.
- Feature lags are approximate (252 trading days ≈ 12 months). Adjust for your use case.
- Model performance will vary with data vintages and resampling choices.

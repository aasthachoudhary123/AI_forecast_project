# AI_forecast_project
This project forecasts future monthly **revenue** (RechargeAmount) and **energy consumption** (CreditKW) for the next 6 years (72 months) using machine learning models.
It includes training scripts, a Flask backend, and a polished frontend with charts.

**Project created:** 2025-09-17T11:50:44.892898 UTC

## Files
- `train_model.py` - trains models from `data/projectdata.csv` and saves models in `models/`
- `app.py` - Flask app serving frontend and prediction API
- `data/` - contains `projectdata.csv` and aggregated monthly CSVs
- `models/` - trained `.joblib` model files
- `templates/index.html` - frontend page
- `static/style.css`, `static/app.js` - frontend assets
- `requirements.txt` - Python deps

## Quick start (VS Code)
1. Open project folder in VS Code.
2. Create venv:
   - `python -m venv venv`
   - activate it: `venv\Scripts\activate` (Windows) or `source venv/bin/activate` (Mac/Linux)
3. Install:
   - `pip install --upgrade pip setuptools wheel`
   - `pip install -r requirements.txt`
4. Train models:
   - `python train_model.py --csv data/projectdata.csv`
5. Run app:
   - `python app.py`
6. Open `http://127.0.0.1:5000` in your browser.

## How training works
- Aggregates raw transactions to monthly totals (sum of RechargeAmount and CreditKW).
- Builds lag features (previous months' revenue/consumption).
- Trains GradientBoosting and RandomForest regressors for both targets.
- Saves models as `.joblib`.

For more details, open `train_model.py` and `app.py`.

# Customer Churn Prediction

An exploratory machine learning project using the Telco Customer Churn dataset. The notebook builds a Logistic Regression baseline and visualizes churn by monthly charges and contract type.

## Workflow

- Inspect customer records, missing values, and class distribution.
- Encode categorical features with pandas.
- Train Logistic Regression using an 80/20 train/test split.
- Report classification accuracy.
- Explore churn distributions with Matplotlib and Seaborn.

## Run locally

```bash
git clone https://github.com/VENKATESH7569/CHURN-PREDCTION.git
cd CHURN-PREDCTION
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open [CHURN PREDICTION.ipynb](CHURN%20PREDICTION.ipynb). Obtain `WA_Fn-UseC_-Telco-Customer-Churn.csv` separately; it is not included. Update the notebook's `pd.read_csv` path to your local copy before running.

## Interpretation

This is a baseline experiment. The current notebook evaluates accuracy; it does not implement the Random Forest, XGBoost, hyperparameter tuning, or ROC-AUC evaluation previously listed in the README. Review feature selection, class balance, and additional metrics before drawing conclusions about customer retention.

## Technology

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, and Jupyter.

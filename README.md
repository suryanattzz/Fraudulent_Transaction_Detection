# Fraud Transaction Detection

This repository explores fraud detection on the PaySim-inspired transaction dataset, focusing on cleaning, feature selection, modeling, and explaining predictors of fraudulent behavior. Use the notebook to iterate on EDA, model training, and reporting.

## Dataset
- `Fraud.csv`: Transaction-level records with 30 days of simulated activity (744 hourly steps).
- Key fields
  - `step`: Hour index (1 step = 1 hour).
  - `type`: CASH-IN, CASH-OUT, DEBIT, PAYMENT, TRANSFER.
  - `amount`: Transaction value (local currency).
  - `nameOrig`, `nameDest`: Sender and receiver identifiers; merchants start with `M`.
  - `oldbalanceOrg` / `newbalanceOrig`: Sender balances before/after.
  - `oldbalanceDest` / `newbalanceDest`: Receiver balances before/after (often missing for merchants).
  - `isFraud`: Transactions executed by fraudulent agents.
  - `isFlaggedFraud`: Business rule flag for transfers over 200,000.

## Repo Structure
- `Fraud_Detection.ipynb`: Main analysis notebook (EDA, feature engineering, modeling).
- `Fraud.csv`: Source data.
- `Results/`: Place to save model artifacts, charts, and reports.
- `Data Dictionary.txt`: Field descriptions.


## Getting Started
1) Install Python 3.10+.
2) Create and activate a virtual environment (Windows examples):
```
python -m venv .venv
.venv\Scripts\activate
```
3) Install packages (adjust as needed):
```
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn jupyter
```
4) Launch Jupyter and open the notebook:
```
jupyter notebook Fraud_Detection.ipynb
```

## Analysis Checklist
- Clean data: handle missing values, outliers, and multicollinearity.
- Describe the fraud detection model and why it suits the data.
- Select variables: document rationale (business logic + statistical signals).
- Evaluate performance with strong tools: cross-validation, ROC-AUC/PR-AUC, confusion matrix, calibration, cost-sensitive metrics.
- Identify key fraud drivers and assess whether they make sense.
- Recommend prevention actions and how to monitor their impact post-deployment.

## Results & Visualizations

### Model Performance
![Performance Dashboard](Results/performance_dashboard.png)
*Comprehensive model evaluation showing ROC curve, precision-recall curve, confusion matrix, and key metrics*

### Key Fraud Indicators
![Key Factors Analysis](Results/key_factors_analysis.png)
*Feature importance analysis highlighting the primary predictors of fraudulent transactions*


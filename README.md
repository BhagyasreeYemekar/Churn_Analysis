# Customer Churn Prediction & Business Impact Analysis

## Business Problem
A telecom company loses ~26.5% of customers annually to churn. This project
builds a predictive model to identify at-risk customers and quantifies the 
ROI of a model-driven retention program.

## Key Results
- Random Forest model: AUC X.XX
- Top 20% risk targeting captures ~61% of all churners
- Estimated $XX,XXX annual revenue recovered at XXX% program ROI

## Project Structure
```
churn-analysis/
├── data/              # Raw dataset (not committed — see data source below)
├── notebooks/         # Main analysis notebook
├── outputs/           # Saved charts and visualizations
└── reports/           # Executive brief and business summary
```

## How to Run
```bash
git clone https://github.com/[yourname]/churn-analysis.git
cd churn-analysis
conda create -n churn-project python=3.10
conda activate churn-project
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
```

## Data Source
IBM Telco Customer Churn dataset — available at:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Tools
Python 3.10 · pandas · scikit-learn · imbalanced-learn · matplotlib · seaborn

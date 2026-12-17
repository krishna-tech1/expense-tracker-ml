# Expense Tracker ML

Smart personal finance tracker built with **Python**, **Streamlit**, and **scikit-learn** that automatically categorizes expenses and surfaces interactive spending insights.

## Features

- **ML Expense Categorization**: Predicts expense categories from text descriptions using a trained `scikit-learn` classifier (`model.py` / `expense_classifier.pkl`).
- **Interactive Analytics**: Month-wise category breakdowns, trend comparisons, and multi-chart dashboards built with **Plotly**, **Matplotlib**, and **Seaborn**.
- **Budget Alerts**: Highlights spending trends and savings metrics against income thresholds.

## Tech Stack

- **Language & UI**: Python, Streamlit
- **Machine Learning & Data**: scikit-learn, pandas, joblib
- **Visualization**: Plotly, Matplotlib, Seaborn

## Project Structure

- `app.py` — Streamlit web dashboard
- `model.py` & `expense_classifier.pkl` — Expense category training & serialized classifier
- `expenses.csv` — Sample expense dataset
- `requirements.txt` — Python package dependencies

## Getting Started

```bash
git clone https://github.com/krishna-tech1/expense-tracker-ml.git
cd expense-tracker-ml
pip install -r requirements.txt
streamlit run app.py
```

## License

Licensed under the [MIT License](./LICENSE).

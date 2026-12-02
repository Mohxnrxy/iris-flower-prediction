# Iris Flower Prediction

A Streamlit application that predicts Iris species from four flower measurements using a scikit-learn Random Forest classifier.

## How it works

`train_model.py` loads the built-in Iris dataset, trains RandomForestClassifier with random_state=42 and saves it to model.pkl using joblib. `app.py` loads that model and accepts sepal length, sepal width, petal length and petal width in centimeters. Predictions are displayed as Setosa, Versicolor or Virginica.

## Run locally

```bash
pip install -r requirements.txt
python train_model.py
streamlit run app.py
```

Retraining locally is recommended for compatibility with your installed scikit-learn version. Only load trusted joblib/pickle files.

## Repository structure

- app.py — Streamlit prediction interface
- train_model.py — model training and serialization
- model.pkl — saved estimator
- requirements.txt — dependencies

## Limitations

The training script fits the entire dataset and does not report held-out evaluation metrics. This is an educational demonstration, not a validated botanical identification tool.

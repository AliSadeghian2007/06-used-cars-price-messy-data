# Used Cars Price Prediction (Messy Data)

Predicting used car prices with Multiple Linear Regression, with a focus on
cleaning a real-world messy dataset (text units, missing values, outliers).

## Dataset
[Used Cars Price Prediction](https://www.kaggle.com/datasets/avikasliwal/used-cars-price-prediction)
on Kaggle (`train-data.csv`). The file is not included in this repo; download
it and place it in the `data/` folder.

## Steps
1. Load and inspect the data
2. Convert text columns (`Mileage`, `Engine`, `Power`) to numeric
3. Handle missing values
4. Detect and handle outliers
5. Encode categorical features and split into train/test sets
6. Train a Linear Regression model
7. Compare results with and without feature scaling
8. Plot predicted vs actual prices

## Results
| Metric | Value |
|--------|-------|
| R² (test) | TODO |
| MAE (test) | TODO |

## Key Decisions
- Missing values: TODO (what I did and why)
- Outliers: TODO (what I did and why)
- Feature scaling: TODO (did it change the results? why?)

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib
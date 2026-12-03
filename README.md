# Used Cars Price Prediction (Messy Data)

Predicting used car prices with Multiple Linear Regression, with a focus on
cleaning a real-world messy dataset (text units, missing values, outliers).

**Status:** completed

## Dataset
[Used Cars Price Prediction](https://www.kaggle.com/datasets/avikasliwal/used-cars-price-prediction)
on Kaggle (`train-data.csv`). The file is not included in this repo; download
it and place it in the `data/` folder. I use only `train-data.csv`, because the
test file has no `Price` column.

## Steps
1. Load and inspect the data
2. Convert text columns (`Mileage`, `Engine`, `Power`) to numbers
3. Drop `New_Price` and mark invalid values as missing
4. Split the data into train and test sets
5. Explore the train data and fill missing values
6. Detect and handle outliers
7. Extract the brand from the car name, one-hot encode categorical features and scale numeric features
8. Train a Linear Regression model
9. Compare results with and without feature scaling
10. Plot predicted vs actual prices

The split (step 4) happens before filling missing values, encoding and scaling,
so these steps learn only from the training data (no data leakage).

## Results
| Metric | Value |
|--------|-------|
| R² (test) | 0.75 |
| MAE (test) | 3.14 Lakh |

![Predicted vs Actual](images/predicted_vs_actual.png)

The model works well for cheap and medium-price cars, but it predicts lower prices than the real ones for expensive cars, and it sometimes predicts negative prices.
A straight line cannot follow the curved relation in the data.
Models for non-linear relations (like Polynomial Regression or tree models) are a good next step.

## Key Decisions
- **`New_Price`:** dropped, because it is about 86% missing (only 824 of 6019 values).
- **Text columns:** converted with `pd.to_numeric(..., errors="coerce")`.
  Values like `null bhp` in `Power` became `NaN`.
- **Invalid values:** `Seats == 0` and `Mileage == 0` are not realistic, so I replaced them with `NaN`.
- **Missing values:** filled after the split, using only training data. I used the median for `Power`, `Engine` and `Seats` (right-skewed) and the mean for `Mileage` (almost symmetric).
- **`Mileage` units:** `Mileage` mixes `kmpl` (petrol and diesel) and `km/kg` (CNG and LPG). I kept only the number and did not convert the units. `Fuel_Type` is one-hot encoded, so the model can partly adjust for the difference. This is a limitation of the project.
- **Outliers:** removed train rows with `Kilometers_Driven` above 320,000 km (they look like data errors). Capped `Power` and `Engine` at `Q3 + 1.5 × IQR`, using limits from the training data (`Engine` was capped for practice). Kept `Year` and `Price` unchanged. No rows are removed from the test set; I only cap values with the training limits.
- **Car name:** I keep only the brand (first word of `Name`), because the full name is almost unique for each car. I fixed `Land` to `Land Rover` and `ISUZU` to `Isuzu`. The brand is one-hot encoded with `drop='first'` and `handle_unknown="ignore"`.
- **Feature scaling:** I trained the model with and without scaling. The results are the same (R² = 0.75, MAE = 3.14 Lakh), because Linear Regression only changes the coefficients when a feature is scaled, not the predictions.

## Project Structure
```
06-used-cars-price-messy-data/
├── data/            # put train-data.csv here (not included in the repo)
├── images/          # saved plots
├── notebook.ipynb
├── README.md
└── requirements.txt
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib
# HousePricing

This repository contains files related to the prediction of house prices in the United States.Several regression techniques have been used and useful feature engineering techniques have been incorporated.

## Approach

1. **EDA** — check correlations between numeric features and price, and visualize them with a heatmap.
2. **Feature engineering**
   - Drop unhelpful columns (`street`, `statezip`, `country`).
   - Since all sales are from 2014, convert `yr_built` and `yr_renovated` into `yrs_standing` and `yrs_renovated`.
   - Try combining `sqft_above`, `sqft_living`, and `sqft_basement` into a single `usable_sqft` feature — several combinations were tested, and correlation with price changes depending on which features are combined.
   - Remove price outliers using a z-score threshold of 3.
   - One-hot encode categorical features, then scale numeric ones.
3. **Modeling** — fit four regression models and compare training/test error (RMSE, MAE):
   - Linear Regression
   - Ridge Regression
   - Lasso Regression
   - Elastic Net Regression
   
   Degree-3 polynomial features are added on top of the base features, which brings both training and test error down further.
4. **Checking model assumptions** — since the final model is linear, its assumptions are validated directly rather than just trusted:
   - Residual normality (histogram / Q-Q style check)
   - Homoscedasticity (residuals vs. predicted values)
   - Multicollinearity (Variance Inflation Factor)
   - Autocorrelation (Durbin-Watson test)

## Result

Elastic Net Regression (with polynomial features) gave the best fit — training MAE of roughly $120,400 and test MAE of roughly $131,700. The residual diagnostics support using a linear model on this data: residuals are close to normal, roughly homoscedastic, and show no autocorrelation.

## Files

| File | What it is |
|---|---|
| `HousePricing.ipynb` | Full analysis — EDA, feature engineering, model fitting and comparison, assumption checks |
| `house_data.csv` | Raw dataset (~4,600 US home sales) |

## Running it

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels
jupyter notebook HousePricing.ipynb
```

## Notes

- This is a student project comparing regression techniques and validating their assumptions, not a production pricing model, yet.
- A few feature-combination experiments are left commented out in the notebook as a record of what was tried and didn't help.

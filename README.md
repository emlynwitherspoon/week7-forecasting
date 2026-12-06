# Emlyn Witherspoon
## Week 7 Project: Quantitative AI Forecasting

### MAE Results

| Method | MAE |
|---|---:|
| Average | 28.59 |
| Naive | 14.25 |
| Seasonal Naive | 8.99 |
| Linear Regression | 14.58 |
| Improved Model | 6.59 |

### 1.2 – Weekly Pattern

The 30-day plot shows a repeating weekly pattern where order volume increases and decreases throughout the week. The yearly plot makes this pattern harder to see because it displays all 365 days at once.

### 1.3 – Training and Testing Data

We hold back the last 65 days to test the model on data it has not seen before. This helps us determine how well the model predicts future orders.

### 2.3 – Baseline Comparison

The seasonal naive method performed the best with an MAE of 8.99. It had an advantage because it used the order volume from the same day of the previous week, which helped it capture the repeating weekly pattern.

### 3.2 – Linear Regression Results

My linear regression model scored an MAE of 14.58, while the naive method scored 14.25. The regression model lost because it could recognize the overall growth but could not recognize the repeating weekly pattern. This shows that a more advanced model does not always perform better than a simple prediction method.

### 4.2 – Find the Ceiling

My improved model scored an MAE of 6.59, which is only 0.59 above the approximate value of 6.0 given in the assignment. Adding the day of the week helped the model recognize both the growth trend and the weekly pattern. There is not much room left for improvement because of the random noise that the model cannot predict.# week7-forecasting

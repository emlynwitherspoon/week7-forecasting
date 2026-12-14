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

My linear regression model scored an MAE of 14.58, while the naive method scored 14.25. The regression model lost because it could recognize the overall growth but could not recognize the repeating weekly pattern. This shows that a more advanced  model does not always perform better than a simple prediction method.

## Week 8 Capstone: Complete Quantitative AI System

### Final MAE Results

| Method | MAE |
|---|---:|
| Average | 28.59 |
| Naive | 14.25 |
| Seasonal Naive | 8.99 |
| Linear Regression | 14.58 |
| Improved Model | 6.59 |
| Small Neural Network | 6.57 |
| Bigger Neural Network | 6.54 |
| Network Without Weekday | 14.54 |

### Part 4 - Analysis and Reflection

#### 4.1 - Did the Neural Network Win?
Based on my results, the neural network performed slightly better than the linear regression model with the weekday feature. My small neural network scored an MAE of 6.57, while my bigger neural network scored 6.54. The linear regression model with the weekday feature scored 6.59.

Even though the bigger neural network had the lowest MAE, I would not consider it a major improvement because the difference was only 0.05 compared to the linear regression model. The noise floor was around 6.4, which means all three models were already close to the expected limit.

At first, I expected the neural network to perform much better because it is a more advanced model. However, my results showed that using a more complicated model does not always give significantly better results. The linear regression model was already able to recognize the growth trend and the weekly pattern.

If I were working on a real project with similar data, I would probably choose the linear regression model because it is simpler, easier to understand, and produces almost the same results. This experiment helped me understand that the most advanced model is not always the most practical choice.

#### 4.2 - What Actually Made the Difference?
Looking at my results, I noticed that the information given to the model made a bigger difference than the type of model I used. My neural network with the weekday feature scored an MAE of 6.57, but when I removed the weekday feature, the MAE increased to 14.54. My linear regression model with the weekday feature scored 6.59, which was very close to the neural network.

This shows that the weekday feature played an important role in helping both models recognize the repeating weekly pattern. Without that information, the neural network struggled to make accurate predictions even though it was a more advanced model.

What I learned from this experiment is that having a bigger or more advanced model does not mean it will automatically perform better. The model also needs the right information to make accurate predictions.

If I were working on a real project, I would spend more time understanding the data, identifying patterns, and choosing useful features before trying to build a complicated model. I would also start with a simpler model and compare the results before deciding whether a neural network is necessary. This could help save time and resources while still getting good results.

#### 4.3 - When Would I Use a Neural Network?
In Assignment 5, we worked with images, and the convolutional neural network performed better than the simpler model. Images contain different patterns, shapes, colors, and other details that can be difficult for a simpler model to recognize. A neural network can learn these features and use them to classify images.

However, this forecasting project was different because the data had a steady growth trend and a repeating weekly pattern. The linear regression model was already able to recognize these patterns once the weekday feature was added. Using a neural network only made a small improvement.

Based on these two assignments, I would use a neural network when working with more complex data, such as images, where a simpler model might struggle to recognize important patterns. For a problem like predicting order volume, I would start with a simpler model and see how well it performs before using a neural network.

This project helped me understand that choosing a model depends on the problem I am trying to solve. I do not always need to use the most advanced technology to get good results. Sometimes a simpler approach with the right information is enough.

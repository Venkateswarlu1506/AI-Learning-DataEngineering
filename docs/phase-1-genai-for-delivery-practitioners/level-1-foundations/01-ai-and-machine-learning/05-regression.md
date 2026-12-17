# 5. Regression

## 5.1 What is regression?

**Regression is a supervised machine-learning task in which a model learns from labelled examples to predict a numerical target for new inputs.**

The target is usually a measurable quantity such as delivery duration, sales revenue, demand, price, or customer spend.

The key question is:

> Given the information we know about a case, what numerical value should we expect?

Regression is a task family, not one single algorithm. Linear Regression is one algorithm used for regression; other approaches can model nonlinear relationships.

## 5.2 ShopSphere example: estimate delivery time

ShopSphere wants to estimate how many hours an order will take to reach a customer. It has historical delivery records.

| Order | Distance (km) | Package weight (kg) | Actual delivery time (hours) |
|---|---:|---:|---:|
| A | 5 | 1 | 3 |
| B | 10 | 2 | 5 |
| C | 15 | 1 | 6 |
| D | 20 | 3 | 9 |
| E | 25 | 2 | 11 |

Distance and package weight are possible input features. Actual delivery time is the known target.

The model learns statistical relationships from these labelled examples. For a new order, perhaps 18 km away and weighing 2 kg, it can produce a numerical estimate. An estimate such as 8 hours would be illustrative only; it is not calculated from a trained model here.

A prediction is an estimate, not a guarantee. Traffic, weather, warehouse delays, courier capacity, and missing features can affect actual delivery time.

## 5.3 Four important terms

### Independent variables / input features

The information supplied to the model to help it make a prediction. In the ShopSphere example, possible features include:
- Delivery distance.
- Package weight.
- Traffic conditions at dispatch time.
- Number of planned delivery stops.
- Warehouse processing time.

These are commonly called **features** or **predictors**.

### Dependent variable / target

The value the model is intended to predict. Here it is delivery time in hours. It is also called the **target**; in supervised learning, it is the labelled outcome.

### Training data

Historical examples that contain both feature values and the actual target value. The model uses these examples to learn a relationship.

### Prediction

The numerical output produced by the trained model when it receives feature values for a new case.

The distinction is important: a numerical column is not automatically the target. It may be an input feature. The target is the value selected for prediction.

## 5.4 How regression learns

Imagine ShopSphere has thousands of completed delivery records. A learning algorithm examines the examples and estimates how the input features relate to delivery duration.

It may discover patterns such as:
- Longer distances tend to be associated with longer delivery times, all else being equal.
- Traffic conditions can increase expected duration.
- Warehouse processing time contributes to the total time.

The algorithm fits a mathematical relationship to the training examples. The fitted relationship is the model. For a new order, the model applies that relationship to estimate the target.

Regression learns statistical associations; it does not automatically establish cause and effect. A model may also be misleading if important inputs are missing, historical data is biased, or the relationship changes over time.

## 5.5 A first look at a linear relationship

One simple regression approach is Linear Regression. We will study its assumptions, mathematics, fitting process, and implementation in the later algorithm-focused lesson.

For a single input feature, a straight-line model can be written as:

```text
y = mx + c
```

Where:
- y is the predicted target.
- x is the input feature.
- m is the slope: how much the predicted value changes for a one-unit increase in x.
- c is the intercept: the model's estimated value when x is zero.

For example, x might represent delivery distance and y the estimated delivery time. This is an introductory illustration; real delivery time may depend on several features and nonlinear effects.

## 5.6 Business applications

| Business problem | Possible input features | Numerical target |
|---|---|---|
| Delivery estimation | Distance, traffic, package weight | Delivery duration |
| Sales forecasting | Historical sales, season, promotions | Expected revenue |
| Demand forecasting | Previous orders, price, seasonality | Units demanded |
| Customer value prediction | Purchase frequency, order history | Expected customer spend |
| Refund estimation | Order value, product, return details | Refund amount |

The common pattern is that the team has useful input information and wants to estimate a numerical outcome.

## 5.7 Regression and classification are different tasks

| Question | Task | Output |
|---|---|---|
| How many hours will delivery take? | Regression | A numerical estimate, e.g. 8.5 hours |
| Will the delivery be delayed? | Classification | A class, e.g. delayed or on time |
| What will next week's revenue be? | Regression | A numerical amount |
| Is this transaction fraudulent? | Classification | A class, e.g. fraud or genuine |

The business domain can be identical. The deciding factor is the target being predicted: a number or a category.

## 5.8 A first look at regression algorithms

| Approach | Basic idea |
|---|---|
| Linear Regression | Models a linear relationship between input features and a numerical target |
| Multiple Linear Regression | Uses multiple input features in a linear model |
| Polynomial Regression | Adds polynomial terms to represent curved relationships |
| Ridge Regression | Uses regularisation to discourage overly large coefficients |
| Lasso Regression | Uses regularisation that can drive some coefficients to zero |

These are different modelling approaches for numerical prediction. We will cover Linear Regression in more technical detail later. The important distinction now is: **regression is the task; Linear Regression is one algorithm.**

## 5.9 How do we evaluate a regression model?

A model producing a number is not necessarily useful. We compare predictions with actual outcomes on data that was not used to fit the model.

Suppose the actual delivery time was 8 hours:

| Predicted | Actual | Absolute error |
|---:|---:|---:|
| 7 hours | 8 hours | 1 hour |
| 9 hours | 8 hours | 1 hour |
| 13 hours | 8 hours | 5 hours |

Common metrics:

- **MAE — Mean Absolute Error:** average absolute difference between predicted and actual values. It is expressed in the target's units, such as hours.
- **MSE — Mean Squared Error:** average squared error. Larger errors receive a stronger penalty.
- **RMSE — Root Mean Squared Error:** square root of MSE; it is expressed in the target's units.
- **R² — R-squared:** compares the model with a baseline that predicts the target mean, under the standard definition. It is not the percentage of predictions that are correct.

Metric selection depends on the business cost of different errors. For delivery estimates, underestimating a long delay may have a different operational impact from overestimating by the same amount.

## 5.10 Regression in the delivery lifecycle

Imagine delivering a ShopSphere delivery-time prediction feature.

1. **Requirements:** define the intended user and business outcome, such as improving estimate accuracy.
2. **Data analysis:** identify historical delivery records, target quality, missing data, and useful features.
3. **Design:** select a suitable regression approach and define how the prediction will be consumed.
4. **Development:** build reproducible data preparation, training, validation, and model integration.
5. **Testing:** evaluate prediction errors on unseen data; test edge cases, data quality, latency, security, and integration.
6. **Deployment:** release with model versioning, monitoring, and rollback arrangements.
7. **Operations:** monitor errors, changing traffic patterns, data drift, latency, cost, and business outcomes.

Production considerations include:
- **Data leakage:** accidentally using information that would not be available when the prediction is made.
- **Data quality:** inaccurate delivery timestamps or inconsistent units can corrupt training.
- **Representativeness:** performance may vary by region, season, or delivery type.
- **Drift:** traffic, courier operations, and customer behaviour may change.
- **Fallbacks:** define what the application should do if the model is unavailable or input data is incomplete.

## 5.11 Common misunderstandings

| Misunderstanding | Correct understanding |
|---|---|
| Regression means predicting only a trend line | Regression predicts a numerical target; the fitted relationship need not be a straight line. |
| Regression and Linear Regression are identical | Regression is the task; Linear Regression is one method. |
| Every numerical column is a regression target | A numerical column can be an input feature; the target is what the model is asked to predict. |
| Predictions are guaranteed to be correct | Predictions are estimates based on learned patterns. |
| A good training score proves production readiness | Evaluation must use unseen, relevant data. |
| Regression can only predict positive numbers | Some regression models can produce negative predictions; constraints depend on the task and model. |

## 5.12 Key takeaways

- Regression is a supervised learning task.
- It predicts a numerical target from input features.
- Historical labelled examples are used to learn a relationship.
- Regression is different from classification, which predicts a category.
- Linear Regression is one regression algorithm, not a synonym for regression.
- Evaluate predictions against actual values using appropriate metrics.
- Production success also depends on data quality, leakage prevention, monitoring, and business impact.

## 5.13 Knowledge check

Try answering these before looking at the next lesson.

1. ShopSphere wants to predict the number of hours an order will take to arrive. Is this regression or classification?
2. In that example, identify two possible features and the target.
3. ShopSphere wants to predict whether an order will be delayed: yes or no. Is that regression or classification?
4. What is the difference between regression and Linear Regression?
5. Why should a model be evaluated on data that was not used to train it?
6. Which metric would you choose if you wanted an error measure in the same units as delivery time: MAE, MSE, or RMSE? Explain your choice.

## 5.14 Answers for self-review

1. Regression, because the target is a numerical duration.
2. Possible features: distance and package weight. Target: actual delivery time.
3. Classification, because the output is one of two categories.
4. Regression is the prediction task; Linear Regression is one algorithm that can solve it.
5. To estimate how well the model generalises to new examples rather than merely measuring how well it fits training data.
6. MAE or RMSE, because both are expressed in the target's units. MAE is often easier to interpret as the average absolute error; RMSE penalises larger errors more strongly.

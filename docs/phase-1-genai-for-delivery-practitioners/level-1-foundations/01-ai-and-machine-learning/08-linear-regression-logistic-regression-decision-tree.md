# 8. Linear Regression, Logistic Regression and Decision Tree

## 8.1 Task vs algorithm

A machine-learning task describes the problem to solve; an algorithm is a method used to solve it.

| Concept | Meaning | Example |
|---|---|---|
| Regression | Predict a numerical value | Predict delivery time |
| Classification | Predict a category | Predict delayed or on time |
| Linear Regression | Algorithm for regression | Predict delivery hours |
| Logistic Regression | Commonly used for classification | Predict fraud or genuine |
| Decision Tree | Algorithm for regression or classification | Predict delivery time or fraud |

## 8.2 Linear Regression

**Linear Regression is a supervised machine-learning algorithm that learns a linear relationship between input features and a numerical target, then uses that relationship to predict numerical values.**

### ShopSphere example: delivery time

Historical example data:

| Order | Distance (km) | Actual delivery time (hours) |
|---|---:|---:|
| O001 | 10 | 2 |
| O002 | 20 | 4 |
| O003 | 30 | 6 |
| O004 | 40 | 8 |
| O005 | 50 | 10 |

The simple Linear Regression equation is:

```text
y = mx + c
```

- y: predicted output, such as delivery time.
- x: input feature, such as distance.
- m: slope/coefficient.
- c: intercept.

For this illustrative dataset, a simple relationship is:

```text
y = 0.2x
```

For a 60 km delivery, the predicted time is 0.2 × 60 = 12 hours. This is a deliberately simplified example; real delivery times depend on many factors.

### How it learns

The algorithm estimates the slope and intercept from training data. Ordinary least squares chooses coefficients that minimise the sum of squared residuals:

```text
SSE = sum((actual - predicted)^2)
```

Squaring prevents positive and negative errors from cancelling and penalises larger errors more heavily.

### Multiple Linear Regression

When multiple features are used:

```text
y = b0 + b1*x1 + b2*x2 + ... + bn*xn
```

For ShopSphere, features might include distance, traffic, package weight and number of stops. Each coefficient describes the model's estimated relationship with the target, holding other included features constant. This association does not by itself prove causation.

### Assumptions, limitations and evaluation

Classical linear-model inference commonly relies on assumptions such as linearity, independent errors and roughly constant error variance. Highly correlated features can make coefficient estimates unstable, and outliers can strongly influence the fit. Prediction performance must be checked on unseen data.

Useful metrics:
- **MAE:** average absolute prediction error, in target units.
- **MSE:** average squared prediction error.
- **RMSE:** square root of MSE, in target units.
- **R²:** proportion of target variation explained relative to a baseline; it is not by itself proof of a good model.

Linear Regression may underfit nonlinear relationships, such as rush-hour delivery effects.

## 8.3 Logistic Regression

**Logistic Regression is a supervised machine-learning algorithm commonly used to predict the probability of a categorical outcome, especially binary classification.**

Despite its name, it is commonly used for classification. It models the log-odds of an outcome as a function of input features, then converts the resulting score to a probability.

### ShopSphere example: purchase prediction

Features might include website visits, products viewed, time on site, purchase history and cart activity. The target is:
- 1 = Purchased.
- 0 = Did not purchase.

### Sigmoid function

```text
z = b0 + b1*x1 + b2*x2 + ... + bn*xn
P(y=1) = 1 / (1 + e^(-z))
```

The sigmoid maps a real-valued score to a number between 0 and 1. For example, a model might estimate a purchase probability of 0.85. This is an estimated probability, not a guarantee, and calibration should be evaluated.

### Probability to class

A decision threshold converts the probability to a class. With a threshold of 0.50, a probability of 0.85 is classified as Purchased, while 0.35 is classified as Not purchased. The threshold is configurable and should reflect the costs of different errors.

### How it learns

Logistic Regression commonly uses maximum likelihood estimation. An optimisation method adjusts coefficients to improve the likelihood of observed training labels. A common objective is binary cross-entropy (log loss):

```text
L = -(1/n) * sum(y*log(p) + (1-y)*log(1-p))
```

Here y is the actual 0/1 label and p is the predicted probability of class 1. The loss penalises confident incorrect predictions.

### Uses, strengths and limitations

Examples include purchase/no purchase, fraud/genuine, churn/no churn and delayed/on-time prediction.

Strengths:
- Relatively interpretable.
- Produces probability estimates.
- Often a useful baseline for structured binary classification.

Limitations:
- The standard model has a linear decision boundary in its input feature space.
- Complex nonlinear patterns may need feature transformations or a different model.
- Class imbalance, feature quality and probability calibration need attention.

## 8.4 Decision Tree

**A Decision Tree is a supervised algorithm that makes predictions by repeatedly splitting data based on feature conditions, forming a tree-like structure of decisions.**

A tree contains:
- **Root node:** starting point.
- **Decision/internal node:** feature-based condition.
- **Branch:** outcome of a condition.
- **Leaf node:** final prediction.
- **Depth:** number of levels.

### ShopSphere fraud example

An illustrative hand-designed rule might ask:
1. Is transaction amount greater than ₹20,000?
2. If yes, is account age less than 30 days?
3. Route a transaction meeting both conditions for review.

This demonstrates a decision path, not a trained or validated fraud model.

### How a tree learns

The algorithm searches for feature splits that improve the resulting groups.

For classification, common criteria include Gini impurity and entropy/information gain. Gini impurity is:

```text
Gini = 1 - sum(p_i^2)
```

where p_i is the proportion of class i in the node. A pure node has Gini impurity 0. The algorithm seeks splits that reduce impurity, weighted by child-node sizes.

For regression trees, splits are commonly selected to reduce squared error or variance within the resulting groups. A leaf often predicts the average target value of its training observations.

### Overfitting and pruning

A very deep tree can memorise training examples and perform poorly on new data. This is overfitting.

Controls include:
- Maximum tree depth.
- Minimum samples required to split.
- Minimum samples in a leaf.
- Pruning unnecessary branches.

A smaller tree may generalise better and be easier to interpret, though it may also miss useful patterns.

### Strengths and limitations

Strengths:
- Small trees can be explained as decision paths.
- Can capture nonlinear relationships and feature interactions.
- Can be used for classification and regression.
- Many implementations support numerical and categorical features.

Limitations:
- Deep trees can overfit.
- Small data changes can produce a different tree.
- Large trees can be difficult to interpret.
- A single tree may be less predictive than an ensemble.

## 8.5 Compare the three algorithms

| Dimension | Linear Regression | Logistic Regression | Decision Tree |
|---|---|---|---|
| Main task | Regression | Classification | Both |
| Output | Numerical value | Probability, then class | Number or class |
| Core idea | Linear relationship | Linear score transformed to probability | Feature-based decision rules |
| Example | Predict delivery hours | Predict purchase probability | Predict fraud or delivery time |
| Evaluation | MAE, RMSE, R² | Precision, Recall, F1, AUC | Depends on task |
| Main risk | Poor fit to nonlinear patterns | Poor fit to complex nonlinear boundaries | Overfitting |

## 8.6 Choosing an algorithm

- Predict delivery time in hours: Linear Regression is a reasonable baseline.
- Predict whether a customer purchases: Logistic Regression is a reasonable classification baseline.
- Predict fraud using learned feature-based decision rules: a Decision Tree is a possible interpretable starting point.

These are starting points, not universal winners. Compare candidate models using appropriate validation data, metrics, business constraints and operational requirements.

## 8.7 Delivery lifecycle considerations

For a ShopSphere project predicting delayed orders:

1. **Requirements:** define exactly what counts as delayed.
2. **Data:** verify historical delivery timestamps and label quality.
3. **Features:** ensure distance, traffic and weather are available at prediction time.
4. **Design:** select a baseline algorithm and define evaluation criteria.
5. **Development:** make training reproducible and version the data/model.
6. **Testing:** assess prediction quality, edge cases and integration behaviour.
7. **Deployment:** integrate the model with the order-management application.
8. **Operations:** monitor accuracy, drift, latency, availability and changing delivery patterns.

### Data leakage

Data leakage occurs when training or evaluation uses information that would not legitimately be available at prediction time. For example, using the actual delivery timestamp as an input when predicting whether delivery will be late makes the evaluation unrealistic.

A deployed model also needs monitoring: traffic patterns can change, new regions may be added, and the relationship between features and outcomes may drift.

## 8.8 Common misconceptions

| Misconception | Correct understanding |
|---|---|
| Linear and Logistic Regression are the same | They solve different prediction tasks. |
| Logistic Regression predicts only numerical values | It estimates probabilities used for classification. |
| Decision Trees are only for classification | They can perform regression too. |
| A deeper tree is always better | Deep trees can overfit. |
| Linear Regression proves causation | It learns statistical relationships, not necessarily causal effects. |
| Good training performance means production readiness | Generalisation, integration and operations also matter. |
| The algorithm alone determines success | Data, features, evaluation and operations matter too. |

## 8.9 Key takeaways

- Linear Regression learns a linear relationship to predict numerical values.
- Multiple Linear Regression uses several input features.
- Logistic Regression models log-odds and uses a logistic function to estimate class probabilities.
- A threshold converts a probability into a class decision.
- Decision Trees learn feature-based splits and can solve regression and classification tasks.
- Deep trees can overfit; depth limits and pruning can help.
- Algorithm selection should follow the problem definition and be validated against business needs.
- Data leakage, monitoring and reproducibility are critical delivery concerns.

## 8.10 Knowledge check

1. ShopSphere wants to predict delivery time in hours using distance. Which algorithm is a natural starting point?
2. Why does Logistic Regression use the sigmoid function?
3. Logistic Regression is commonly used for which task?
4. Which algorithm can perform both regression and classification?
5. What is the root node in a Decision Tree?
6. What is overfitting in a Decision Tree?
7. Which technique can help control Decision Tree overfitting?
8. What is data leakage?
9. Which metric is commonly used to evaluate a Linear Regression model's average absolute error?

## 8.11 Answers for self-review

1. Linear Regression: delivery time is a numerical target.
2. To convert a model score into a probability between 0 and 1.
3. Classification.
4. Decision Tree.
5. The starting point of the tree.
6. The tree memorises training data and performs poorly on new data.
7. Pruning unnecessary branches (also limit depth or minimum leaf sizes).
8. Using information unavailable at prediction time during training or evaluation.
9. MAE.

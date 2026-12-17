# 9. Ensemble Learning

## 9.1 What is Ensemble Learning?

**Ensemble Learning combines predictions from multiple machine-learning models to produce a final prediction.**

For example, three ShopSphere fraud classifiers may predict Fraud, Genuine and Fraud. Majority voting produces Fraud. Combining models does not automatically improve performance; the models must be useful and their errors should not all be identical.

Potential benefits include improved predictive performance, reduced variance and better generalisation. Ensembles can also increase complexity, cost and maintenance effort.

## 9.2 Bagging — Bootstrap Aggregating

**Bagging trains multiple models independently on different bootstrap samples of the original training data, then aggregates their predictions.**

Bootstrap sampling selects training examples randomly with replacement. An example can appear more than once in a sample, while another example may be omitted.

Example: from the original records A, B, C, D, E, a bootstrap sample might be A, B, B, D, E.

For classification, predictions may be combined using majority voting. For regression, predictions may be averaged.

### Random Forest

**Random Forest is an ensemble algorithm that combines multiple Decision Trees using bagging and additional randomness in feature selection.**

Typical process:
1. Create bootstrap samples of the training data.
2. Train a Decision Tree on each sample.
3. At each split, consider a random subset of available features.
4. Combine tree predictions using voting or averaging.

Strengths:
- Often effective on structured/tabular data.
- Can capture nonlinear patterns.
- Often reduces variance compared with a single unstable tree.
- Supports classification and regression.

Limitations:
- More expensive than a small single tree.
- Harder to explain as a complete model.
- Feature-importance estimates need careful interpretation and do not prove causation.

Memory aid: one Decision Tree is one tree; Random Forest combines many varied trees.

## 9.3 Boosting

**Boosting builds models sequentially, with later models focusing on errors or shortcomings of the current ensemble.**

Unlike bagging, models are not simply trained independently and then averaged.

### AdaBoost

AdaBoost (Adaptive Boosting) combines weak learners by adapting the importance of training examples:
1. Start with equal example weights.
2. Train a weak learner.
3. Identify misclassified examples.
4. Increase emphasis on examples that were misclassified.
5. Train another learner using updated weights.
6. Combine learners using weighted voting.

A weak learner performs modestly better than a simple baseline. AdaBoost's exact behaviour depends on the selected learner and implementation.

### Gradient Boosting

Gradient Boosting adds models sequentially to reduce a chosen loss function using gradient information.

For a regression example, residuals can help build intuition:

```text
Residual = Actual - Current prediction
New prediction = Old prediction + learned correction
```

The next model contributes a correction to the current ensemble. In actual Gradient Boosting, updates follow gradients of the selected loss function, often scaled by a learning rate.

### XGBoost

**XGBoost (Extreme Gradient Boosting) is an optimised and regularised implementation of gradient-boosted decision trees.**

Capabilities include:
- Gradient-boosted trees.
- Regularisation to control complexity.
- Efficient training implementations.
- Missing-value handling.
- Parallelisation of certain operations.
- Objectives for classification and regression.

Regularisation helps discourage unnecessary model complexity and can reduce overfitting.

### Other boosting frameworks

| Algorithm/framework | Main idea |
|---|---|
| AdaBoost | Adjusts example weights based on earlier mistakes |
| Gradient Boosting | Adds models to reduce a loss function |
| XGBoost | Optimised, regularised gradient-boosted trees |
| LightGBM | Efficient gradient-boosting framework designed for performance and scalability |
| CatBoost | Gradient boosting with particular strengths in categorical-feature handling |

These frameworks differ in training strategy and implementation; they are not interchangeable names for one identical algorithm.

## 9.4 Stacking

**Stacking (stacked generalisation) combines predictions from multiple base models using another model called a meta-model.**

Example for ShopSphere purchase prediction:
- Base model 1: Logistic Regression.
- Base model 2: Decision Tree.
- Base model 3: Random Forest.
- Meta-model: learns how to combine their predictions.

Typical process:
1. Train multiple base models.
2. Generate predictions on examples not used to train the corresponding base model.
3. Use those predictions as features for the meta-model.
4. Train the meta-model against the known target.
5. At inference time, pass base-model predictions to the meta-model.

A leakage-safe approach commonly uses out-of-fold predictions. Training the meta-model on overly optimistic predictions from the same examples used to train the base models can cause leakage and poor generalisation.

Stacking can combine different model strengths, but adds training, serving and maintenance complexity.

## 9.5 Bagging vs Boosting vs Stacking

| Dimension | Bagging | Boosting | Stacking |
|---|---|---|---|
| Training | Independent models | Sequential models | Base models, then meta-model |
| Main purpose | Often reduce variance | Improve ensemble by addressing shortcomings | Learn how to combine different models |
| Data approach | Bootstrap samples commonly used | Algorithm-specific weights or gradient/residual updates | Base predictions become meta-model features |
| Combination | Voting or averaging | Weighted/additive combination | Meta-model |
| Example | Random Forest | AdaBoost, XGBoost | Logistic Regression + Random Forest + Decision Tree |

Memory aid:
- Bagging = models work independently.
- Boosting = models learn progressively.
- Stacking = a model learns how to combine other models.

## 9.6 Single model vs ensemble

| Dimension | Single Decision Tree | Random Forest | Gradient Boosting |
|---|---|---|---|
| Structure | One tree | Many trees | Trees added sequentially |
| Training | One model | Independent trees | Sequential corrections |
| Interpretability | Often easier | Harder | Harder |
| Overfitting | Can be high | Often reduced, still possible | Possible without tuning |
| Training cost | Usually lower | Higher | Higher |
| Use | Explainable baseline | Tabular-data baseline | Predictive tabular models |

No algorithm is automatically best. Selection depends on data, target, constraints, validation results and operating environment.

## 9.7 ShopSphere use cases

| Business problem | Candidate approach | Evaluation considerations |
|---|---|---|
| Fraud detection | Random Forest or XGBoost classifier | Recall, precision, false-positive cost, investigation capacity |
| Delivery-time prediction | Random Forest Regressor or Gradient Boosting Regressor | MAE and RMSE against a baseline |
| Purchase prediction | Compare Logistic Regression, Random Forest and boosted-tree classification | Precision, recall, calibration and business impact |

These are candidate approaches, not universal recommendations. Compare against simple baselines using appropriate validation data.

## 9.8 Delivery lifecycle and production considerations

For a ShopSphere fraud solution:
1. **Requirements:** define fraud goals and acceptable false positives.
2. **Data analysis:** inspect label quality, missing values and class imbalance.
3. **Design:** select baseline and candidate ensemble methods.
4. **Development:** train and track candidate models.
5. **Testing:** compare models on unseen data and test edge cases.
6. **Deployment:** package and deploy the selected ensemble.
7. **Operations:** monitor quality, drift, latency, availability and resource usage.

Production concerns:
- **Complexity and cost:** ensembles can require more compute, memory and serving time.
- **Explainability:** large ensembles are harder to explain than a small tree; consider appropriate explanation methods and human review for high-impact decisions.
- **Leakage:** validation must be carefully designed; stacking requires leakage-safe out-of-fold predictions or a suitable alternative.
- **Monitoring:** track prediction quality, feature/prediction drift, data quality, latency and cost.
- **Reproducibility:** version data, features, code, configuration and model artefacts.

## 9.9 Common misconceptions

| Misconception | Correct understanding |
|---|---|
| Ensemble means simply using many models | Their outputs must be combined using a defined strategy. |
| More models always improve accuracy | More models can add cost without meaningful improvement. |
| Random Forest is Boosting | Random Forest is based on bagging; trees are generally trained independently. |
| Boosting trains all models independently | Boosting builds models sequentially. |
| Stacking is just majority voting | Stacking uses a meta-model to learn how to combine base predictions. |
| XGBoost is the same as Random Forest | They use different ensemble strategies. |
| Ensembles cannot overfit | Ensembles can overfit too. |

## 9.10 Key takeaways

- Ensemble Learning combines multiple models to produce a final prediction.
- Bagging trains models independently on bootstrap samples; Random Forest is a major example.
- Boosting builds models sequentially; examples include AdaBoost and Gradient Boosting.
- XGBoost is an optimised, regularised gradient-boosting implementation.
- Stacking uses a meta-model to combine base-model predictions.
- Ensembles can improve performance but add complexity and cost.
- Evaluate against baselines on unseen data and monitor the deployed system.

## 9.11 Knowledge check

1. What is Ensemble Learning?
2. Which ensemble technique trains models independently using bootstrap samples?
3. Which algorithm is a famous example of Bagging?
4. How does Boosting generally work?
5. What does AdaBoost adjust during training?
6. What is the main idea of Gradient Boosting?
7. What is XGBoost?
8. What is a meta-model in Stacking?
9. Why does Stacking use out-of-fold predictions?
10. Why should an ensemble be evaluated against baselines on unseen data?

## 9.12 Answers for self-review

1. Combining predictions from multiple models.
2. Bagging.
3. Random Forest.
4. Models are trained sequentially to improve the ensemble.
5. The importance or weights of training examples.
6. Build models to reduce the current ensemble's loss using gradient information.
7. An optimised and regularised gradient-boosting implementation.
8. A model trained to combine predictions from base models.
9. To avoid leakage and overly optimistic training predictions.
10. To verify generalisation and business value; more models do not guarantee better performance.

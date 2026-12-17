# 6. Classification

## 6.1 What is classification?

**Classification is a supervised machine-learning task in which a model learns from labelled historical data to predict the category or class of a new observation.**

Supervised learning means the training examples contain known outcomes. The algorithm learns patterns that help distinguish classes and applies those patterns to new inputs.

Unlike regression, which predicts a numerical target, classification predicts a class label. A classifier may also produce class probabilities or scores before a class is selected.

## 6.2 ShopSphere example: fraud detection

ShopSphere wants to identify potentially fraudulent online transactions. It has historical records:

| Transaction | Amount | Account age | Failed attempts | Actual class |
|---|---:|---:|---:|---|
| T001 | ₹500 | 3 years | 0 | Genuine |
| T002 | ₹45,000 | 2 days | 4 | Fraud |
| T003 | ₹1,200 | 5 years | 0 | Genuine |
| T004 | ₹30,000 | 1 day | 3 | Fraud |
| T005 | ₹800 | 2 years | 0 | Genuine |

The first columns are possible input features. The final column is the known label or target.

A trained model might classify a new transaction as Fraud and estimate a fraud probability of 82%. This is illustrative, not an output from a model trained in this lesson. A probability is not a guarantee and may need calibration assessment.

## 6.3 Core terminology

| Term | Meaning | ShopSphere example |
|---|---|---|
| Features | Inputs used by the model | Amount, account age, failed attempts |
| Label / target | Correct category in training data | Fraud or Genuine |
| Training data | Historical labelled examples | Previous transactions |
| Algorithm | Learning method | Decision Tree, Logistic Regression |
| Model | Learned patterns after training | Fraud detection model |
| Prediction | Output for a new case | Fraud |
| Class | One possible category | Fraud or Genuine |

Features go into the model; the model predicts a class. A numeric field can be a feature rather than the target. The target is what the model is asked to predict.

## 6.4 Types of classification

### Binary classification

Predicts one of two classes.

Examples:
- Fraud / Genuine.
- Purchase / No purchase.
- Spam / Not spam.
- Delayed / On time.

### Multiclass classification

Predicts one class from three or more mutually exclusive classes.

ShopSphere examples:
- Review sentiment: Positive, Neutral, Negative.
- Product category: Electronics, Clothing, Groceries, Furniture.
- Support ticket priority: Low, Medium, High, Critical.

### Multilabel classification

One observation can receive more than one label at the same time.

For example, the review “The phone has an excellent camera, but the battery life is disappointing” could receive both Positive-Camera and Negative-Battery labels.

**Distinction:** multiclass generally selects one class from several alternatives; multilabel can assign several labels to the same example.

## 6.5 How classification works

1. **Collect labelled data:** gather past transactions with known fraud or genuine outcomes.
2. **Prepare features:** select relevant information, such as amount, account age, device signals and failed attempts.
3. **Train:** the algorithm learns patterns that distinguish the classes.
4. **Evaluate:** compare predictions with known labels in data not used for training.
5. **Predict:** apply the trained model to a new transaction.
6. **Apply business policy:** approve, reject, or send the transaction for manual review according to risk policy.

A model prediction and a business action are not necessarily the same. A high-risk prediction may trigger additional verification rather than automatic rejection.

## 6.6 Probabilities and decision thresholds

A binary classifier may estimate:
- Probability of Fraud: 0.82.
- Probability of Genuine: 0.18.

If the fraud threshold is 0.70, the case is assigned to Fraud under that decision rule. If the threshold is 0.90, the same score would not cross the threshold.

| Fraud probability | Threshold | Predicted class |
|---:|---:|---|
| 82% | 70% | Fraud |
| 82% | 90% | Genuine |
| 55% | 50% | Fraud |
| 55% | 60% | Genuine |

A lower fraud threshold can catch more fraud but may flag more genuine customers. A higher threshold can reduce false alarms but may miss more fraud. Threshold choice should reflect business costs and risk appetite.

A model's probability is not automatically a perfectly calibrated real-world probability. Calibration must be evaluated separately.

## 6.7 Confusion matrix

A confusion matrix compares actual classes with predicted classes. Suppose ShopSphere evaluates its model on 100 transactions:

| | Actual Fraud | Actual Genuine |
|---|---:|---:|
| Predicted Fraud | 30 | 10 |
| Predicted Genuine | 5 | 55 |

With Fraud defined as the positive class:

- **True Positive (TP) = 30:** actual fraud correctly predicted as fraud.
- **False Positive (FP) = 10:** genuine transaction incorrectly flagged as fraud.
- **False Negative (FN) = 5:** actual fraud incorrectly predicted as genuine.
- **True Negative (TN) = 55:** genuine transaction correctly predicted as genuine.

Memory aid:
- True means the prediction is correct; False means it is incorrect.
- Positive means the model predicted the positive class; Negative means it predicted the negative class.

## 6.8 Classification evaluation metrics

### Accuracy

Fraction of all predictions that are correct.

```text
Accuracy = (TP + TN) / (TP + TN + FP + FN)
         = (30 + 55) / 100
         = 85%
```

### Precision

Of all transactions predicted as fraud, how many were actually fraud?

```text
Precision = TP / (TP + FP)
          = 30 / 40
          = 75%
```

High precision means fewer genuine customers are incorrectly flagged.

### Recall

Of all actual fraudulent transactions, how many did the model identify?

```text
Recall = TP / (TP + FN)
       = 30 / 35
       ≈ 85.71%
```

High recall means fewer fraudulent transactions are missed.

### F1-score

The harmonic mean of precision and recall.

```text
F1 = 2 × (Precision × Recall) / (Precision + Recall)
   ≈ 80%
```

### Choosing metrics

| Business concern | Metric to consider |
|---|---|
| Avoid wrongly flagging genuine customers | Precision |
| Catch as many fraudulent transactions as possible | Recall |
| Balance precision and recall | F1-score |
| Overall correctness is meaningful | Accuracy |

Accuracy can mislead when classes are imbalanced. If only 1% of transactions are fraudulent, a model predicting every transaction as genuine can achieve 99% accuracy while detecting no fraud.

Other useful evaluation tools include ROC curves, AUC, and precision-recall curves. Metric selection should reflect the class distribution and the business cost of different errors.

## 6.9 Classification vs regression

| Dimension | Regression | Classification |
|---|---|---|
| Output | Numerical value | Category or class |
| Example | Delivery time: 8 hours | Delivery: Delayed |
| Target | Numerical quantity | Class label |
| Common metrics | MAE, MSE, RMSE, R² | Accuracy, Precision, Recall, F1 |
| Example algorithm | Linear Regression | Logistic Regression, Decision Tree |

The business domain can be the same. “How many hours will delivery take?” is regression; “Will delivery be delayed?” is classification.

**Important:** Logistic Regression has “Regression” in its name but is commonly used for classification. We will explain this in the algorithm-focused lesson.

## 6.10 Classification in the delivery lifecycle

For a ShopSphere fraud-detection solution:

1. **Requirements:** define fraud, intended users, business objective and acceptable risk.
2. **Data analysis:** assess label quality, class imbalance, missing values and feature quality.
3. **Design:** select an approach, define thresholds and specify how the application consumes predictions.
4. **Development:** prepare features, train the model and integrate it with transaction processing.
5. **Testing:** evaluate precision, recall, false positives, false negatives, edge cases and integration behaviour.
6. **Deployment:** release safely with versioning, monitoring and rollback.
7. **Operations:** monitor fraud patterns, model performance, drift, customer impact and review workload.

Production questions include:
- Are historical fraud labels accurate?
- Is there data leakage from information unavailable at prediction time?
- Does performance vary across transaction types or customer groups?
- What happens if the model service is unavailable?
- Can a customer challenge or review an incorrect decision?
- Who owns the threshold and risk policy?

A technically accurate model can still create a poor business outcome if these questions are ignored.

## 6.11 Common misunderstandings

| Misunderstanding | Correct understanding |
|---|---|
| Classification predicts numbers | Its primary output is a category; it may also produce class probabilities. |
| Classification always has two classes | It can be binary, multiclass or multilabel. |
| A 90% probability guarantees correctness | It is a model estimate, not a guarantee. |
| Accuracy is always enough | Imbalanced classes and different error costs require additional metrics. |
| Prediction and business action are identical | Business policy may approve, reject or route a prediction for review. |
| Multiclass and multilabel are the same | Multiclass generally selects one class; multilabel permits several labels. |

## 6.12 Key takeaways

- Classification is a supervised learning task that predicts a class label.
- Training examples contain features and known labels.
- Classification can be binary, multiclass or multilabel.
- A probability or score may be converted to a class using a decision threshold.
- Confusion matrices reveal true positives, false positives, false negatives and true negatives.
- Precision, recall, F1 and accuracy measure different aspects of performance.
- Model predictions should feed a carefully designed business policy.
- Production readiness also depends on label quality, leakage prevention, monitoring, fairness and operational fallbacks.

## 6.13 Knowledge check

1. ShopSphere predicts whether a transaction is fraudulent or genuine. What type of classification is this?
2. A product review can be tagged as both “camera quality” and “battery issue”. What type is this?
3. What does a False Negative mean in fraud detection?
4. Which metric asks: of all transactions predicted as fraud, how many were actually fraud?
5. Which metric is especially important when ShopSphere wants to catch as many fraudulent transactions as possible?
6. Why can accuracy be misleading when fraud is rare?
7. What is the difference between a classification prediction and a business action?

## 6.14 Answers for self-review

1. Binary classification: there are two possible classes.
2. Multilabel classification: one review can receive multiple labels.
3. Actual fraud incorrectly predicted as genuine.
4. Precision.
5. Recall.
6. A model can predict the majority class every time and still achieve high accuracy while missing the minority class.
7. A business action applies policy to the model's prediction; for example, a high-risk case may be sent for review rather than automatically rejected.

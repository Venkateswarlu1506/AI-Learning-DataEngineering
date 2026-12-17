# Assignment 01 — AI and Machine Learning Foundations

**Type:** Self-paced practical assignment  
**Deadline:** No deadline — complete whenever you have time  
**Level:** Beginner to intermediate  
**Scenario:** ShopSphere e-commerce  
**Suggested effort:** 4–6 hours (flexible; this is only an estimate)  
**Total marks:** 100

---

## 1. Purpose

This assignment consolidates the ten AI and Machine Learning foundation lessons. You will act as an AI/ML delivery practitioner helping ShopSphere identify suitable machine learning solutions for business problems.

The goal is not to memorise definitions. Demonstrate that you can:
- Translate business needs into ML problem types.
- Identify suitable data, features and targets.
- Select and justify candidate algorithms.
- Understand model evaluation and common risks.
- Design a responsible path from experimentation to production.

You do not need to build or train a model or write code to complete the core assignment. Focus on clear reasoning and practical design. An optional coding extension is included at the end.

## 2. Business scenario — ShopSphere

ShopSphere is an online retail company. It sells electronics, clothing, home products and accessories.

The business has the following challenges:

1. **Delivery estimation:** Customers want a reliable estimate of how many hours an order will take to arrive.
2. **Fraud detection:** The payment team wants to identify suspicious transactions before fulfilment.
3. **Customer segmentation:** The marketing team wants to understand different customer behaviours and create useful segments.
4. **Purchase prediction:** The product team wants to estimate whether a customer is likely to purchase after browsing.
5. **Sales forecasting:** Operations wants to estimate future product demand to plan inventory.

ShopSphere has historical data that may include:
- Customer ID and account creation date.
- Website visits and product views.
- Cart additions and checkout events.
- Order date, order value and product category.
- Payment method and transaction amount.
- Failed login or payment attempts.
- Delivery distance, package weight and delivery duration.
- Product returns, refunds and customer complaints.
- Historical fraud investigation outcomes, where available.

Assume data availability and quality have not yet been verified. Do not assume that every field is reliable, legally usable or available at prediction time.

## 3. Assignment tasks

### Task 1 — AI, ML and the problem landscape (10 marks)

Answer in your own words:

1. Explain the difference between Artificial Intelligence, Machine Learning, Deep Learning and Generative AI.
2. Give one example of a rule-based solution at ShopSphere that does not require ML.
3. Explain why automating a business process does not automatically make it an AI solution.
4. For each of the five business challenges, state whether ML is potentially useful and briefly explain why.

**Expected output:** Approximately 300–500 words.

### Task 2 — Translate business problems into ML tasks (15 marks)

For each of the five ShopSphere challenges, complete the following table.

| Business problem | ML task | Supervised or unsupervised? | Example output |
|---|---|---|---|
| Delivery estimation | Your answer | Your answer | Your answer |
| Fraud detection | Your answer | Your answer | Your answer |
| Customer segmentation | Your answer | Your answer | Your answer |
| Purchase prediction | Your answer | Your answer | Your answer |
| Sales forecasting | Your answer | Your answer | Your answer |

Then answer:

1. Which use cases need labelled historical outcomes?
2. Which use case can begin with unlabelled customer data?
3. Why is customer segmentation not the same as classification?
4. What additional considerations apply to sales forecasting, given that the data has a time dimension?

**Expected output:** Completed table and approximately 200–300 words.

### Task 3 — Data, features and labels (10 marks)

Choose **fraud detection** and **delivery estimation**.

For each use case:

1. Identify at least five potential input features.
2. Identify the target/label.
3. Explain how historical records could be used for training.
4. Identify two possible data-quality problems.
5. Identify one example of data leakage that the team must avoid.

Use this template:

| Item | Fraud detection | Delivery estimation |
|---|---|---|
| Business objective | | |
| Features | | |
| Target / label | | |
| Data-quality risks | | |
| Possible leakage | | |

**Important:** A feature must be available at the time the prediction is made. For example, actual delivery duration cannot be used as an input when predicting delivery time before the delivery has happened.

### Task 4 — Algorithm selection and justification (15 marks)

Select an appropriate candidate algorithm or approach for each use case.

Consider:
- Linear Regression
- Logistic Regression
- Decision Tree
- K-Means
- Hierarchical Clustering
- DBSCAN
- Random Forest
- Gradient Boosting / XGBoost

Complete:

| Use case | Candidate algorithm | Why is it suitable? | One limitation or risk |
|---|---|---|---|
| Delivery estimation | | | |
| Fraud detection | | | |
| Customer segmentation | | | |
| Purchase prediction | | | |
| Sales forecasting | | | |

Then answer:

1. Why might Linear Regression be a reasonable baseline for delivery estimation?
2. Why is Logistic Regression used for classification despite its name?
3. When might a Decision Tree be preferred over a more complex ensemble?
4. Why should the team compare multiple candidates rather than select an algorithm based only on popularity?

For sales forecasting, you may propose a time-series forecasting approach rather than forcing the problem into one of the listed algorithms. Explain your choice.

### Task 5 — Ensemble Learning (10 marks)

ShopSphere builds three fraud detection models: a Decision Tree, a Random Forest and an XGBoost classifier.

Answer:

1. Explain Bagging using Random Forest as the example.
2. Explain Boosting using XGBoost as the example.
3. Explain Stacking and the role of a meta-model.
4. What is the key difference between Bagging and Boosting?
5. Why can an ensemble still overfit or fail to generalise?
6. Give one reason why ShopSphere might choose a single Decision Tree instead of an ensemble.

### Task 6 — Model evaluation and business trade-offs (15 marks)

A fraud classifier is evaluated on 100 transactions:

- True Positives (TP) = 30
- False Positives (FP) = 10
- False Negatives (FN) = 5
- True Negatives (TN) = 55

Answer:

1. Calculate accuracy.
2. Calculate precision.
3. Calculate recall.
4. Explain what a false positive means for ShopSphere.
5. Explain what a false negative means for ShopSphere.
6. If ShopSphere wants to catch more fraud, which metric should it pay particular attention to?
7. Why might increasing recall also increase false positives?
8. Explain why accuracy alone can be misleading when fraud is rare.

Use these formulas:

```text
Accuracy  = (TP + TN) / (TP + FP + FN + TN)
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
```

For delivery estimation, explain why MAE or RMSE could be useful and what a prediction error of 2 hours means to the customer.

### Task 7 — Model quality, validation and responsible delivery (10 marks)

Answer:

1. Explain overfitting and underfitting in the context of ShopSphere.
2. Describe the purpose of training, validation and test datasets.
3. Explain why a model should be evaluated on data that was not used to train it.
4. Give two examples of data leakage.
5. Identify two privacy, fairness or governance risks in customer or fraud modelling.
6. Explain what model drift means and give one ShopSphere example.

### Task 8 — Production delivery plan (10 marks)

Create a high-level TDLC delivery plan for the fraud detection use case.

Include at least one activity under each stage:

| TDLC stage | Your planned activity |
|---|---|
| Requirements | |
| Data analysis | |
| Solution design | |
| Development | |
| Testing | |
| Deployment | |
| Operations and monitoring | |

Also identify:
- One production integration point.
- One monitoring metric.
- One rollback or incident response consideration.
- One way to keep the solution reproducible.

## 4. Final recommendation (5 marks)

Write a short recommendation to ShopSphere's technology and business leaders.

Your recommendation must:
- Identify which use case you would prioritise first and why.
- State the data or business assumptions that must be validated.
- Name a candidate ML approach.
- State how you would measure success.
- Mention one important risk and how you would manage it.

**Expected output:** Approximately 200–300 words.

---

## 5. Submission checklist

Before considering the assignment complete, check that you have:

- [ ] Answered all eight tasks and the final recommendation.
- [ ] Distinguished regression, classification and clustering correctly.
- [ ] Identified sensible features and targets.
- [ ] Justified algorithms rather than simply naming them.
- [ ] Calculated the fraud evaluation metrics.
- [ ] Explained validation, leakage and overfitting.
- [ ] Included a TDLC delivery plan.
- [ ] Reviewed your answers for clarity and practical reasoning.

## 6. Marking rubric

| Area | Marks |
|---|---:|
| AI/ML fundamentals and problem understanding | 10 |
| ML task identification | 15 |
| Features, labels and data reasoning | 10 |
| Algorithm selection and justification | 15 |
| Ensemble Learning | 10 |
| Evaluation calculations and trade-offs | 15 |
| Validation, risks and responsible delivery | 10 |
| TDLC production plan | 10 |
| Final recommendation | 5 |
| **Total** | **100** |

### General performance guide

| Score | Interpretation |
|---|---|
| 85–100 | Strong understanding and practical reasoning |
| 70–84 | Good foundation; review a few concepts |
| 55–69 | Developing understanding; revisit weaker areas |
| Below 55 | Revisit the relevant lessons and attempt again |

The score is a learning aid, not a formal certification or employment assessment. Clear reasoning matters more than using advanced terminology.

## 7. Optional practical extension (not included in the 100 marks)

If you want hands-on practice later:

1. Find or create a small, suitable tabular dataset.
2. Define a supervised prediction problem.
3. Split data into training and test sets (and use validation or cross-validation for model selection).
4. Train a simple baseline model.
5. Compare it with a Decision Tree or Random Forest.
6. Evaluate using metrics appropriate to the target.
7. Document limitations, leakage risks and what you would monitor in production.

Do not use real customer personal data unless you have appropriate authorisation, safeguards and a legitimate basis to process it.

## 8. How to complete this assignment later

There is no need to finish it in one sitting.

1. Open the [submission template](./submission-template.md).
2. Make your own copy in your working branch or local workspace.
3. Write your answers under the matching task headings.
4. Save your work as `submission.md` in your own assignment workspace or branch.
5. When you are ready, share the completed file or its GitHub link for review.

You can ask for feedback task by task if you prefer. You do not need to wait until every answer is complete.

## 9. Learning references

Use the [AI and Machine Learning lesson index](../phase-1-genai-for-delivery-practitioners/level-1-foundations/01-ai-and-machine-learning/README.md) to revisit any concept.

**Take your time. The purpose is durable understanding, not speed.**

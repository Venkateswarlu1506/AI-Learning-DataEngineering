# 10. AI and Machine Learning — Summary, Key Takeaways and Knowledge Consolidation

## 10.1 The AI and ML landscape

- **Artificial Intelligence (AI):** the broader field of building systems that perform tasks associated with human intelligence.
- **Machine Learning (ML):** a subset of AI in which systems learn patterns from data.
- **Deep Learning:** a subset of ML using multi-layer neural networks.
- **Generative AI:** systems that generate new content; many modern systems use deep learning.

This is a conceptual relationship, not a claim that every AI system learns or that Generative AI is a separate layer containing all deep learning.

## 10.2 Machine learning fundamentals

| Term | Meaning | ShopSphere example |
|---|---|---|
| Data | Information used by a model | Historical orders |
| Feature | Input variable | Customer visits |
| Label / target | Known outcome to predict | Purchased or not |
| Algorithm | Learning method | Decision Tree |
| Model | Learned result of training | Trained purchase predictor |
| Training | Learning from examples | Learning from past orders |
| Prediction | Output for new input | Purchase probability |
| Evaluation | Measuring performance | Precision, recall, MAE |

Typical lifecycle:
1. Define the problem.
2. Collect and prepare data.
3. Select features and an algorithm.
4. Train a model.
5. Evaluate on suitable unseen data.
6. Deploy for predictions.
7. Monitor performance and improve.

## 10.3 Supervised vs unsupervised learning

| Dimension | Supervised | Unsupervised |
|---|---|---|
| Training data | Labelled examples | No predefined target labels |
| Objective | Predict a known target | Discover patterns or structure |
| Examples | Regression, classification | Clustering |
| ShopSphere use | Fraud prediction | Customer segmentation |

Supervised learning does not mean a human must approve every prediction. Unsupervised learning can still involve human interpretation of discovered patterns.

## 10.4 Regression, classification and clustering

- **Regression:** predicts a numerical value, such as delivery hours, sales or demand.
- **Classification:** predicts a predefined category, such as Fraud/Genuine or Purchase/No purchase.
- **Clustering:** discovers groups of similar examples without predefined group labels.

Classification predicts predefined classes; clustering discovers groups.

## 10.5 Algorithms covered

| Algorithm | Learning type | Main task | ShopSphere example |
|---|---|---|---|
| Linear Regression | Supervised | Regression | Predict delivery hours |
| Logistic Regression | Supervised | Classification | Predict purchase probability |
| Decision Tree | Supervised | Regression or classification | Predict fraud or delivery time |
| K-Means | Unsupervised | Clustering | Customer segmentation |
| Hierarchical Clustering | Unsupervised | Clustering | Explore customer groups |
| DBSCAN | Unsupervised | Density-based clustering | Discover dense groups and noise |
| Random Forest | Supervised ensemble | Regression or classification | Fraud detection |
| AdaBoost | Supervised ensemble | Commonly classification; variants support regression | Improve fraud predictions |
| Gradient Boosting | Supervised ensemble | Regression or classification | Predict delivery delays |
| XGBoost | Supervised ensemble | Regression or classification | Purchase prediction |

Memory aids:
- Linear Regression: line and numerical prediction.
- Logistic Regression: probability-based classification.
- Decision Tree: questions and branches.
- K-Means: clusters around centroids.
- Hierarchical: nested grouping.
- DBSCAN: density-based groups and noise.
- Random Forest: many varied trees.
- Boosting: sequential improvement.
- Stacking: a meta-model combines predictions.

## 10.6 Model evaluation

### Regression metrics

| Metric | Meaning |
|---|---|
| MAE | Average absolute prediction error |
| MSE | Average squared prediction error |
| RMSE | Square root of MSE |
| R² | Variation explained relative to a baseline |

Example: if actual delivery time is 10 hours and prediction is 8 hours, absolute error is 2 hours.

### Classification metrics

| Metric | Meaning |
|---|---|
| Accuracy | Fraction of all predictions that are correct |
| Precision | Of predicted positives, how many are actually positive? |
| Recall | Of actual positives, how many were identified? |
| F1-score | Harmonic mean of precision and recall |
| ROC-AUC | Measures ranking/discrimination across thresholds |
| PR-AUC | Summarises precision-recall performance across thresholds |

For a fraud classifier with TP=30, FP=10, FN=5 and TN=55:
- Accuracy = (30+55)/100 = 85%.
- Precision = 30/(30+10) = 75%.
- Recall = 30/(30+5) ≈ 85.71%.

Accuracy can be misleading on imbalanced data. A model that predicts every transaction as genuine when 99% are genuine can reach 99% accuracy while detecting no fraud.

## 10.7 Overfitting, underfitting and generalisation

- **Overfitting:** learns training-specific details and performs poorly on unseen data.
- **Underfitting:** fails to learn important patterns and performs poorly even on training data.
- **Good generalisation:** learns useful patterns that transfer to unseen examples.

Ways to control overfitting:
- Use appropriate training, validation and test datasets.
- Apply regularisation.
- Limit Decision Tree depth and prune.
- Tune hyperparameters using validation or cross-validation.
- Use appropriate feature selection.
- Collect representative, high-quality data.

The goal is reliable prediction on new data, not memorisation of historical records.

## 10.8 Choosing an algorithm from a business problem

| Business requirement | ML problem | Candidate approaches |
|---|---|---|
| Predict delivery time | Regression | Linear Regression, Random Forest Regressor |
| Predict fraud | Classification | Logistic Regression, Decision Tree, XGBoost |
| Predict customer purchase | Classification | Logistic Regression, Random Forest |
| Segment customers | Clustering | K-Means, Hierarchical Clustering |
| Identify unusual customer patterns | Anomaly detection / exploration | DBSCAN or specialised anomaly detection |
| Predict monthly sales | Regression / time-series forecasting | Regression or dedicated forecasting methods |

These are candidate approaches, not automatic selections. Compare them against baselines using suitable validation data, business metrics, operational constraints, latency, cost and interpretability.

A simplified decision guide:
1. If there is a known target label, consider supervised learning.
2. If the target is numerical, consider regression.
3. If the target is categorical, consider classification.
4. If there are no predefined target labels and the goal is to discover groups, consider clustering.

Some problems need other methods such as time-series forecasting, anomaly detection, reinforcement learning or self-supervised learning.

## 10.9 Connecting ML to the TDLC

For a ShopSphere fraud detection project:

| TDLC stage | Activity |
|---|---|
| Requirements | Define fraud, business outcomes and acceptable false positives |
| Data analysis | Identify transaction sources, labels and data quality |
| Solution design | Select algorithms, features, architecture and interfaces |
| Development | Build pipelines, train models and integrate services |
| Testing | Validate metrics, data quality, security and integration |
| Deployment | Release model and application integration |
| Operations | Monitor quality, drift, latency, cost and incidents |

Production considerations:
- Data quality, lineage and governance.
- Feature consistency between training and inference.
- Data leakage prevention.
- Model versioning and reproducibility.
- Security, privacy and access control.
- Monitoring and model drift.
- Rollback and incident management.
- Cost and latency.

A model that works in a notebook is not automatically production-ready.

## 10.10 Important confusion areas

| Confusion | Correct distinction |
|---|---|
| AI vs ML | AI is broader; ML learns patterns from data. |
| Algorithm vs model | Algorithm is the learning method; model is the trained result. |
| Feature vs label | Feature is an input; label is the known target. |
| Regression vs classification | Numerical prediction vs category prediction. |
| Classification vs clustering | Predefined classes vs discovered groups. |
| Linear vs Logistic Regression | Numerical prediction vs class probabilities. |
| Decision Tree vs Random Forest | One tree vs an ensemble of trees. |
| Bagging vs Boosting | Independent models vs sequential improvement. |
| Boosting vs Stacking | Sequential corrections vs meta-model combination. |
| Training vs testing | Learning patterns vs evaluating generalisation. |
| Accuracy vs precision vs recall | Overall correctness vs positive prediction quality vs positive-case coverage. |
| Correlation vs causation | Association does not prove cause and effect. |

## 10.11 Recommended revision priorities

Spend extra time practising:
1. Classification metrics, confusion matrix and class imbalance.
2. Clustering versus classification and interpretation of clusters.
3. Logistic Regression, probabilities and thresholds.
4. Bagging, Boosting and Stacking differences.
5. Overfitting, validation and data leakage.
6. Translating business requirements into ML tasks and evaluation criteria.

## 10.12 Final knowledge check

1. Which statement correctly describes the relationship between AI and ML?
2. In a purchase prediction dataset, what is Purchased: Yes/No?
3. Predicting delivery time in hours is which ML task?
4. Grouping customers without predefined labels is which approach?
5. Logistic Regression is commonly used for which task?
6. Which algorithm can perform both regression and classification?
7. Which algorithm is a major example of Bagging?
8. Which ensemble approach builds models sequentially?
9. Which metric measures the proportion of actual fraud cases identified?
10. Why can accuracy be misleading on imbalanced data?
11. What is data leakage?
12. What is the purpose of a test dataset?

## 10.13 Answers for self-review

1. ML is a subset of AI.
2. Label / target.
3. Regression.
4. Clustering.
5. Classification.
6. Decision Tree.
7. Random Forest.
8. Boosting.
9. Recall.
10. A majority-class predictor may have high accuracy while missing the minority class.
11. Using information unavailable at prediction time during training or evaluation.
12. Evaluating generalisation on unseen examples, kept separate from model training and selection.

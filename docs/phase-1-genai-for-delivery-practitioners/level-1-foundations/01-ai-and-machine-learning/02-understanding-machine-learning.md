# 2. Understanding Machine Learning

## Core idea

**Machine Learning (ML)** builds systems that learn patterns from examples and use those patterns to make predictions or decisions on new data.

Instead of writing a separate instruction for every possible situation, engineers choose a learning method and provide relevant data. Training produces a model.

## Traditional programming versus ML

```text
Traditional programming:
Input data + explicitly written rules -> Output

Machine learning:
Historical examples + learning algorithm -> Trained model
New input + trained model -> Prediction
```

ML does not remove engineering work. People still define the problem, prepare data, select an approach, evaluate results, and operate the system.

## ShopSphere example: purchase prediction

Suppose ShopSphere wants to estimate whether a visitor will purchase during a session.

| Feature | Example value |
|---|---:|
| Pages visited | 8 |
| Products viewed | 5 |
| Items added to cart | 2 |
| Previous purchases | 3 |
| Purchased? (label) | Yes |

Important terms:

- **Data:** recorded observations.
- **Feature:** an input variable used by a model.
- **Label/target:** the known outcome the model is trained to predict in supervised learning.
- **Algorithm:** the learning procedure, such as a decision tree or logistic regression.
- **Model:** the learned result produced by training.
- **Prediction:** the model output for a new input.

The values above are illustrative, not the output of a real trained model.

## Basic ML lifecycle

1. Define the business problem and target.
2. Collect relevant historical data.
3. Prepare data: handle missing values, duplicates, inconsistent formats, leakage, and unsuitable features.
4. Choose a learning task and algorithm.
5. Train the model.
6. Evaluate it on data not used to fit it.
7. Deploy it into an application or workflow.
8. Monitor quality, data changes, latency, cost, and business outcomes.

## Training, validation, and test data

- **Training set:** used to fit the model.
- **Validation set:** used during development to compare approaches and tune settings.
- **Test set:** held back for final evaluation.

An 80/20 train/test split is a teaching example, not a universal rule. The right strategy depends on data volume, class balance, and time ordering. For time-dependent predictions, chronological evaluation may be more appropriate than a random split.

## Generalisation: overfitting and underfitting

- **Overfitting:** the model learns training examples too specifically, including noise, and performs poorly on new data.
- **Underfitting:** the model is too simple or insufficiently trained to capture important patterns, and performs poorly even on training data.

The objective is to generalise to relevant future cases, not memorise historical records.

## Algorithm, model, and prediction

| Term | Meaning |
|---|---|
| Algorithm | Method used to learn patterns |
| Training | Process of fitting the method to data |
| Model | Learned result |
| Prediction | Output for a particular new input |

For example, Logistic Regression is an algorithm; the fitted parameters form a model; the estimated purchase probability for a visitor is a prediction.

## Connection to the delivery lifecycle

- **Requirements:** define the decision and measurable outcome.
- **Data analysis:** check availability, quality, lineage, privacy, and representativeness.
- **Design/development:** build the pipeline and model integration.
- **Testing:** validate data, model performance, edge cases, security, and application behaviour.
- **Deployment:** release safely with versioning and rollback.
- **Operations:** monitor quality, drift, latency, cost, and business impact.

## Key takeaways

- ML learns patterns from examples.
- Features are inputs; a label is the known target in supervised learning.
- An algorithm is the learning method; a model is the learned result.
- Evaluation must use data not used to fit the model.
- Good training performance alone does not prove production readiness.
- ML is an end-to-end data and software lifecycle, not just algorithm selection.

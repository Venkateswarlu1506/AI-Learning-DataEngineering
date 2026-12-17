# 4. Supervised and Unsupervised Learning

## The key distinction: are known answers available?

- **Supervised learning** uses examples that include a known target or label.
- **Unsupervised learning** uses data without a supplied target label and looks for structure or patterns.

The choice depends on the business question and available data.

## Supervised learning

Each training example contains input features and a known target.

ShopSphere example:

| Visits | Products viewed | Added to cart | Purchased? |
|---:|---:|---:|---|
| 3 | 2 | 0 | No |
| 8 | 5 | 2 | Yes |
| 1 | 1 | 0 | No |

The model learns a relationship between features and the known outcome.

### Regression

Predicts a numerical quantity, usually a continuous value.

Examples: delivery time in hours, next week's sales revenue, or expected order value.

**Memory cue: Regression predicts a number.**

### Classification

Predicts a class or category.

Examples: fraudulent or genuine transaction, purchase or no purchase, positive/neutral/negative sentiment, or delayed/on-time delivery.

**Memory cue: Classification predicts a class.**

## Unsupervised learning

The dataset has no supplied target label for the task. The algorithm looks for structure, similarity, or relationships.

ShopSphere might provide average monthly spend, order frequency, basket size, discount usage, and browsing frequency. A clustering algorithm may discover groups of customers with similar behaviour. The algorithm assigns groups; business experts interpret and name them.

### Clustering

Groups similar observations together. Examples include K-Means, hierarchical clustering, and DBSCAN.

### Association rule learning

Finds items or events that frequently occur together. For example, customers who buy a laptop may also often buy a laptop bag. Apriori is a classic algorithm for discovering association rules.

An association does not prove causation.

### Dimensionality reduction

Represents data using fewer variables while retaining useful information. Principal Component Analysis (PCA) is a common technique.

## Comparison

| Aspect | Supervised | Unsupervised |
|---|---|---|
| Training target | Known label/value | No target label supplied |
| Main goal | Predict a target | Discover structure or relationships |
| Typical output | Number or class | Groups, associations, compressed representation |
| Example | Predict delivery duration | Discover customer segments |
| Common methods | Linear Regression, Logistic Regression, Decision Trees | K-Means, hierarchical clustering, Apriori, PCA |

## Related approaches

- **Semi-supervised learning:** uses a relatively small labelled dataset with a larger unlabelled dataset. ShopSphere might have a small set of manually tagged reviews and many unlabelled reviews.
- **Self-supervised learning:** derives training targets from the data itself. It is important in training many foundation models; for example, a language model can learn by predicting a missing or next token.

## Common misunderstandings

- **“Supervised means a human watches every prediction.”** No. It means known target labels are supplied in training examples.
- **“Unsupervised means no human is involved.”** No. People select data and methods, evaluate results, and interpret patterns.
- **“Classification and clustering are the same.”** No. Classification predicts among known classes; clustering discovers groups.
- **“Unlabelled data is useless.”** No. It can reveal structure and support semi-supervised or self-supervised learning.
- **“A cluster automatically has business meaning.”** Not necessarily. People must interpret and validate its usefulness.

## Choosing an approach for a delivery use case

Ask:
1. Is the desired output a number, a known category, or a newly discovered grouping?
2. Do historical examples have reliable target labels?
3. Is the goal prediction or discovery?
4. How will the output be evaluated?
5. Can the result support a real business decision?

Examples:
- Predict delivery duration → supervised regression.
- Predict whether an order is fraudulent → supervised classification.
- Discover customer segments without predefined groups → unsupervised clustering.
- Discover products often purchased together → association rule learning.

## Key takeaways

- Supervised learning learns from labelled examples.
- Regression predicts a numerical value.
- Classification predicts a category.
- Unsupervised learning explores unlabelled data for patterns.
- Clustering discovers groups; association rules discover co-occurrence relationships.
- Semi-supervised learning combines labelled and unlabelled data; self-supervised learning derives targets from the data itself.

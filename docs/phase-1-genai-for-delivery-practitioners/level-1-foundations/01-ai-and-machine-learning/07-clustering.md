# 7. Clustering

## 7.1 What is clustering?

**Clustering is an unsupervised machine-learning technique that groups similar data points together based on patterns or similarities in their features.**

- **Unsupervised:** training data does not require predefined class labels.
- **Grouping:** the algorithm identifies observations that are similar according to selected features and a similarity or distance measure.
- **Clusters:** the resulting groups of similar observations.

In classification, the model predicts predefined categories. In clustering, the algorithm discovers groupings from data.

## 7.2 ShopSphere example: customer segmentation

ShopSphere has many customers and wants to understand purchasing behaviour for marketing, recommendations, retention and loyalty programmes. It has customer information such as monthly spending, orders per month and website visits.

| Customer | Monthly spend | Orders/month | Website visits |
|---|---:|---:|---:|
| C001 | ₹15,000 | 12 | 35 |
| C002 | ₹14,000 | 10 | 30 |
| C003 | ₹1,000 | 1 | 5 |
| C004 | ₹1,200 | 2 | 6 |
| C005 | ₹8,000 | 7 | 22 |
| C006 | ₹700 | 1 | 3 |

The business has not supplied segment labels. A clustering algorithm can identify groups of customers with similar feature values. After inspecting the results, people might interpret and name the groups “high-value frequent customers”, “regular customers” and “occasional customers”.

These are illustrative segment descriptions, not actual outputs from a trained model. The algorithm discovers mathematical groupings; humans interpret their business meaning.

## 7.3 How clustering works

An algorithm compares observations using selected features and a similarity or distance measure. It then forms groups according to its method.

For example, customers with similar spending and purchase frequency may be grouped together, while customers with very different profiles may fall into other groups.

The algorithm does not understand customer behaviour as a person does. Its notion of similarity depends on the features, preprocessing and distance measure selected.

## 7.4 Important terminology

| Term | Meaning | ShopSphere example |
|---|---|---|
| Data point | One observation | One customer |
| Features | Variables describing an observation | Spend, orders, visits |
| Similarity | How alike two observations are | Similar purchasing behaviour |
| Distance | Numerical measure of difference | Distance between customer profiles |
| Cluster | Group of similar observations | Frequent buyers |
| Centroid | Centre of a cluster in some algorithms | Average profile of a group |
| Outlier | An unusual observation | Customer with unusually high spend |

Feature scales matter. If spending is measured in thousands and visits in tens, distance-based methods may give disproportionate influence to spending. Feature scaling is often important.

## 7.5 Three important clustering algorithms

### K-Means

K-Means partitions data into a specified number of clusters, K.

Broadly, it:
1. Starts with K initial cluster centres (centroids).
2. Assigns each point to its nearest centroid.
3. Recalculates each centroid from its assigned points.
4. Repeats assignment and recalculation until convergence or a stopping condition.

K-Means requires K to be specified in advance. For ShopSphere, we might explore K=3, 4 or 5 customer groups. The best choice needs evaluation; it is not automatically obvious.

### Hierarchical clustering

Hierarchical clustering builds nested groups, often represented as a tree-like diagram called a **dendrogram**.

In agglomerative hierarchical clustering:
1. Start with each point as its own cluster.
2. Find the closest clusters according to a linkage rule.
3. Merge them.
4. Continue until a stopping condition is reached.

A cut through the dendrogram produces a selected number of clusters. This can help explore customer groups at different levels of granularity.

### DBSCAN

DBSCAN stands for **Density-Based Spatial Clustering of Applications with Noise**. It identifies dense regions of points and can mark isolated observations as noise.

It can:
- Discover irregularly shaped clusters.
- Identify outliers/noise.
- Avoid requiring the number of clusters in advance.

It does require parameters such as neighbourhood radius (epsilon) and minimum points. Results can be sensitive to parameter choices and feature scaling.

### Comparison

| Algorithm | Main idea | Must specify number of clusters? |
|---|---|---|
| K-Means | Assign points around centroids | Yes |
| Hierarchical | Build nested groups | Not necessarily; choose a cut level |
| DBSCAN | Find dense regions and separate noise | No |

## 7.6 Choosing the number of clusters

There is no universal correct number of clusters. ShopSphere might explore two, three, five or more segments.

### Elbow method

The elbow method examines how within-cluster variation changes as K increases. Adding clusters generally reduces within-cluster variation. We look for a point where the improvement starts diminishing noticeably—the approximate elbow.

### Silhouette score

The silhouette score compares how well a point fits its own cluster with how close it is to other clusters:
- Near +1: generally well matched to its own cluster.
- Around 0: potentially between clusters.
- Negative: may be closer to another cluster.

These techniques support evaluation but do not automatically identify the best business segmentation. The resulting groups should also be interpretable, stable and actionable.

## 7.7 Clustering vs classification

| Dimension | Classification | Clustering |
|---|---|---|
| Learning type | Supervised | Unsupervised |
| Training labels | Available | Not required |
| Groups | Predefined classes | Discovered groups |
| Objective | Predict a known class | Discover similar observations |
| Example | Predict fraud or genuine | Discover customer segments |
| Common algorithms | Logistic Regression, Decision Tree | K-Means, Hierarchical, DBSCAN |

For classification, ShopSphere could provide historical labels such as High-value, Regular and Occasional, then predict a new customer's class. For clustering, it supplies customer features without those segment labels and asks the algorithm to discover groupings.

The distinction is whether the classes are known beforehand or discovered from the data.

## 7.8 Other applications

| Business problem | What clustering can discover |
|---|---|
| Customer segmentation | Similar purchasing behaviours |
| Product grouping | Products with similar characteristics |
| Delivery analysis | Areas with similar delivery patterns |
| Fraud investigation | Unusual transaction behaviour |
| Support operations | Similar complaint patterns |
| Data exploration | Natural groupings and unusual observations |

Clustering can be useful during exploratory analysis even when the final solution later uses supervised learning.

## 7.9 Clustering in the delivery lifecycle

For a ShopSphere customer segmentation project:

1. **Requirements:** establish why the business needs segments and what decisions they will support.
2. **Data analysis:** identify relevant behaviour features and assess quality, missingness and representativeness.
3. **Design:** choose a clustering method, distance measure, feature selection and scaling approach.
4. **Development:** prepare data, train the algorithm and generate cluster assignments.
5. **Testing:** assess separation, stability, interpretability and business usefulness.
6. **Deployment:** make segment information available to marketing or recommendation systems.
7. **Operations:** monitor changing customer behaviour and whether segments remain useful.

Consider irrelevant or redundant features, outliers, privacy, fairness and feature scaling. Do not assume clusters automatically correspond to meaningful personas.

## 7.10 Common misunderstandings

| Misunderstanding | Correct understanding |
|---|---|
| Clustering requires predefined labels | It discovers groups without requiring class labels. |
| K-Means automatically chooses K | K is generally specified in advance. |
| Every algorithm uses centroids | Hierarchical clustering and DBSCAN work differently. |
| Every point must belong to a useful cluster | DBSCAN can identify noise; other methods may assign every point even when grouping is weak. |
| A cluster is automatically a business segment | People must interpret and validate its business meaning. |
| More clusters always means better segmentation | Too many clusters can add complexity without business value. |

## 7.11 Key takeaways

- Clustering is an unsupervised technique for discovering groups of similar observations.
- Results depend on selected features, scaling and similarity or distance measures.
- K-Means uses centroids and requires K.
- Hierarchical clustering builds nested groups and can be inspected with a dendrogram.
- DBSCAN finds dense regions and can identify noise.
- Elbow and silhouette methods help assess cluster structure, but business usefulness matters too.
- Humans interpret discovered clusters and decide how to use them.

## 7.12 Knowledge check

1. ShopSphere has customer data but no predefined customer categories. It wants to discover similar groups. Which technique should it use?
2. Which algorithm requires us to specify the number of clusters K?
3. What is a centroid in K-Means?
4. Which algorithm can identify dense clusters and mark isolated observations as noise?
5. What is a dendrogram associated with?
6. What is the difference between classification and clustering?
7. Why is feature scaling often important for K-Means?

## 7.13 Answers for self-review

1. Clustering, because it discovers groups without predefined labels.
2. K-Means.
3. The centre of a cluster, typically calculated as the mean of its points.
4. DBSCAN.
5. Hierarchical clustering.
6. Classification predicts predefined classes using labelled data; clustering discovers groups from unlabelled data.
7. Features with larger numerical scales can dominate distance calculations.

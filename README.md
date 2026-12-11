# Customer Segmentation using K-Means Clustering and PCA

An unsupervised learning project that segments mall customers into distinct behavioral groups using K-Means clustering on demographic, income, and spending data, and visualizes the segments in two dimensions with Principal Component Analysis (PCA).

## Objective

Group customers into meaningful segments that could support targeted marketing, and visualize the cluster structure in 2D.

## Dataset

- **Source:** [Kaggle: Mall Customer Segmentation](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Numerical features:** `Age`, `Annual Income`, `Spending Score`
- **Categorical feature:** `Gender`
- **Dropped:** `CustomerID` (non-informative identifier)

## Methodology

### 1. Data Understanding
Identified the numerical and categorical attributes and confirmed there were no missing values.

### 2. Preprocessing
- Dropped `CustomerID`.
- Binary encoded `Gender` (Male = 1, Female = 0).
- Standardized all features with `StandardScaler`, since K-Means and PCA are both sensitive to feature scale.

### 3. Model Development
- **Choosing K:** used the Elbow Method (within-cluster sum of squares, WCSS) to select **K = 5**.
- **Clustering:** trained `KMeans` with K = 5 to assign cluster labels.
- **Dimensionality reduction:** applied `PCA(n_components=2)` to project the data into two dimensions for visualization.

### 4. Visualization
Elbow curve, customer segment distributions, and a 2D PCA projection colored by cluster.

## Results

- **Optimal number of clusters:** 5
- **PCA variance explained:** PC1 = 33.69%, PC2 = 26.23%, **total = 59.92%**

### Segments Identified

| Segment | Profile | Business interpretation |
|---|---|---|
| 1 | High income, high spending | Top-value customers; priority for loyalty programs |
| 2 | High income, low spending | Growth opportunity; potential for targeted offers |
| 3 | Low income, high spending | Enthusiastic spenders; responsive to promotions |
| 4 | Low income, low spending | Price-sensitive customers |
| 5 | Average income, moderate spending | Mainstream baseline customers |

<!-- Add your plots: elbow curve and PCA cluster projection -->

## Key Takeaways

- Combining K-Means with PCA gives both a segmentation and an interpretable 2D picture of it.
- Since the first two components explain about 60% of the variance, the 2D plot is a simplified view and some of the cluster separation is not visible in it.

## Limitations

- **Spherical cluster assumption:** K-Means works best on roughly spherical, similarly sized clusters and may mislabel irregular shapes.
- **Choice of K:** the elbow method is somewhat subjective. The choice of K = 5 was not cross-checked with another metric.
- **Small dataset:** the dataset is small, and the segment labels are interpretations of the cluster profiles, not ground truth.

## Future Work

- Validate K using silhouette score alongside the elbow method.
- Compare K-Means with Hierarchical Clustering and DBSCAN.
- Report cluster centroids in original units (age, income, spending score) to support the segment descriptions.
- Test whether including `Age` and `Gender` changes the segments compared with clustering on income and spending score alone.

## Tech Stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## How to Run

```bash
git clone <repository-url>
cd <repository-folder>
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Download the dataset from the Kaggle link above and place it in the project folder before running the notebook.

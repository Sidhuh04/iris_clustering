# iris_clustering

# Iris Dataset Clustering Analysis

## Project Overview
This project focuses on applying unsupervised machine learning techniques to the Iris dataset using two clustering algorithms: **K-Means Clustering** and **Hierarchical Clustering**.

The objective is to group similar Iris flower samples based on their numerical measurements without using species labels and compare the performance of both clustering algorithms.

## Dataset
- **Dataset:** Iris Dataset
- **Source:** Scikit-learn
- **Total Samples:** 150
- **Total Features:** 4

### Features
1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

The species labels were excluded because this is an unsupervised learning problem.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Plotly
- SciPy
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Preprocessing
- Loaded the Iris dataset using Scikit-learn.
- Converted the dataset into a Pandas DataFrame.
- Excluded species labels.
- Applied StandardScaler for feature scaling.

### 2. K-Means Clustering
- Applied K-Means clustering with 3 clusters.
- Used `random_state=42` and `n_init=10`.
- Predicted cluster labels.
- Visualized clusters using Plotly scatter plots.

### 3. Hierarchical Clustering
- Implemented Agglomerative Clustering.
- Used Euclidean distance and Ward linkage.
- Selected 3 clusters.
- Created a dendrogram using SciPy.
- Visualized clusters using Plotly.

### 4. Model Evaluation
Evaluated both clustering algorithms using the Silhouette Score.

The Silhouette Score measures how well data points fit within their assigned clusters.

- **+1:** Well-separated clusters.
- **0:** Overlapping clusters.
- **-1:** Potentially incorrect cluster assignments.

### 5. Algorithm Comparison
Compared K-Means and Hierarchical Clustering based on their Silhouette Scores to identify which algorithm produces better-separated clusters.

## Results
The clustering algorithms identified three groups based on flower measurements.

The final performance comparison is based on the Silhouette Scores obtained from both algorithms.

## Conclusion
This project demonstrates the application of unsupervised machine learning techniques to the Iris dataset.

Both K-Means and Hierarchical Clustering were implemented and visualized. The Silhouette Score was used to evaluate and compare their clustering performance.

## How to Run the Project

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib plotly scipy jupyter
```

3. Open the Jupyter Notebook.
4. Run all cells sequentially to reproduce the clustering analysis.

## Author
**Sidharth V**


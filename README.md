# Mall Customer Segmentation using K-Means Clustering

## Introduction
This is a mini-project based on K-Means Clustering, an unsupervised machine learning algorithm. The aim is to group mall customers based on their annual income and spending score.

## Dataset
The project uses the Mall Customer Segmentation dataset.

- Total records: 200
- Total columns: 5
- Features used:
  - Annual Income (k$)
  - Spending Score (1-100)

Dataset: [Mall Customer Segmentation – Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Steps
1. Loaded and explored the dataset using Pandas.
2. Visualized the relationship between annual income and spending score.
3. Scaled the selected features using MinMaxScaler.
4. Used the Elbow Method to find a suitable number of clusters.
5. Applied K-Means clustering to group customers.
6. Visualized the clusters and their centroids.
7. Used the Silhouette Score to evaluate the clustering.

## Results
The Elbow Method suggested using 5 clusters.

The clusters represent different types of customers based on their income and spending habits, such as:
- Customers with low income and low spending.
- Customers with low income and high spending.
- Customers with high income and low spending.
- Customers with high income and high spending.
- Customers with average income and spending.

The Silhouette Score was also calculated to check how well the clusters were separated.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Make sure `Mall_Customers.csv` and `KMeans_Clustering.ipynb` are in the same folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `KMeans_Clustering.ipynb` and run all cells.

## Project Files

```text
kmeans-clustering/
│
├── KMeans_Clustering.ipynb
├── Mall_Customers.csv
└── README.md
```

## Conclusion
Through this project, I learned how K-Means clustering works, how to select the number of clusters using the Elbow Method, and how to visualize and interpret the resulting customer groups.
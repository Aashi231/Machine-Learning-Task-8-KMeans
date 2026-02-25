1)Objective

Perform unsupervised learning using K-Means clustering and evaluate cluster quality using the Elbow Method and Silhouette Score.

2)Tools Used

-Python
-NumPy
-Pandas
-Matplotlib
-Scikit-learn

3)Dataset

The Iris dataset was used for clustering.
Labels were not used during training since this is an unsupervised task.

4)Steps Performed

a)Loaded and scaled dataset

b)Applied Elbow Method to determine optimal K

c)Fitted K-Means model

d)Assigned cluster labels

e)Reduced dimensions using PCA for visualization

f)Evaluated clustering using Silhouette Score

5)Results

-Optimal number of clusters: 3
-Clusters visualized using PCA
-Silhouette Score indicates good cluster separation

Conclusion

K-Means successfully grouped similar data points into distinct clusters.
The Elbow Method and Silhouette Score confirmed the effectiveness of the clustering.


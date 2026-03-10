AI Bot Detection using DBSCAN

Overview

Social media platforms increasingly suffer from automated bot accounts that manipulate engagement, spread misinformation, and distort analytics. Traditional detection systems often rely on supervised machine learning models that require labeled datasets. However, obtaining reliable labels for bot behavior is difficult and expensive.
This project proposes an unsupervised anomaly detection approach using the density-based clustering algorithm DBSCAN to identify suspicious user accounts without relying on labeled data.
The system analyzes behavioral and activity features of accounts and groups similar users into clusters. Accounts that do not belong to any dense cluster are identified as noise points, which often correspond to anomalous or automated behavior.
The project is implemented in Python using a Jupyter Notebook and focuses on exploratory data analysis, clustering-based anomaly detection, and cluster visualization.

Problem Statement

Online platforms face several challenges due to automated bot accounts:
Artificial inflation of followers and engagement
Coordinated misinformation campaigns
Spam and promotional automation
Manipulation of recommendation algorithms
Detecting these accounts requires identifying behavior patterns that differ from normal human activity.
Traditional supervised approaches require labeled training data, but bot behavior evolves rapidly. Therefore, unsupervised clustering methods provide a flexible alternative.

Objective

The primary objectives of this project are:
Explore user behavior features from social media datasets.
Apply clustering techniques to detect anomalous patterns.
Compare clustering algorithms and justify the use of DBSCAN.
Visualize cluster structures using dimensionality reduction techniques.
Identify potential bot accounts as outliers or low-density points.

Dataset

The dataset used in this project contains features describing social media account behavior such as:
follower count
following count
tweet or post frequency
engagement metrics
account age
activity patterns

These features are commonly used in research related to bot detection.

Methodology
Data Preprocessing

Data preprocessing includes:

Removing non-numeric attributes
Handling missing values
Feature normalization using standard scaling
Normalization ensures that features with large values do not dominate the clustering process.
Dimensionality Reduction
To visualize clusters in a low-dimensional space, the project uses Principal Component Analysis (PCA).
PCA reduces high-dimensional feature space into two principal components while preserving most of the variance. This allows visual inspection of cluster structures and anomalies.
Clustering with DBSCAN
The main clustering algorithm used is DBSCAN.
DBSCAN groups points based on density connectivity rather than distance from a centroid.

Key parameters:

eps – neighborhood radius
min_samples – minimum number of points to form a dense region
Points that do not belong to any dense region are labeled as noise.

In the context of bot detection:

Dense clusters represent normal user behavior.
Noise points represent abnormal or suspicious activity.

Why DBSCAN Instead of K-Means

A major research decision in this project is choosing DBSCAN over K-Means.

1. Ability to Detect Anomalies

K-Means assigns every data point to a cluster. It cannot identify outliers explicitly.
DBSCAN, on the other hand, labels sparse points as noise (-1).
These noise points are ideal candidates for bot accounts.

2. No Need to Specify Number of Clusters

K-Means requires the number of clusters K to be predefined.
In real-world social networks, the number of user behavior groups is unknown.
DBSCAN automatically discovers clusters based on data density.

3. Detection of Arbitrary Cluster Shapes

K-Means assumes clusters are spherical around centroids.
However, behavioral data in social networks often forms irregular patterns.
DBSCAN can detect clusters of arbitrary shapes, making it more suitable for complex user behavior data.

4. Robustness to Noise

K-Means is highly sensitive to noise and outliers because centroids shift due to extreme points.
DBSCAN is designed to separate noise from meaningful clusters, improving robustness.

5. Density-Based Bot Detection

Bots often behave similarly to each other but differently from humans.
This creates dense micro-clusters or sparse anomalies, which DBSCAN can capture effectively.

Algorithm Workflow

Load dataset
Perform data cleaning and feature selection
Normalize features
Apply DBSCAN clustering
Reduce dimensions with PCA
Visualize clusters
Identify noise points as potential bots

Visualization

Clusters are visualized using PCA components:
Normal users appear in dense clusters
Suspicious users appear as isolated points or small clusters
Noise points represent anomalies detected by DBSCAN

Technologies Used

Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn

Jupyter Notebook

These tools are widely used in the fields of Machine Learning and Data Science.

Results

The DBSCAN clustering approach successfully identifies anomalous accounts by detecting low-density points in the dataset.

Key observations:

Most normal users form dense clusters.
Suspicious accounts appear as isolated points.
Density-based clustering helps distinguish coordinated behavior patterns.

Limitations

Although DBSCAN is effective for anomaly detection, it has some limitations:
Sensitivity to the choice of eps parameter
Difficulty handling datasets with varying densities
Scalability challenges for extremely large datasets
These limitations motivate future improvements such as hierarchical density clustering.

Future Work

Possible extensions of this project include:
Using HDBSCAN for improved density detection
Combining clustering with anomaly detection methods such as Isolation Forest
Integrating real-time social media data streams
Building a web dashboard for interactive bot analysis

Repository Structure
bot-detection-dbscan
│
├── notebook
│   └── bot_detection_dbscan.ipynb
│
├── dataset
│
├── outputs
│
└── README.md

Conclusion

This project demonstrates how density-based clustering can be used for bot detection without requiring labeled datasets. By leveraging DBSCAN, the system identifies anomalies based on behavioral patterns rather than predefined rules.
Such unsupervised approaches are valuable in dynamic environments where malicious behavior evolves rapidly.

Author

Surabi Mondal
Indian Institute of Engineering Science and Technology, Shibpur

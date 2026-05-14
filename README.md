# lab11
# Credit Card Customer Segmentation using K-Means Clustering

## Overview
This lab focuses on customer segmentation using unsupervised machine learning. The goal was to group credit card customers into different clusters based on their financial behavior using the K-Means clustering algorithm.

## Dataset
The dataset used in this lab is `CC_GENERAL.csv`, which contains information about customer balances, purchases, cash advances, credit limits, payments, and other credit card activities.

## Steps Performed

### 1. Importing Libraries
The required Python libraries were imported, including:
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### 2. Loading the Dataset
The dataset was loaded using Pandas and explored using:
- `head()`
- `info()`
- `describe()`

### 3. Data Cleaning
- The `CUST_ID` column was removed because it is only an identifier.
- Missing values in `CREDIT_LIMIT` and `MINIMUM_PAYMENTS` were handled using mean imputation.

### 4. Exploratory Data Analysis (EDA)
Several visualizations were created to better understand the data, including:
- Histograms
- Correlation heatmap
- Scatter plots

### 5. Feature Scaling
The dataset was scaled using `StandardScaler` before applying K-Means clustering because K-Means is sensitive to feature magnitude.

### 6. Applying K-Means Clustering
The Elbow Method and Silhouette Score were used to determine the optimal number of clusters. The selected value for K was 4.

### 7. Cluster Analysis
Customers were grouped into clusters based on their spending and financial behavior. Cluster summaries were analyzed to understand the characteristics of each customer segment.

### 8. PCA Visualization
PCA was used to reduce the data into two dimensions for cluster visualization.

## Conclusion
This lab demonstrated how K-Means clustering can be used to segment customers into meaningful groups. These clusters can help companies improve marketing strategies and better understand customer behavior.
